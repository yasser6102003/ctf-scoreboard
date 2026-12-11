Lab 6: Supply Chain and Measurement

Module: DevOps

Academic Year: 2026–2027

Instructor: Dr. Ahlem Belabbaci

Team: Yasser Chiheb, Abdel Moumene Senoune

Repo: https://github.com/yasser6102003/ctf-scoreboard

Image scanned in parts A and B: ghcr.io/yasser6102003/ctf-scoreboard:1397fc38d83c48e50ff94b6395b3cfdac4b6b194

Image attested and deployed in parts C and D: ghcr.io/yasser6102003/ctf-scoreboard@sha256:144fdad9a49dc8b4fb22747062a3f8a6b97369ffee560e6eb1143ee5c1bdf4cb (commit 53252103c14af66eed796b8f4b401c74f39e36ef)

Exercise 1 answers:

a) The SBOM has 126 packages (125 real packages and 1 entry for the image itself). By type there are 87 deb, 25 python and 13 binary. In requirements.txt we declared 7 packages.

b) We only wrote 7 Python packages, but the image has a lot more. For Python there are 25 and not 7, because each package we declared brings its own dependencies (for example requests brings urllib3), and our own app is in the list too. The 87 deb packages are operating system packages that come from the base image python:3.12-slim (Debian), like libc, openssl and zlib. We never wrote them anywhere. The 13 binary are programs found as files, like the Python interpreter itself.

c) pip-audit could only see the Python packages, because it starts from requirements.txt. It could not see the 87 Debian packages or the binaries. That is why it never saw the zlib1g problem that Trivy found in lab 3.

![01: syft, the number of packages, the count by type and requirements.txt](screenshots/tp6/01-partA-sbom.png)

Exercise 2 answers:

a) With --only-fixed grype found 0 critical and 31 high. They are 11 different CVEs in openssl and libc, and the same CVE is counted again for each package (libssl3t64, openssl, openssl-provider-legacy, libc6, libc-bin). In lab 3 Trivy found 0 critical and 2 high, both in zlib1g. So grype found a lot more and zlib1g is not in the list anymore. It is not exactly the same test: the image is newer, the scan is weeks later with new advisories, and it is another scanner. The gate with --fail-on high failed with exit=2.

b) Each scanner has its own vulnerability database, updated at different times, and it matches the packages in its own way. For example grype counts one openssl CVE three times, and it shows python as an unknown package with CVEs that Debian maybe already patched.

c) The SBOM is the exact list of what was in the image that day. When a new advisory comes out we just scan the file again with grype sbom:./sbom.spdx.json, and in a few seconds we know if we are affected and which package to fix, without pulling or rebuilding the image.

![02: grype on the SBOM, the summary and the start of the table](screenshots/tp6/02-partB-grype-scan.png)

![03: grype with --fail-on high, ERROR and exit=2](screenshots/tp6/03-partB-grype-gate.png)

Exercise 3 answers:

a) The verification says that the image with digest sha256:144fdad9... was built by the repository yasser6102003/ctf-scoreboard, with the workflow .github/workflows/ci.yml on refs/heads/main. It was signed by the same repository and workflow, with an identity given by GitHub Actions (token.actions.githubusercontent.com). It is a SLSA provenance statement, so it says how the image was built and from which source, and our image is tagged with the commit 5325210. For nginx the verification failed with HTTP 404 and exit=1, because our workflow never built it.

b) It does not prove that the source code is honest. If someone puts a backdoor in the code, or in the build, our workflow still builds and signs the image normally. The signature links the image to who built it, not to good code.

c) id-token: write lets the job ask GitHub for a short identity token that says "I am the workflow ci.yml of yasser6102003/ctf-scoreboard on main". A certificate authority gives a certificate for this identity that lasts only a few minutes, the attestation is signed with it and the signature is written in a public log. The certificate expires right away, so there is no key that we have to keep or that someone can steal.

![04: the two permissions and the attest step in ci.yml, the commit and pull request 18](screenshots/tp6/04-partC-ci-attest.png)

![05: the run on main, verify and image green, with the step actions/attest](screenshots/tp6/05-partC-run-main.png)

![06: gh attestation verify on our image (exit=0) and on nginx (exit=1)](screenshots/tp6/06-partC-verify.png)

