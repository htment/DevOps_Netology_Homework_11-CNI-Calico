1. Остановить Flannel на всех нодах
```
sudo systemctl stop flanneld
sudo systemctl disable flanneld
```
2. Удалить старые CNI-конфиги
sudo rm -f /etc/cni/net.d/*
3. Очистить сетевые интерфейсы

На каждой ноде:
```
sudo ip link delete cni0 2>/dev/null
sudo ip link delete flannel.1 2>/dev/null
```
4. Установить Calico
``kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.30.3/manifests/calico.yaml``
5. Проверить
```
kubectl get pods -n kube-system
kubectl get ds -n kube-system
```
![alt text](image-1.png)
![alt text](image.png)
,Удаляем поды coredns

![alt text](image-2.png)



# Создание пространства имен и развертывание приложений
```
kubectl create namespace app
```
![alt text](image-3.png)

##  ``app-deployments.yaml`` со следующими Deployment и Service

```
apiVersion: v1
kind: Namespace
metadata:
  name: app
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
  namespace: app
  labels:
    app: frontend
    role: frontend
spec:
  replicas: 1
  selector:
    matchLabels:
      app: frontend
      role: frontend
  template:
    metadata:
      labels:
        app: frontend
        role: frontend
    spec:
      containers:
      - name: multitool
        image: wbitt/network-multitool
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: frontend-service
  namespace: app
spec:
  selector:
    app: frontend
    role: frontend
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
  namespace: app
  labels:
    app: backend
    role: backend
spec:
  replicas: 1
  selector:
    matchLabels:
      app: backend
      role: backend
  template:
    metadata:
      labels:
        app: backend
        role: backend
    spec:
      containers:
      - name: multitool
        image: wbitt/network-multitool
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: backend-service
  namespace: app
spec:
  selector:
    app: backend
    role: backend
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: cache
  namespace: app
  labels:
    app: cache
    role: cache
spec:
  replicas: 1
  selector:
    matchLabels:
      app: cache
      role: cache
  template:
    metadata:
      labels:
        app: cache
        role: cache
    spec:
      containers:
      - name: multitool
        image: wbitt/network-multitool
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: cache-service
  namespace: app
spec:
  selector:
    app: cache
    role: cache
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
```

# Создание сетевых политик
Стратегия безопасности требует четкого контроля: разрешать цепочку frontend -> backend -> cache и блокировать все остальное .

Создайте манифест ``network-policies.yaml``.

Политика default-deny: Первая политика запрещает весь входящий трафик ко всем подам в app . Это гарантирует, что без явного разрешения ни одно соединение не будет работать.

Политика allow-frontend-to-backend: Эта политика разрешает входящий трафик к подам с меткой role: backend только от подов с меткой role: frontend .

Политика allow-backend-to-cache: Эта политика разрешает входящий трафик к подам с меткой role: cache только от подов с меткой role: backend .
```
# 1. Default deny ingress - блокируем весь входящий трафик по умолчанию
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
  namespace: app
spec:
  podSelector: {}
  policyTypes:
  - Ingress
---
# 2. Allow egress на DNS и внутренние сети
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns-and-internal
  namespace: app
spec:
  podSelector: {}
  policyTypes:
  - Egress
  egress:
  # DNS
  - to:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: kube-system
    ports:
    - protocol: UDP
      port: 53
    - protocol: TCP
      port: 53
  # Поды в namespace app (прямой pod-to-pod)
  - to:
    - podSelector: {}
  # Pod network CIDR
  - to:
    - ipBlock:
        cidr: 172.16.0.0/16
  # Service CIDR (доступ через ClusterIP)
  - to:
    - ipBlock:
        cidr: 10.96.0.0/12
---
# 3. frontend -> backend - разрешаем ingress на backend только от frontend
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-to-backend
  namespace: app
spec:
  podSelector:
    matchLabels:
      app: backend
      role: backend
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: frontend
          role: frontend
    ports:
    - protocol: TCP
      port: 80
---
# 4. backend -> cache - разрешаем ingress на cache только от backend
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-backend-to-cache
  namespace: app
spec:
  podSelector:
    matchLabels:
      app: cache
      role: cache
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: backend
          role: backend
    ports:
    - protocol: TCP
      port: 80


```
Примените политики:
```
kubectl apply -f network-policies.yaml
```

![alt text](image-4.png)

```
kubectl get pods -n app
```
![alt text](image-5.png)

Проверка разрешенного трафика:" 
```
kubectl exec -n app deploy/frontend -- curl -s -o /dev/null -w "%{http_code}\n" http://backend-service
```


# 1. Сначала разверните приложения
kubectl apply -f app-deployments.yaml

# 2. Дождитесь, пока все поды запустятся
kubectl get pods -n app -w

# 3. Примените сетевые политики
kubectl apply -f network-policies.yaml

# 4. Проверьте, что политики созданы
kubectl get networkpolicy -n app


![alt text](image-6.png)


![alt text](image-7.png)# DevOps_Netology_Homework_11-CNI-Calico
# DevOps_Netology_Homework_11-CNI-Calico
