Steps to follow to test the three startegy of teh kubernets
1. Create two image in the docker with v1/v2 sith simple index.html and nginx sample index.html and dockerfile are there in the main branch
2. By default the strategy is rolling update means 1 pod goes down and 1 goes up if there is problem in new pod then kubernets hold the process
3. we can handle this in teh manifest file as well. the resouce usage is same in this straegy becuase total count of the pod provision is just 1 more than the existing so no extra harware needed for this.
4. In the blue green strategy to test we need to switch the traffic with the help of the selector in teh service file , however teh harware needed for this is just double becuase both version green and blues are running in parallel ,
   we are just changing the selector in the service file so traffic will be routed to v2 from v1
5. in the canary strategy we can test the traffic in terms of the percentage by increasing and descreasing the no. of pods of the particul version , in this we are removing selector of version from service file so it will
   transfer the traffic in round robin to each pod so if we want 80/20 v1/v2 then run 4 pods for v1 and 1 pod for v2 so this will achieved.

Test results of the all the three scenario which will help to understand the how we are goint to test the same.

ROLLING UPDATE Scenario testing
Assumption : both images are created with v1/v2 and available in public docker hub -- docker pull vijaykankane/codetonic:v1  docker pull vijaykankane/codetonic:v2
kubectl apply -f rolling-update.yaml  with version 1 
change version to 2 and apply the same again
kubectl apply -f rolling-update.yaml with version 2

Test result with minikube this can be done on any kubenets cluster for the same:

ubuntu@ip-172-31-33-47:~/kubernetsStrategy/rolling$ minikube service codetonic-service -n vijay
┌───────────┬───────────────────┬─────────────┬───────────────────────────┐
│ NAMESPACE │       NAME        │ TARGET PORT │            URL            │
├───────────┼───────────────────┼─────────────┼───────────────────────────┤
│ vijay     │ codetonic-service │ 80          │ http://192.168.49.2:30939 │
└───────────┴───────────────────┴─────────────┴───────────────────────────┘
* Opening service vijay/codetonic-service in default browser...
  http://192.168.49.2:30939
ubuntu@ip-172-31-33-47:~/kubernetsStrategy/rolling$ curl  "http://192.168.49.2:30939"
<!-- index.html -->
<html>
  <body>
    <h1>Welcome to CodeTonic Dashboard v2</h1>
  </body>
</html>ubuntu@ip-172-31-33-47:~/kubernetsStrategy/rolling$ kubectl rollout undo deployment codetonic-deployment -n vijay
deployment.apps/codetonic-deployment rolled back
ubuntu@ip-172-31-33-47:~/kubernetsStrategy/rolling$ curl  "http://192.168.49.2:30939"
<!-- index.html -->
<html>
  <body>
    <h1>Welcome to CodeTonic Dashboard v1</h1>
  </body>
</html>ubuntu@ip-172-31-33-47:~/kubernetsStrategy/rolling$ curl  "http://192.168.49.2:30939"
<!-- index.html -->
<html>
  <body>
    <h1>Welcome to CodeTonic Dashboard v1</h1>
  </body>
