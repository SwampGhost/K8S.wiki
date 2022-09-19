## Components to Talos 
1. Talos OS | https://www.talos.dev/v1.1/talos-guides/install/virtualized-platforms/vmware/
2. Talos Discovery Service | https://github.com/siderolabs/discovery-client/tree/main/pkg/client
3. Talos Discovery Client | https://github.com/siderolabs/discovery-client
4. Talos Discovery API | https://github.com/siderolabs/discovery-api
5. Thelia | Web GUI for Talos nodes | https://www.talos.dev/v1.2/introduction/theila/

### Basic / General OS Install 
This setup will NOT use the discovery serivces available, as their implementation is not clear at this point. If using ageis it will work, but I prefer to use a completely air-gapped system. 

#### Pre-Requisite
- DHCP
- Talos Image of Choice | https://www.talos.dev/v1.2/introduction/getting-started/
  - x86 | https://github.com/siderolabs/talos/releases/download/v1.2.2/talos-amd64.iso
  - arm64 | https://github.com/siderolabs/talos/releases/download/v1.2.2/talos-arm64.iso
- USB Drive 
  - About 70mb per image not including initrams for netboot
- talosctl is installed
- kubectl is installed 

 ### Prepare for Install: 
 #### NOTES: 
- I prefer to setup DHCP reservations: MAC to IP only for restricted scope
- USB boot from above noted images

#### Plan ahead 
- Identifying the IP you will assaign to each node 
- Define hostnames for each node
- collect MAC addresses for each node
- Which node will be the initial control point 
- Define what IP's will be used for load balancing & Ingress
  - Loadbalanced IP will become primary Endpoint for cluster 
  - Suggest Kube-Vip for LB due to current familiarity
  - Kube-Vip will LB services when paired with a cloud-provisionor
- Define domain name used for cluster w/ FQDN ( i.e.: thicluster.this.domain.name )

### Stage Configs
- Create plain configs 
  - `talosctl gen config "cluster-name" "cluster-endpoint"`
  - Configs are assumed to be randomly generate from scratch everytime this command is ran. 
- Review control plane configs and modify as neccessary
  - indents in talos file is very unussual
  - When deleting a comment, replace it with a space via spacebar, NO TABS
  - Update: 
    - `machine.certSANs:` to include all IP's of endpoints and the URL you will use for the load balancing 
    - `machine.network.nameservers:`  to include all DNS servers you need 
    - `machine.network.extraHostEntries:` to contain references to all other nodes. 
    - `cluster.apiServer.certSANs:` contains all IP's of endpoints and loadbalancer (for now)
    - `cluster.apiServer.admissionsControl.configuration:` where all audit and enforce = `privileged`
 - If DHCP is used, IP configurations are not required. 

### Setup DHCP: 
- This is left to you to figure out, some suggestions: 
  - If at home, see if your router offeres DHCP reservations
  - If you have access to a VM infra, setup and DHCP server with a very tight scope that can only be assigned via reservation (mac to IP)
  - If DHCP is enterprise managed:
    - IP's and host names must be configured in the control plane file
    - Must have console access to node being installed to identify assigned IP addresses
- No options or referrals required. Only reservations 

### Boot primary node to usb images
- Use some imaging tool to move ISO to USB disk. 
  - RUFUS is excellent, but must use DD method 
  - No experience with other options
- Insert USB to 3.0+ ports on endpoint
- Boot to usb via boot options
- Once a message about apply-config appears, move to the next step

### Prepare for and Load initial configs
- issue `talosctl apply-config --insecure -n <ipAddress> -f <pathToConfigFileFromEarlier>` to configure the first node 
- issue `talosctl --talosconfig=./talosconfig config endpoint <FirstNodeIP> <SecondNodeIP> <...>` to update talosconfig file 
- issue `talosctl bootstrap -n <ipToFirstNode>` to start the KubeConfig process
- issue `talosctl apply-config --insecure -n <XNodeIP> -f <pathToConfigFileFromEarlier>` to configure each addtiona node. 
 - Should only have 3 control plane nodes
 - Remaining node will be workers

### Pull kubeconfig file 
- Issue `talosctl kubeconfig alternative-kubeconfig` to pull kubeconfig file to use with `kubectl`
 
 All done, you have a basic Talos Cluster 