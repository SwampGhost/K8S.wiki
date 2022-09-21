### Sources: 
Github Link: https://github.com/siderolabs/discovery-service
Current Binary Release: https://github.com/siderolabs/discovery-service/releases

### Ports / Service: 
- 2122/TCP - Metrics 
- 3000/TCP - gRPC server
- 3001/TCP - Landing Server: A very basic web page with links back to sidero. Good to validate discovery is online. 

### Method chosen to implement: 
- Chose to implement via pod in existing Talos cluster. Existing cluster is the Mothership. Will use Mothership to build satellites. Satellites will host apps and server specific functions. Mostly edge devices or resource cluster. More information will be provided in the future. 
- General Process to create pod: 
  - Pull binary 
  - Create Dockerfile to:
    - Pull "FROM" image. At the time of writing (ATOW), using Apline:edge
    - Move working dir to something other than root of system. ATOW: /App
    - Copy discovery binary to working dir
    - Execute binary, no arguments required. 
- Port mappings: pod(o)container -> svc : svc -> Ingress | path
  - Metrics: 2122 -> 2122 : 32122 -> 32122 : /0
  - Discovery: 3000 -> 3000 : 33000 -> 33000 : /1 
  - Landing: 3001 -> 3001 : 33001 -> 33001 : /2 

### Definition Files (redacted) 
#### Deployment 
```yaml 
#######################################
# Talos dscv Pod Deployment 
# Created By: ############# 
# Created On: 20 SEP 22
# Last Updated: 20 SEP 22 
#######################################
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: dscv-deploy
  labels:
    app: dscv
    io.kompose.service: dscv
  namespace: theila
spec:
  replicas: 1
  selector:
    matchLabels:
      app: dscv
  template:
    metadata:
      labels:
        app: dscv
    spec:
      containers:
      - name: dscv
        image: docker.io/#####/#####:######
        ports:
          - containerPort: 2122
          - containerPort: 3000
          - containerPort: 3001
```
#### Service: 
```yaml 
apiVersion: v1
kind: Service
metadata:
  name: dscv
  namespace: theila
spec:
  selector:
    app: dscv
  ports:
    - protocol: TCP
      port: 33000
      targetPort: 3000
      name: http
    - protocol: TCP
      port: 33001
      targetPort: 3001
      name: console
    - protocol: TCP
      port: 32122
      targetPort: 2122
      name: dscv
```

#### Ingress 
````yaml 
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: dscv
  annotations:
    cert-manager.io/commonname: #####.#####.#####
    cert-manager.io/clusterissuer: ca-issuer
    cert-manager.io/usages: server auth, client auth 
  namespace: theila
spec:
  ingressClassName: nginx
  rules:
  - host: #####.#####.#####
    http:
      paths:
      - path: /0
        pathType: Prefix
        backend:
          service:
            name: dscv
            port:
              number: 32122
      - path: /1
        pathType: Prefix
        backend:
          service:
            name: dscv
            port: 
              number: 33000
      - path: /2
        pathType: Prefix
        backend:
          service:
            name: dscv
            port:
              number: 33001
```