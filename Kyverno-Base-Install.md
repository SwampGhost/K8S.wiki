- This is not an official install procedure.
- These are notes taken during the second install of Kyverno on a cluster. 

## Components
- Two images are required 
  - ghcr.io/kyverno/kyverno:
    - v1.7.0
    - v1.7.2
  - ghcr.io/kyverno/kyvernopre: 
    - v1.7.0
    - v1.7.2 
- Helm info 
  - Repo to add: https://kyverno.github.io/kyverno/
  - Charts | Versions
    - kyverno | v2.5.1 
    - kyverno-crds | v2.0.3 
    - kyverno-policies | v2.5.1

## Certs: 
- TLS Egress - Annotation from cert manager 
- Private CA Trust - Import certs during install
  - kyverno-svc.(namespace).svc.kyverno-tls-ca (with data entry named rootCA.crt)
  - kyverno-svc.kyverno.svc.kyverno-tls-pair (with data entries named tls.key and tls.crt)

## Locations: 
- Images are uploaded to harbor
- Helmcharts are uploaded to harbor
- Installation HelmChart -- creating

## Final App Install... 
- This only does the application install 
- Policies still need to be installed
- Will add that later. 
 
### API-Resources
```bash 
{root@manifest]# k api-resources | grep -i kyverno
clusterpolicies                            cpol              kyverno.io/v1                               false        ClusterPolicy
clusterreportchangerequests                crcr              kyverno.io/v1alpha2                         false        ClusterReportChangeRequest
generaterequests                           gr                kyverno.io/v1                               true         GenerateRequest
policies                                   pol               kyverno.io/v1                               true         Policy
reportchangerequests                       rcr               kyverno.io/v1alpha2                         true         ReportChangeRequest
updaterequests   
```
### Namespace View
```bash 
{root@manifest]# kubectl get all,secrets,serviceaccounts -n kyverno
NAME                                    READY   STATUS    RESTARTS   AGE
pod/keycloak-kyverno-5b9749f564-6nxwj   1/1     Running   0          3m5s

NAME                                   TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)    AGE
service/keycloak-kyverno-svc           ClusterIP   10.43.171.254   <none>        443/TCP    3m5s
service/keycloak-kyverno-svc-metrics   ClusterIP   10.43.44.246    <none>        8000/TCP   3m5s

NAME                               READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/keycloak-kyverno   1/1     1            1           3m5s

NAME                                          DESIRED   CURRENT   READY   AGE
replicaset.apps/keycloak-kyverno-5b9749f564   1         1         1       3m5s

NAME                                                       TYPE                                  DATA   AGE
secret/default-token-j4sk5                                 kubernetes.io/service-account-token   3      3m11s
secret/keycloak-kyverno-svc.kyverno.svc.kyverno-tls-ca     Opaque                                1      2m53s
secret/keycloak-kyverno-svc.kyverno.svc.kyverno-tls-pair   kubernetes.io/tls                     2      2m53s
secret/kyverno-svc-acct-token-v26d5                        kubernetes.io/service-account-token   3      3m7s

NAME                              SECRETS   AGE
serviceaccount/default            1         3m11s
serviceaccount/kyverno-svc-acct   1         3m7s
```