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
  labels:
    app: theila
    io.kompose.service: theila
  name: theila-deploy
  namespace: theila
spec:
  replicas: 1
  selector:
    matchLabels:
      app: theila
  strategy:
    rollingUpdate:
      maxSurge: 25%
      maxUnavailable: 25%
    type: RollingUpdate
  template:
    metadata:
      creationTimestamp: null
      labels:
        app: theila
    spec:
      containers:
      - image: docker.io/#####:#####
        imagePullPolicy: IfNotPresent
        name: theila
        ports:
        - containerPort: 32443
          protocol: TCP
        resources: {}
        terminationMessagePath: /dev/termination-log
        terminationMessagePolicy: File
        volumeMounts:
        - mountPath: /opt/
          name: config
          readOnly: true
      dnsPolicy: ClusterFirst
      restartPolicy: Always
      schedulerName: default-scheduler
      securityContext: {}
      terminationGracePeriodSeconds: 30
      volumes:
      - name: config
        secret:
          defaultMode: 420
          secretName: config
status: {}
```

#### Service
```yaml
apiVersion: v1
kind: Service
metadata:
  labels:
    io.kompose.service: theila
  name: theila
  namespace: theila
spec:
  clusterIP: 10.101.188.94
  clusterIPs:
  - 10.101.188.94
  internalTrafficPolicy: Cluster
  ipFamilies:
  - IPv4
  ipFamilyPolicy: SingleStack
  ports:
  - name: "8080"
    port: 8080
    protocol: TCP
    targetPort: 8080
  selector:
    app: theila
    io.kompose.service: theila
  sessionAffinity: None
  type: ClusterIP
status:
  loadBalancer: {}
```

### Ingress Def
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  annotations:
    cert-manager.io/clusterissuer: ca-issuer
    cert-manager.io/commonname: theila.#####.#####.#####
    cert-manager.io/usages: server auth, client auth
  name: theila
  namespace: theila
spec:
  ingressClassName: nginx
  rules:
  - host: theila.#####.#####.#####
    http:
      paths:
      - backend:
          service:
            name: theila
            port:
              number: 8080
        path: /
        pathType: Prefix
status:
  loadBalancer:
    ingress:
    - ip: <VIP-IP>
```

### Secret Creation 
`kubectl create secret generic config --from-file=${HOME}.talos/config`
