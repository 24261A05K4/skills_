apiVersion: apps/v1
kind: Deployment

metadata:
  name: html-deployment

spec:
  replicas: 2

  selector:
    matchLabels:
      app: html-app

  template:
    metadata:
      labels:
        app: html-app

    spec:
      containers:
      - name: html-container
        image: sindhuadhimalla/registration-app:latest
        imagePullPolicy: Always
        ports:
        - containerPort: 80
service.yaml
apiVersion: v1
kind: Service

metadata:
  name: html-service

spec:
  type: NodePort

  selector:
    app: html-app

  ports:
  - port: 80
    targetPort: 80
    nodePort: 30080
