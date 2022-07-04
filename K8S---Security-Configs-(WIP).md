# Operating System Configurations: 
- ...

# Application Configurations 
## Config.yaml 
in the `config.yaml ` file of all nodes. 
```
profile: cis-1.6 
secrets-encryption: "true" 
```

## Deployments, Pods, Etc....
- Within deployments: 
```
spec.template.spec.
      securityContext:
        fsGroup: 2000
        runAsGroup: 2500
        runAsUser: 1500

spec.template.spec.containers.
        securityContext:
            allowPrivilegeEscalation: false
```
fsGroup, runAsGroup, and runAsUser can be any value > 1000. Preferably assign values used to namespaces to isolate permissions. 


