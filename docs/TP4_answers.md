Lab 4: Kubernetes

Module: DevOps

Academic Year: 2026–2027

Instructor: Dr. Ahlem Belabbaci

Team: Yasser Chiheb, Abdel Moumene Senoune

Repo: https://github.com/yasser6102003/ctf-scoreboard

Image: ghcr.io/yasser6102003/ctf-scoreboard:d3737919c994d87bc0418a55bf3062b147619824

Exercise 1 answers:

etcd: it is the memory of the cluster. Without it the cluster cannot save or remember anything (no Deployment, no pod, no Secret).

kube-scheduler: it chooses a node for each new pod. Without it new pods are never placed on a node and stay Pending.

coredns: it is the DNS of the cluster. Without it pods cannot find a Service by its name.

![01: the cluster, get nodes and get pods -A](screenshots/tp4/01-partA-cluster.png)

Exercise 2 answers:

a) A Service has a selector, a label like app: scoreboard. Kubernetes looks for the pods that have this label, puts their IP addresses in an EndpointSlice, and the Service sends the traffic to these addresses.

b) No pod has the label app: scoreboard-v2, our pod has app: scoreboard. So the EndpointSlice is empty (ENDPOINTS <unset>) and the Service has nowhere to send the traffic, even if the pod is still running. The smoke test failed at the first check. When we put the file back, the endpoint 10.244.0.5 came back and the smoke test said all good.

![02: deploy, pod 1/1, smoke test all good, endpointslices](screenshots/tp4/02-partB-deploy-smoke.png)

![03: selector app: scoreboard-v2, no endpoint](screenshots/tp4/03-ex2-selector-v2.png)

![04: selector back, endpoint back, all good](screenshots/tp4/04-ex2-selector-back.png)

Exercise 3 answers:

a) The new pod had READY 0/1 and RESTARTS 0. The old pod stayed 1/1 Running and kept answering all the traffic.

b) RESTARTS was 4 after two minutes, and then the pod went to CrashLoopBackOff.

c) The readiness probe reads /readyz, which checks the database. The startup and liveness probes read /healthz, which only checks that the app is alive. In the first change /readyz failed (503) but /healthz passed (200), so the pod was taken out of the traffic but never restarted. The log says it: "database not reachable; the service stays up and reports not ready until it is". In the second change the liveness probe also read /readyz, so it failed 3 times in a row (30 seconds) and Kubernetes restarted the container. A restart does not fix the database, so it happened again and again.

d) The problem is the database, outside the pod, so restarting the app cannot fix it. With the second configuration every pod restarts again and again at the same time and loses the requests it was answering. The pods end in CrashLoopBackOff, which waits longer and longer between restarts, so when the database comes back the app stays down even longer. With the first configuration the pods stay up and become ready again as soon as the database comes back.

![05: bad database path, logs, restarts and CrashLoopBackOff, then kubectl apply -f k8s/](screenshots/tp4/05-partC-readiness-liveness.png)

Exercise 4 answers:

a) The new pod never started: its status was ErrImagePull, because the tag does-not-exist is not on ghcr.io. The Deployment does a rolling update: it removes the old pod only when the new one is ready. The new pod never became ready, so the old pod kept running and answered the smoke test.

b) rollout undo only leaves a new revision in the rollout history of the cluster, with CHANGE-CAUSE <none>: no author, no message, no reason, no review. Nothing is written in Git. kubectl also warned that it does not update the last-applied-configuration used by kubectl apply.

c) k8s/deployment.yaml did not change. It still says the image ghcr.io/yasser6102003/ctf-scoreboard:d3737919c994d87bc0418a55bf3062b147619824, DATABASE_URL sqlite:////data/scoreboard.db, the liveness probe on /healthz and replicas: 1.

![06: bad image, ErrImagePull, smoke test all good, rollout history, undo, status](screenshots/tp4/06-partD-bad-release-rollback.png)

Exercise 5 answers:

a) None of the four. set env, patch, set image and scale changed only the cluster, not the files. A colleague who reads only the repository cannot see any of them. For Part E we chose to apply the file again, so the cluster went back to one replica and kubectl diff -f k8s/ prints nothing.

b) Argo CD (or Flux). It runs in the cluster, watches the Git repository and keeps the cluster the same as the files: a change made by hand is shown as OutOfSync and put back, so every change has to go through a commit in Git.

![07: scale to 2, kubectl diff, apply, then kubectl diff prints nothing](screenshots/tp4/07-partE-scale-diff.png)

Screenshots:

All the commands we ran on our computer are in docs/screenshots/tp4/ (command and output):

01-partA-cluster.png: kind create cluster, kubectl get nodes and kubectl get pods -A.

02-partB-deploy-smoke.png: the namespace, the Secret created with a command, kubectl apply -f k8s/, the pod 1/1, the smoke test (all good) and the endpointslices.

03-ex2-selector-v2.png: the selector changed to app: scoreboard-v2, no endpoint, the smoke test fails.

04-ex2-selector-back.png: the selector put back, the endpoint is back, all good.

05-partC-readiness-liveness.png: the bad DATABASE_URL, the new pod 0/1, the logs, the liveness probe on /readyz with the restarts and CrashLoopBackOff, then kubectl apply -f k8s/.

06-partD-bad-release-rollback.png: set image to does-not-exist, ErrImagePull, the smoke test still all good, rollout history, rollout undo and rollout status.

07-partE-scale-diff.png: scale to 2 replicas, kubectl diff, kubectl apply -f k8s/, and kubectl diff that prints nothing.
