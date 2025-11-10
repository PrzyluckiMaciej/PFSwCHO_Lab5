# Sprawozdanie - laboratorium 5

### 1. Konfiguracja przestrzeni nazw

Utworzono dwie przestrzenie nazw i nadano im odpowiedni dostęp do zasobów przy użycia <i>quota</i> oraz <i>limit range</i>.

Quota dla przestrzeni ns-dev:
```
kubectl get quota -n ns-dev

NAME: rq-ns-dev
REQUEST: pods: 0/10, requests.cpu: 0/1, requests.memory: 0/1Gi  
LIMIT: limits.cpu: 0/2, limits.memory: 0/2Gi
```

Limit range dla przestrzeni ns-dev:
```
kubectl describe limitrange lr-ns-dev -n ns-dev

Name:       lr-ns-dev
Namespace:  ns-dev
Type        Resource  Min  Max    Default Request  Default Limit  Max Limit/Request Ratio
----        --------  ---  ---    ---------------  -------------  -----------------------
Container   memory    -    256Mi  128Mi            256Mi          -
Container   cpu       -    200m   100m             200m           -
```

Quota dla przestrzeni ns-prod:
```
kubectl get quota -n ns-prod

NAME: rq-ns-prod   
REQUEST: pods: 0/20, requests.cpu: 0/2, requests.memory: 0/2Gi   
LIMIT: limits.cpu: 0/4, limits.memory: 0/4Gi
```

### 2. Deployment <i>no-test</i>

Utworzenie deploymentu na bazie manifestu [no-test](no-test-deployment.yaml) nie powiodło się ze względu na przekroczenie wymagań zasobów. 

```
kubectl get events -n ns-dev --sort-by=.lastTimestamp

TYPE: Warning
REASON: FailedCreate
OBJECT: replicaset/no-test-f45b8c496
MESSAGE: Error creating: pods "no-test-f45b8c496-fv4rv" is forbidden: [maximum cpu usage per Container is 200m, but limit is 500m, maximum memory usage per Container is 256Mi, but limit is 512Mi]
```

### 3. Deployment <i>yes-test</i>

Utworzenie deploymentu na bazie manifestu [yes-test](yes-test-deployment.yaml) powiodło się - zdefiniowane wymagania zasobów spełniają warunki narzucone w przestrzeni nazw.

```
kubectl get pods -n ns-dev -l app=yes-test

NAME                       READY   STATUS    RESTARTS   AGE
yes-test-fdf94b56d-9dbjv   1/1     Running   0          76s
yes-test-fdf94b56d-ngfk2   1/1     Running   0          76s
```

Eventy dla jednego z podów utworzonych w ramach deploymentu:
```
Events:
  Type    Reason     Age    From               Message
  ----    ------     ----   ----               -------
  Normal  Scheduled  2m11s  default-scheduler  Successfully assigned ns-dev/yes-test-fdf94b56d-9dbjv to minikube
  Normal  Pulling    2m11s  kubelet            Pulling image "nginx"
  Normal  Pulled     2m8s   kubelet            Successfully pulled image "nginx" in 1.245s (2.479s including waiting). Image size: 151862173 bytes.
  Normal  Created    2m8s   kubelet            Created container: nginx
  Normal  Started    2m8s   kubelet            Started container nginx
```

### 4. Deployment <i>zero-test</i>

Utworzenie deploymentu na bazie manifestu [zero-test](zero-test-deployment.yaml) powiodło się - zostały przydzielone zasoby zdefiniowane w <i>limit range</i>.

```
kubectl get pods -n ns-dev -l app=zero-test

NAME                         READY   STATUS    RESTARTS   AGE
zero-test-5d54cf6587-k8k45   1/1     Running   0          12s
```

Pobrano informacje na temat poda za pomocą polecenia:
```
kubectl describe pod zero-test-5d54cf6587-k8k45 -n ns-dev
```

Eventy dla poda:
```
Events:
  Type    Reason     Age   From               Message
  ----    ------     ----  ----               -------
  Normal  Scheduled  30s   default-scheduler  Successfully assigned ns-dev/zero-test-5d54cf6587-k8k45 to minikube
  Normal  Pulled     29s   kubelet            Container image "nginx" already present on machine
  Normal  Created    29s   kubelet            Created container: nginx
  Normal  Started    29s   kubelet            Started container nginx
```

Zasoby przydzielone podowi:
```
Limits:
    cpu:     200m
    memory:  256Mi
Requests:
    cpu:        100m
    memory:     128Mi
```