</html>ubuntu@ip-172-31-33-47:~/kubernetsStrategy/rokubectl get pods -l app=codetonic -n vijay
NAME                                    READY   STATUS    RESTARTS   AGE
codetonic-deployment-69b756b845-nmfqz   1/1     Running   0          11s
codetonic-deployment-69b756b845-w25bf   1/1     Running   0          14s
codetonic-deployment-69b756b845-wm8vn   1/1     Running   0          13s
ubuntu@ip-172-31-33-47:~/kubernetsStrategy/rolling$ kubectl rollout status deployment/codetonic-deployment -n vijay
deployment "codetonic-deployment" successfully rolled out
ubuntu@ip-172-31-33-47:~/kubernetsStrategy/rolling$ kubectl get pods -l app=codetonic -n vijay
NAME                                    READY   STATUS    RESTARTS   AGE
codetonic-deployment-69b756b845-nmfqz   1/1     Running   0          20s
codetonic-deployment-69b756b845-w25bf   1/1     Running   0          23s
codetonic-deployment-69b756b845-wm8vn   1/1     Running   0          22s
ubuntu@ip-172-31-33-47:~/kubernetsStrategy/rolling$ kubectl get pods -l app=codetonic -n vijay
NAME                                    READY   STATUS    RESTARTS   AGE
codetonic-deployment-69b756b845-nmfqz   1/1     Running   0          21s
codetonic-deployment-69b756b845-w25bf   1/1     Running   0          24s
codetonic-deployment-69b756b845-wm8vn   1/1     Running   0          23s
ubuntu@ip-172-31-33-47:~/kubernetsStrategy/rolling$ kubectl get pods -l app=codetonic -n vijay  -watch
error: unknown shorthand flag: 'a' in -atch
See 'kubectl get --help' for usage.
ubuntu@ip-172-31-33-47:~/kubernetsStrategy/rolling$ kubectl get pods -l app=codetonic -n vijay  --watch
NAME                                    READY   STATUS    RESTARTS   AGE
codetonic-deployment-69b756b845-nmfqz   1/1     Running   0          37s
codetonic-deployment-69b756b845-w25bf   1/1     Running   0          40s
codetonic-deployment-69b756b845-wm8vn   1/1     Running   0          39s
codetonic-deployment-67fdbf8786-sv2dx   0/1     Pending   0          0s
codetonic-deployment-69b756b845-w25bf   1/1     Terminating   0          67s
codetonic-deployment-67fdbf8786-sv2dx   0/1     Pending       0          0s
codetonic-deployment-69b756b845-w25bf   1/1     Terminating   0          67s
codetonic-deployment-67fdbf8786-sv2dx   0/1     ContainerCreating   0          0s
codetonic-deployment-67fdbf8786-l2pzx   0/1     Pending             0          0s
codetonic-deployment-67fdbf8786-l2pzx   0/1     Pending             0          0s
codetonic-deployment-67fdbf8786-l2pzx   0/1     ContainerCreating   0          0s
codetonic-deployment-69b756b845-w25bf   0/1     Completed           0          67s
codetonic-deployment-69b756b845-w25bf   0/1     Completed           0          68s
codetonic-deployment-69b756b845-w25bf   0/1     Completed           0          68s
codetonic-deployment-67fdbf8786-l2pzx   1/1     Running             0          2s
codetonic-deployment-67fdbf8786-sv2dx   1/1     Running             0          2s
codetonic-deployment-69b756b845-wm8vn   1/1     Terminating         0          68s
codetonic-deployment-69b756b845-wm8vn   1/1     Terminating         0          68s
codetonic-deployment-67fdbf8786-99xtz   0/1     Pending             0          0s
codetonic-deployment-67fdbf8786-99xtz   0/1     Pending             0          0s
codetonic-deployment-69b756b845-nmfqz   1/1     Terminating         0          66s
codetonic-deployment-69b756b845-nmfqz   1/1     Terminating         0          66s
codetonic-deployment-67fdbf8786-99xtz   0/1     ContainerCreating   0          0s
codetonic-deployment-69b756b845-wm8vn   0/1     Completed           0          68s
codetonic-deployment-69b756b845-nmfqz   0/1     Completed           0          67s
codetonic-deployment-69b756b845-wm8vn   0/1     Completed           0          69s
codetonic-deployment-69b756b845-wm8vn   0/1     Completed           0          69s
codetonic-deployment-69b756b845-nmfqz   0/1     Completed           0          67s
codetonic-deployment-69b756b845-nmfqz   0/1     Completed           0          67s
codetonic-deployment-67fdbf8786-99xtz   1/1     Running             0          2s

Testing the blue-greeen deployment startegy by changing the selector in the service

