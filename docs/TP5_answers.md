Lab 5: GitOps, Error Budgets and a Canary

Module: DevOps

Academic Year: 2026–2027

Instructor: Dr. Ahlem Belabbaci

Team: Yasser Chiheb, Abdel Moumene Senoune

Repo: https://github.com/yasser6102003/ctf-scoreboard

Argo CD watches the branch deploy, folder k8s/.

Exercise 1 answers:

a) The connection goes from the cluster to GitHub. Argo CD runs inside the cluster, connects out to GitHub and reads the deploy branch. GitHub never connects to the cluster, and it could not, because the cluster has no public address.

b) Argo CD only needs to read the repository, and our repository is public, so it needs no credential at all. The cluster's own credentials never leave the cluster. A GitHub Actions job that runs kubectl apply needs credentials with write access to the cluster (a kubeconfig) stored as a secret in GitHub, and the API server of the cluster must be reachable from the internet.

c) Argo CD (pull) is the smaller target. There is no cluster credential in GitHub to steal and the cluster API is not open to the internet. With the push method, an attacker who takes over the CI runner gets the production credentials.

![01: Argo CD installed in the namespace argocd](screenshots/tp5/01-partA-install-argocd.png)

![02: all the parts of Argo CD are ready](screenshots/tp5/02-partA-argocd-ready.png)

![03: the Application is Synced and Healthy, then committed and pushed on deploy](screenshots/tp5/03-partA-application-synced.png)

Exercise 2 answers:

a) After 20 seconds there is 1 replica (READY 1/1), not 5.

b) selfHeal: true in cluster/argocd-app.yaml. Argo CD saw that the cluster (5 replicas) did not match Git (replicas: 1) and put it back.

c) A repair made by hand is undone by Argo CD after a few seconds. The engineer thinks production is fixed, but it goes back to what Git says and the fix is lost.

d) The engineer must make the repair as a commit on the deploy branch, push it and let Argo CD apply it. Then the repair stays, and we know who did it, when and why.

![04: scale to 5 replicas, 20 seconds later it is back to 1](screenshots/tp5/04-partB-selfheal.png)

Exercise 3 answers:

a) 30 days = 30 × 24 × 60 = 43,200 minutes. The objective allows 100 % − 99.5 % = 0.5 % of failure, so 0.005 × 43,200 = 216 minutes of total failure (3 h 36 min) per month.

b) We ran the 200 requests two times: ok=152 err=48 (0.24), then ok=165 err=35 (0.175). Together that is 83 errors out of 400 requests, so 0.2075. It is very close to 0.2: each request fails at random with a 20 % chance, so one run is a bit above and the other a bit below. The metric of the app shows the same numbers: status 5xx = 83 and status 2xx = 317.

c) The objective allows an error ratio of 0.005. We have 0.2075, which is 0.2075 / 0.005 = 41.5 times too fast. The budget of 30 days is spent in 30 / 41.5 ≈ 0.72 days, about 17 hours. (With exactly 0.2 it would be 30 / 40 = 0.75 days = 18 hours.)

d) We found the metric scoreboard_http_requests_total. This alert fires when more than 0.5 % of the requests to /scoreboard fail over the last 5 minutes:

```
sum(rate(scoreboard_http_requests_total{route="/scoreboard",status="5xx"}[5m]))
/
sum(rate(scoreboard_http_requests_total{route="/scoreboard"}[5m]))
> 0.005
```

![05: ERROR_RATE 0.2 committed and pushed, the two runs of 200 requests and the metrics](screenshots/tp5/05-partC-errors-metrics.png)

Exercise 4 answers:

a) git revert leaves a commit in Git: d10207b, with the author, the date and the message Revert "deploy: inject 20% errors on /scoreboard". It points to the commit it cancels (00ed235), everyone can see it on GitHub and it can be reverted again. kubectl rollout undo in lab 4 only left a new revision number in the history of the cluster, with CHANGE-CAUSE <none>: no author, no reason, nothing in Git, and it is lost if the cluster is deleted.

b) After our git revert, nothing changes: the k8s/ files on main are the same as on deploy now (no ERROR_RATE, one replica), so kubectl apply changes nothing. And if they were different, Argo CD (selfHeal) would put back what deploy says within seconds. After rollout undo, the undo exists only in the cluster and not in any file, so kubectl apply -f k8s/ replaces the cluster with what the files say and the undo is lost without anyone noticing.

![06: git revert and push, Argo CD rolls the app back](screenshots/tp5/06-partC-revert.png)

Exercise 5 answers:

a) 13 answers were decay (the normal version) and 7 were static (the canary).

b) The number of pods. The Service sends each request to one of its 4 ready pods, chosen at random: 3 normal pods and 1 canary. So we expect about 3/4 decay and 1/4 static (15 and 5). With only 20 requests, chance gave 13 and 7.

c) Run 9 normal pods and 1 canary (replicas: 9 in k8s/deployment.yaml). Then 1 pod out of 10 is the canary and it gets about 10 % of the traffic.

d) Argo CD keeps the cluster the same as Git. With kubectl delete the canary would disappear only from the cluster, its file would still be in Git, so Argo CD (selfHeal) would create it again within seconds. With git rm the file leaves Git, Argo CD deletes the canary (prune), and our decision to reject it is recorded as a commit: who, when and why, and it can be reverted.

e) The program uses the error ratio of the canary: 5xx requests divided by all requests, from scoreboard_http_requests_total, counted only on the canary pods (it can also use the latency, p99). The rule: compare the canary with the normal version for a few minutes. If the error ratio of the canary is higher than the normal version (or above the allowed 0.5 %), remove the canary automatically; if not, give it more traffic step by step until it replaces the old version. Argo Rollouts and Flagger are tools that do this.

![07: the canary file, replicas: 3, committed and pushed](screenshots/tp5/07-partD-canary-files.png)

![08: 3 normal pods and 1 canary, 13 decay and 7 static](screenshots/tp5/08-partD-canary-traffic.png)

![09: git rm of the canary, Argo CD deletes it, 3 pods left](screenshots/tp5/09-partD-reject-canary.png)

Commits on the deploy branch:

05416f9 deploy: add the Argo CD application

00ed235 deploy: inject 20% errors on /scoreboard

d10207b Revert "deploy: inject 20% errors on /scoreboard"

0614b66 deploy: canary with static scoring

2967ab9 deploy: reject the canary

Screenshots:

All the commands we ran on our computer are in docs/screenshots/tp5/ (command and output):

01-partA-install-argocd.png: the deploy branch, the namespace argocd and the installation of Argo CD.

02-partA-argocd-ready.png: kubectl wait, all the parts of Argo CD are ready.

03-partA-application-synced.png: cluster/argocd-app.yaml, kubectl apply, Synced and Healthy, the refresh function, the commit and the push on deploy.

04-partB-selfheal.png: scale to 5 replicas, after 20 seconds there is 1 replica.

05-partC-errors-metrics.png: ERROR_RATE added and pushed, the two runs of 200 requests and the metrics of /scoreboard.

06-partC-revert.png: git revert, push, and the rollout.

07-partD-canary-files.png: k8s/deployment-canary.yaml, replicas: 3, the diff, the commit and the push.

08-partD-canary-traffic.png: the pods with the column TRACK and the 20 answers of /version.

09-partD-reject-canary.png: git rm, commit, push, and the canary is deleted.
