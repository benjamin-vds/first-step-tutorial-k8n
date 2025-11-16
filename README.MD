# Example: Deploying PHP Guestbook application with Redis

## Objectives

1. Start up a Redis leader.
2. Start up two Redis followers.
3. Start up the guestbook frontend.
4. Expose and view the Frontend Service.
5. Clean up.

## Before you begin

minkube and kubectl installed or use kubernetes playgrounds

## Startup the Tedis Database

The guestbook application uses Redis to store its data

## Creating the Redis Deployment

use the redis-leader-deployment.yaml

go to manifests

run

``kubectl apply -f redis-leader-deployment.yaml``

set to see logs

``kubectl logs -f deployment/redis-leader``

## Set up Redis Leader

open another prompt

get to the manifest folder

``kubectl apply -f redis-leader-service.yaml``

query services
``kubectl get service``

you should see 2 services

## Set up Redis folower

``kubectl apply -f redis-follower-deployment.yaml``

get the pods

``kubectl get pods``

you should see 3 pods

## Creating the Redis follower service

apply the redis service
``kubectl apply -f redis-follower-service.yaml``

check services
``kubectl get service``

you should see tree services

## Set up and Expose the Guestbook Frontend

``kubectl apply -f frontend-deployment.yaml``

query list of pods
``kubectl get pods -l app=guestbook -l tier=frontend``

you should see 3 nodes

## Creating the frontend Service

Configure The frontend to be external visible

``kubectl apply -f frontend-service.yaml``

Check services running
``kubectl get services``

you should see 4 services
``NAME             TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)    AGE
frontend         ClusterIP   10.97.28.230    <none>        80/TCP     19s
kubernetes       ClusterIP   10.96.0.1       <none>        443/TCP    3d19h
redis-follower   ClusterIP   10.110.162.42   <none>        6379/TCP   5m48s
redis-leader     ClusterIP   10.103.78.24    <none>        6379/TCP   11md
``

## Viewing the Frontend Service via kubectl port-forward

``kubectl port-forward svc/frontend 8080:80``

the response should be simular 

``Forwarding from 127.0.0.1:8080 -> 80
Forwarding from [::1]:8080 -> 80``

load the page [http://localhost:8080](http://localhost:8080)

## Viewing the Frontend Service via LoadBalancer

If you deployed the frontend-service.yaml manifest with type: LoadBalancer you need to find the IP address to view your Guestbook.

``kubectl get service frontend``

The response should be like

``NAME       TYPE           CLUSTER-IP      EXTERNAL-IP        PORT(S)        AGE
frontend   LoadBalancer   10.51.242.136   109.197.92.229     80:32372/TCP   1m
``

## Scale the Web Frontend

run this command to scale up the number of frontend Pods
``kubectl scale deployment frontend --replicas=5``

Check the pods running

``kubectl get pods``

The response should look like

``NAME                             READY   STATUS    RESTARTS   AGE
frontend-85595f5bf9-5df5m        1/1     Running   0          83s
frontend-85595f5bf9-7zmg5        1/1     Running   0          83s
frontend-85595f5bf9-cpskg        1/1     Running   0          15m
frontend-85595f5bf9-l2l54        1/1     Running   0          14m
frontend-85595f5bf9-l9c8z        1/1     Running   0          14m
redis-follower-dddfbdcc9-82sfr   1/1     Running   0          97m
redis-follower-dddfbdcc9-qrt5k   1/1     Running   0          97m
redis-leader-fb76b4755-xjr2n     1/1     Running   0          108m
``

## Scale Down WebFront

``kubectl scale deployment frontend --replicas=2``

Check the pods running

``kubectl get pods``

The response should look like
``NAME                             READY   STATUS    RESTARTS   AGE
frontend-85595f5bf9-cpskg        1/1     Running   0          16m
frontend-85595f5bf9-l9c8z        1/1     Running   0          15m
redis-follower-dddfbdcc9-82sfr   1/1     Running   0          98m
redis-follower-dddfbdcc9-qrt5k   1/1     Running   0          98m
redis-leader-fb76b4755-xjr2n     1/1     Running   0          109m
``

## Cleaning up

Run the following commands to delete all Pods, Deployments and Services
``kubectl delete deployment -l app=redis
kubectl delete service -l app=redis
kubectl delete deployment frontend
kubectl delete service frontend``

The response should look like
``
deployment.apps "redis-follower" deleted
deployment.apps "redis-leader" deleted
deployment.apps "frontend" deleted
service "frontend" deleted
``

Query the list of pods

``kubectl get pods``

the response should say somehting like:

``No resources found in default namespace.``