Verification output (our image):

Loaded 1 attestation from GitHub API. Verification succeeded! Build repo: yasser6102003/ctf-scoreboard. Build workflow: .github/workflows/ci.yml@refs/heads/main. Signer repo: yasser6102003/ctf-scoreboard. Signer workflow: .github/workflows/ci.yml@refs/heads/main. exit=0

Verification output (nginx):

Loading attestations from GitHub API failed. Error: HTTP 404: Not Found. exit=1

Exercise 4 answers:

a) A tag like :5325210... is a label. Anyone who can push to the registry (us, our pipeline, or someone who steals the token) can push another image with the same tag, and then the name points to something else. A digest like @sha256:144fdad9... is the hash of the image itself, so nobody can change what it points to: another image would have another digest. And the attestation is attached to this digest, so we are sure the cluster runs the image we checked.

b) We keep the human information next to the hash. In k8s/deployment.yaml we wrote a comment on the same line: commit 5325210, attested by ci.yml. The commit message also says it: deploy: pin the attested image by digest. Tools like Renovate or Dependabot can also change the digest with pull requests that say which version it is.

![07: docker pull, the digest, and the new image line in k8s/deployment.yaml on deploy](screenshots/tp6/07-partD-digest.png)

![08: commit and push on deploy, refresh, rollout and /version with commit 53252103](screenshots/tp6/08-partD-deploy-version.png)

Exercise 5 answers:

a) Deployment frequency: 5 deployments, 4 on 5 December and 1 on 10 December, so about one per day in this period. It comes from the git log with --grep='^deploy:'. The assumption is that one deploy: commit is one deployment (if we count the revert as a deployment too it is 6).

Lead time for changes: about 40 minutes. The attestation change was committed at 20:28 (0f98875), merged at 20:44 (5325210), pinned on deploy at 20:58 (d71add2), and /version showed it running at about 21:10. It comes from the commit times in git log and from the /version check. The assumption is that lead time goes from the first commit of the change until it runs in the cluster. Most of the time was waiting for the review and a download of the image that was cut.

Change failure rate: 1 out of 5, so 20 %. It comes from the git log with grep 'deploy:|Revert': one deploy: commit has a revert. The assumption is that a failure is a deployment that was reverted (if the rejected canary also counts as a failure it is 2 out of 5, so 40 %). The old revert of 17 October is from lab 1 and it is not a deployment.

Time to restore: 2 minutes 18 seconds, between the bad deployment at 19:50:32 and the revert at 19:52:50. It comes from the times in the same git log. The assumption is that the failure started with the deployment and ended with the revert.

The pipeline on main had 7 runs, all success (gh run list).

b) The time to restore cannot be measured honestly from this history. Git only shows when the bad change was deployed and when it was reverted, not when the problem really started, when someone noticed it, or when the users were fine again. And a problem fixed without a revert does not appear at all. For each incident we should write at that moment: when it started, when it was detected, when it was fixed, which change caused it, and how it was fixed.

c) First, remove the checks (the tests, the scanners, the review) so changes go out faster. There are more deployments but also more bugs and vulnerabilities for the users. Second, cut the work into many small or useless deployments just to make the number bigger, and fix problems with quick hotfixes instead of fixing them well. The frequency goes up, but the failures go up too.

![09: the deployments per day, the deploy and revert commits, and the runs on main](screenshots/tp6/09-partE-dora.png)

Screenshots:

All the commands we ran on our computer are in docs/screenshots/tp6/ (command and output):

01-partA-sbom.png: syft scan, the 126 packages, the count by type and requirements.txt.

02-partB-grype-scan.png: grype on the SBOM with --only-fixed.

03-partB-grype-gate.png: grype with --fail-on high, ERROR and exit=2.

04-partC-ci-attest.png: the change in ci.yml, the commit and pull request 18.

05-partC-run-main.png: the run on main with the step actions/attest.

06-partC-verify.png: gh attestation verify on our image and on nginx.

07-partD-digest.png: docker pull, docker inspect and the image line by digest.

08-partD-deploy-version.png: the commit on deploy, refresh, rollout status and /version.

09-partE-dora.png: the git log commands and gh run list.
