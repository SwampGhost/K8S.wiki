# Using `sed`
- sed = string editor 
- What is it? Quickly "find and replace" all strings in a file or set of files with a new string
- Use Case 1: Update yaml files from one namespace to another for simlar application 
- Use Case 2: Update config files for multiple hosts with one file 

## Syntax w/ Example 
``` 
Syntax: sed 's/oldStr/NewStr/g' ./<fileToChange> > ./<outputFile>
Example: sed 's/rgstr/registry/g' ./registry-install.yaml > ./reg-ins-v01.yaml
```

## Kubernetes General Stuff 
Query a namespace for EVERYTHING that may reside within it. 
```shell
kubectl api-resources --verbs=list --namespaced -o name | xargs -n 1 kubectl get --show-kind --ignore-not-found -n <namespace> 
```

List everything in the cluster that has a specific string
```shell 
kubectl api-resources --verbs=list --namespaced -o name | grep -Ev "events|healthchecks" | xargs -n 1 kubectl get --show-kind --ignore-not-found -A | grep <string>  
```

!!! BE CAREFUL !!! Delete Everything within a namespace that matches a specific string: 
```shell
kubectl api-resources --verbs=list --namespaced -o name | grep -Ev "events|healthchecks" | xargs -n 1 kubectl get --show-kind --ignore-not-found -A | grep <string> | awk '{print $2}' | xargs -n 1 kubectl delete --ignore-not-found -n <namespace> 
```

View logs of a specific `container` within a `pod`
```shell
kubectl logs pods <podname> -n <namespace> -c <containerName>
```
Watch the logs of a specific `container` within a `pod` for updates as you take action
```shell
syntax: kubectl logs pods <podname> -n <namespace> -c <containerName> -f
example: kubectl logs pods v1-keycloak-0 -n keycloak -c init-certs -f
```
# K8s Cluster Resources
## Per Node in a cluster 
```bash
kubectl describe nodes |
    sed -n '/^Allocated /,/^Events:/ { /^  [^(]/ p; } ; /^Name: / p'
```
# Helm 
## Helm Commands as of v3: 
Pull the install package for the given repo/image:tag
```shell
syntax: cmd action repo/project --version vx.x.x
example: helm pull bitnami/keycloak --version v17.2.8
```

Create a template of the install files for future use. Will have namespaces, release info, with dir structure. 
```shell 
syntax: helm template <releaseName> <pathToRootDirofHelmInstall> --include-crds -n <nameSpace> > <filePathToWrite>
example: helm template v1 ./keycloak --include-crds -n keycloak > ./kc-inst-1.yaml
```
# General Linux Administration 
## sed - CLI String Editor
Find and replace via command line using 'sed':
- stream editor (sed) allows you to edit strings in a data stream 
- Commandline tool in linux only 
- Potential to save hours of finding and replacing strings 
- Potentialy to really screw things up if you are not careful
- Use Cases: 
  - Change a namespace in a yaml definition file: concept: Replace standard string with new string in long data streams 
  - Correct highly consistent but in correct data sets in long data streams
```shell 
syntax: sed `s/stringToFind/replaceWithThisString/g' <pathToFile>
example: sed 's/tdc1-s/tdc2-s/g' ./install-config.yalm  # Replaces all isntances of tdc1-s with tdc2-s
```

## Locations of Binarires
- To find the location of a binary on any linux system, use `which`
```shell 
# syntax: which <binaryName>
# example: which kubectl
# Expected Results: 
/var/lib/rancher/rke2/server/bin/kubectl
```

## Find a specific string in a file 
- If you remember a specific string of characters in a file, but can't remember the exact file, if you recall the general directory the file resides in you can find the string easily with grep. 
```shell 

grep <options> <arguments> <startingDir> 
```

# RHEL 8.x Tips and Tricks
## Rename a Network Adapter
### Disable random MACs for Wifi Adapters
Ensure you do this after the services (firewalld, fapolicyd, and usbguard) are disabled. If you loose network access, you can then login via the USB and HDMI ports on the server. Otherwise, you cannot login and will have to re-install the server. 

If a wifi adapter is being used, disable random MAC addresses: 
```shell 
nano /etc/NetworkManager/conf.d/00-no-wifi-scan-rand-mac-address.conf

[device]
wifi.scan-rand-mac-address=0
```
### Disable autonaming via Grub config
- Ethernet adapters are auto named during the install of RHEL. It's very well explained in RHELs documentation at access.redhat.com/documents/. However, it's recommended to disable this and will help with consistent node installs. 
- Do this before you install RKE2. 
- First, disable this function via grub bootloader on a already installed system. 
```shell 
nano /etc/default/grub

# Append the 'net.ifnames=0" to the end of the below variable
GRUB_CMDLIN_LINUX="... net.ifnames=0"

# Rebuild the grub.cfg file. Since all our system are UEFI compliant: 
grub2-mkconfig -o /boot/efi/EFI/redhat/grub.cfg
```
### Record the MAC Address
- Get the MAC address of the NIC's that will be renamed. the `ens160` will be renamed for this example. 
'''shell
ip link list 

1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN mode DEFAULT group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
2: ens160: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP mode DEFAULT group default qlen 1000
    link/ether xx:xx:xx:xx:xx:xx brd ff:ff:ff:ff:ff:ff
    altname enp3s0
'''

### Custom name via Systemd link
- The 'enx160' NIC will be renamed to 'pnic01', copy the mac address. 
- The name will be assigned using systemd link files. 
- If the `network` folder does not already exist, make one using `mkdir`

```shell 
nano /etc/systemd/network/70-custom-ifnames.link

[Match]
MACAddress=xx:xx:xx:xx:xx:xx

[Link]
Name=pnic01
```

### Update connection profile
update the ifcfg file that is using the adapters we renamed. The file is likely named the same as the adapter. 
```shell 
nano /etc/sysconfig/network-scripts/ifcfg-ens160

# Update the DEVICE variable 
DEVICE=pnic01

# Update the profile name
NAME=pnic01
```
- Rename the connection profile
```shell 
mv /etc/sysconfig/network-scripts/ifcfg-ens160 /etc/sysconfig/network-scripts/ifcg-pnic01

# If its a wireless adapter, rename the keys
mv /etc/sysconfig/network-scripts/keys-ens160 /etc/sysconfig/network-scripts/keys-pnic01
```
- Once complete, reboot the node. It should return a ping after the reboot completes. 

### Profile Aliases
- modify the ~/.bashrc for the given account and add a couple aliases to make life easier
```shell
nano ~/.bashrc

alias ll='ls -lach'
alias ctr='ctr -a run/k3s/containerd/containerd.sock -n k8s.io'
alias k=kubectl
```