blue-deployment.yaml -- having version as label 1
kubectl apply -f blue-deployment.yaml
 blue-green-service.yaml -- as of now version is mentioned v1 so traffic route to v1

 ubuntu@ip-172-31-33-47:~/kubernetsStrategy/blue-green/v1$ kubectl apply -f blue-deployment.yaml
deployment.apps/codetonic-blue created
ubuntu@ip-172-31-33-47:~/kubernetsStrategy/blue-green/v1$ kubectl apply -f blue-green-service.yaml
service/codetonic-service configured
ubuntu@ip-172-31-33-47:~/kubernetsStrategy/blue-green/v1$ minikube service codetonic-service

X Exiting due to SVC_NOT_FOUND: Service 'codetonic-service' was not found in 'default' namespace.
You may select another namespace by using 'minikube service codetonic-service -n <namespace>'. Or list out all the services using 'minikube service list'

ubuntu@ip-172-31-33-47:~/kubernetsStrategy/blue-green/v1$ minikube service codetonic-service -n vijay
┌───────────┬───────────────────┬─────────────┬───────────────────────────┐
│ NAMESPACE │       NAME        │ TARGET PORT │            URL            │
├───────────┼───────────────────┼─────────────┼───────────────────────────┤
│ vijay     │ codetonic-service │ 80          │ http://192.168.49.2:30939 │
└───────────┴───────────────────┴─────────────┴───────────────────────────┘
* Opening service vijay/codetonic-service in default browser...
  http://192.168.49.2:30939
ubuntu@ip-172-31-33-47:~/kubernetsStrategy/blue-green/v1$ kubectl get svc -n vijay
NAME                TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
codetonic-service   NodePort   10.108.34.111   <none>        80:30939/TCP   142m
ubuntu@ip-172-31-33-47:~/kubernetsStrategy/blue-green/v1$ curl  "http://192.168.49.2:30939"
<!-- index.html -->
<html>
  <body>
    <h1>Welcome to CodeTonic Dashboard v1</h1>
  </body>

 Now apply the green deployment 

</html>ubuntu@ip-172-31-33-47:~/kubernetsStrategy/blue-green/v1$ kubectl apply -f green-deployment.yaml
deployment.apps/codetonic-green created
ubuntu@ip-172-31-33-47:~/kubernetsStrategy/blue-green/v1$ kubectl get pods -l version=v2 -n vijay
NAME                               READY   STATUS    RESTARTS   AGE
codetonic-green-86d96fb444-4f5gl   1/1     Running   0          13s
codetonic-green-86d96fb444-db5m8   1/1     Running   0          13s
codetonic-green-86d96fb444-gljdr   1/1     Running   0          13s
ubuntu@ip-172-31-33-47:~/kubernetsStrategy/blue-green/v1$ kubectl get pods -l version=v1 -n vijay
NAME                              READY   STATUS    RESTARTS   AGE
codetonic-blue-5b4c9c69d8-26mmm   1/1     Running   0          76s
codetonic-blue-5b4c9c69d8-cp2j7   1/1     Running   0          76s
codetonic-blue-5b4c9c69d8-s6zfp   1/1     Running   0          76s

now change the version in teh service.yaml and apply the same
ubuntu@ip-172-31-33-47:~/kubernetsStrategy/blue-green/v1$ kubectl apply -f blue-green-service.yaml
service/codetonic-service configured

ubuntu@ip-172-31-33-47:~/kubernetsStrategy/blue-green/v1$ curl  "http://192.168.49.2:30939"
<!-- index.html -->
<html>
  <body>
    <h1>Welcome to CodeTonic Dashboard v2</h1>
  </body>
 so with the help of version changes we are able to route the traffic to v2 version of the service.

 CANARY Deployment strategy

 ubuntu@ip-172-31-33-47:~/kubernetsStrategy/canary$ kubectl apply -f canary-stable.yaml
