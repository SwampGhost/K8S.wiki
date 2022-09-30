### Source: 
- Config Information: https://www.talos.dev/v1.2/introduction/theila/
- Github Link: https://github.com/siderolabs/theila
- Internal information redacted. 

### Ports, Protocol, Service: 
- 8080/TCP/http
- 8443/TCP/https

### Method to Implement: 
- Implement as POD in k8s cluster 
- General process to create: 
  - pull Theila binary from github relaases
  - Create below docker file and modify as necessary. 
```Dockerfile
# syntax=docker/dockerfile:1
# from alpine
FROM alpine:edge

# Set working DIR 
WORKDIR /app

#copy in theila binary
#copy in cubeconfig / talosconfig
COPY ./theila .
COPY ./talosconfig /opt/talosconfig 

#execute theila and load config
CMD ["/app/theila", "--address 127.0.0.1", "--port 8080""]

# expose
EXPOSE 8080
```
- Commit image to new tag
- push image to private repo
- Pull image from repo when building pod. 

### Definitions
#### Deployment
```yaml 
apiVersion: apps/v1
kind: Deployment
metadata:
  name: theila-deploy
  labels:
    app: theila
    io.kompose.service: theila
  namespace: theila
spec:
  replicas: 1
  selector:
    matchLabels:
      app: theila
  template:
    metadata:
      labels:
        app: theila
    spec:
      containers:
      - name: theila
        image: docker.io/project/image:tag
        ports:
          - containerPort: 32443
        volumeMounts:
        - name: config
          mountPath: "/opt/"
          readOnly: true
      volumes:
        - name: config
          secret:
            secretName: config
```
#### Service
```yaml
apiVersion: v1
kind: Service
metadata:
  name: theila
  namespace: theila
spec:
  selector:
    app: theila
  ports:
    - protocol: TCP
      port: 8443
      targetPort: 32433
```

### Ingress Def
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: theila
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
    cert-manager.io/commonname: theila.###.###.###
    cert-manager.io/clusterissuer: ca-issuer
    cert-manager.io/usages: server auth, client auth 
  namespace: theila
spec:
  ingressClassName: nginx
  rules:
  - host: theila.###.###.###
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: theila
            port:
              number: 8080
```

### Secret Creation 
- Create a secret that contains the talos configuration file called "config"
- Do not use the "talosconfig"
  - `kubectl create secret generic config --from-file=${HOME}.talos/config`