deployment.apps/codetonic-stable created
ubuntu@ip-172-31-33-47:~/kubernetsStrategy/canary$ kubectl apply -f canary-update.yaml
deployment.apps/codetonic-canary created
ubuntu@ip-172-31-33-47:~/kubernetsStrategy/canary$ kubectl apply -f canary-service.yaml
service/codetonic-service created
ubuntu@ip-172-31-33-47:~/kubernetsStrategy/canary$ minikube service codetonic-service -n vijay
┌───────────┬───────────────────┬─────────────┬───────────────────────────┐
│ NAMESPACE │       NAME        │ TARGET PORT │            URL            │
├───────────┼───────────────────┼─────────────┼───────────────────────────┤
│ vijay     │ codetonic-service │ 80          │ http://192.168.49.2:30939 │
└───────────┴───────────────────┴─────────────┴───────────────────────────┘
 in testing we are able to see traffic is routing on both version in the round robin fashion

 ubuntu@ip-172-31-33-47:~/kubernetsStrategy/canary$ for i in {1..20}; do curl $(minikube service codetonic-service -n vijay  --url); done
<!-- index.html -->
<html>
  <body>
    <h1>Welcome to CodeTonic Dashboard v1</h1>
  </body>
</html><!-- index.html -->
<html>
  <body>
    <h1>Welcome to CodeTonic Dashboard v1</h1>
  </body>
</html><!-- index.html -->
<html>
  <body>
    <h1>Welcome to CodeTonic Dashboard v2</h1>
  </body>
</html><!-- index.html -->
<html>
  <body>
    <h1>Welcome to CodeTonic Dashboard v1</h1>
  </body>
</html><!-- index.html -->
<html>
  <body>
    <h1>Welcome to CodeTonic Dashboard v2</h1>
  </body>
</html><!-- index.html -->
<html>
  <body>
    <h1>Welcome to CodeTonic Dashboard v2</h1>
  </body>
</html><!-- index.html -->
<html>
  <body>
    <h1>Welcome to CodeTonic Dashboard v1</h1>
  </body>
</html><!-- index.html -->
<html>
  <body>
    <h1>Welcome to CodeTonic Dashboard v1</h1>
  </body>
</html><!-- index.html -->
<html>
  <body>
    <h1>Welcome to CodeTonic Dashboard v2</h1>
  </body>
</html><!-- index.html -->
<html>
  <body>
    <h1>Welcome to CodeTonic Dashboard v1</h1>
  </body>
</html><!-- index.html -->
<html>
  <body>
    <h1>Welcome to CodeTonic Dashboard v2</h1>
  </body>
</html><!-- index.html -->
<html>
  <body>
    <h1>Welcome to CodeTonic Dashboard v2</h1>
  </body>
</html><!-- index.html -->
<html>
  <body>
    <h1>Welcome to CodeTonic Dashboard v2</h1>
  </body>
</html><!-- index.html -->
<html>
  <body>
    <h1>Welcome to CodeTonic Dashboard v1</h1>
  </body>
</html><!-- index.html -->
<html>
  <body>
    <h1>Welcome to CodeTonic Dashboard v1</h1>
  </body>
</html><!-- index.html -->
<html>
  <body>
    <h1>Welcome to CodeTonic Dashboard v1</h1>
  </body>
</html><!-- index.html -->
<html>
  <body>
    <h1>Welcome to CodeTonic Dashboard v1</h1>
  </body>
</html><!-- index.html -->
<html>
  <body>
    <h1>Welcome to CodeTonic Dashboard v2</h1>
  </body>
</html><!-- index.html -->
<html>
  <body>
    <h1>Welcome to CodeTonic Dashboard v1</h1>
  </body>
</html><!-- index.html -->
<html>
  <body>
    <h1>Welcome to CodeTonic Dashboard v2</h1>
  </body>
</html>ubuntu@ip-172-31-33-47:~/kubernetsStrategy/canary$





 





