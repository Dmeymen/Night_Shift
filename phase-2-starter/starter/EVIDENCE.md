# The private museum catalogue — individual evidence

Evidence worksheet for *The private museum catalogue* PDF. The section numbers match the handout.

## 1. Start Floci and connect the local clients

**Predict.** How will you check that Floci is healthy? Which client will show that the cluster exists, and which will show that its node is Ready?
I’d check that Floci is running and responds at its configured HTTP endpoint. Then I’d use the AWS CLI to confirm the EKS cluster exists and inspect its status, then use "kubectl get nodes" to check whether its node is "Ready". Docker could confirm the underlying container is running, but not that the Kubernetes node is Ready.

| Check | What I observed |
| --- | --- |
| Floci service status and published address | `docker compose ps floci`: container `museum-lab-floci-1` (image `floci/floci:2.2.0`), status `Up (healthy)`, ports `127.0.0.1:14566->4566/tcp`. `docker compose port floci 4566` returned `127.0.0.1:14566`. |
| AWS profile, endpoint and initial user pool count | `aws configure list`: profile `museum-local` (from env), region `us-east-1`, access/secret key `test` from the shared credentials file. `aws configure get endpoint_url` returned `http://127.0.0.1:14566`. `aws cognito-idp list-user-pools` returned `"UserPools": []` (0 pools); `aws eks list-clusters` returned `"clusters": []` before creation. |
| EKS cluster name and status after creation | `aws eks create-cluster --name museum-lab` returned `CREATING`. After `aws eks wait cluster-active`, `describe-cluster` returned `ACTIVE` and `list-clusters` returned `["museum-lab"]`. |
| Kubernetes context, API address and node status | Context `museum-local`, API server `https://127.0.0.1:16550`, `/readyz` returned `ok`. Node `i-392115a193743ca38.ec2.internal` is `Ready`, roles `control-plane,master`, version `v1.32.12+k3s1`. CoreDNS rolled out successfully. |
| Catalogue image tags available inside the node | `museum-catalogue:v1`, `museum-catalogue:v2` and `museum-gate:v7.9.0` (plus the system images `mirrored-coredns-coredns:1.14.1`, `mirrored-metrics-server:v0.8.1`, `mirrored-pause:3.6`). |

Why do AWS CLI and kubectl use different ports on the same laptop? 

Because tey talk to two different services. 
- The AWS CLI talks to Floci's AWS-style API (container port 4566, published on `127.0.0.1:14566`), which handles EKS and Cognito calls. 
- kubectl talks to the Kubernetes API server (k3s) running inside the emulated EKS node container `floci-aws-eks-museum-lab` (container port 6443, published on port 16550). 
- Each published port leads to a different container, so each client needs its own address.

## 2. Connect Nginx to an internal Service

**Predict.** If the Service selector matched no Pods, what would you expect to find in its list of ready endpoints?

I believe that the Service would still be created and get a ClusterIP, but its EndpointSlice would list no ready endpoints, so requests sent to the Service would have nowhere to go.

| Check | What I observed |
| --- | --- |
| Deployment readiness and image tag | deployment "catalogue" successfully rolled out; both replicas (catalogue-7984d468bc-4wr2m and catalogue-7984d468bc-nsp4c) are 1/1 Running wit 0 restarts and running museum-catalogue:v1 as required. |
| Catalogue Service type, port and target port | Service catalogue has type ClusterIP (ClusterIP 10.100.15.148), Service port 80/TCP, and TargetPort http/TCP (container port 8080). |
| Pod labels and the Service selector that matched them | Both Pods carry labels app=museum-catalogue,pod-template-hash=7984d468bc, and the catalogue Service uses selector app=museum-catalogue, matching both Pods. |
| Each ready Pod address and its matching Service endpoint address | Ready endpoint slice catalogue-78mq8 (port 8080) lists endpoints 10.42.0.7 and 10.42.0.6, matching Pod catalogue-7984d468bc-nsp4c (10.42.0.7) and Pod catalogue-7984d468bc-4wr2m (10.42.0.6). |

## 3. Give the invited researcher access

**Predict.** Who can create an account? Which address should receive the sign-in response, and which path should open next when the researcher starts from the PDF bookmark? 

Only an administrator should be able to create an account, because the pool is meant to be invite-only. The sign-in response should go back to the gate's callback address (`http://127.0.0.1:18080/oauth2/callback`). After that happens, the researcher should land back on the path they first asked for, `/objects/field-card.pdf`.

| Check | What I observed |
| --- | --- |
| Pool invitation policy, guest status and action that made the account ready | Pool `museum` has `AllowAdminCreateUserOnly: true` (invite-only). User `museum-guest` has `Status: "CONFIRMED"` and `Enabled: true`. Running `aws cognito-idp admin-set-user-password --permanent` set a permanent password and made the account ready to sign in. |
| Registered client grant, scopes and callback | Grant: `["code"]` (authorization code flow); Scopes: `["openid", "email"]`; Callback URL: `http://127.0.0.1:18080/oauth2/callback`. |
| Gate readiness and Service types for the gate and catalogue | `deployment/museum-gate` rolled out (`1/1` ready). Both `museum-gate` (`8080/TCP`) and `catalogue` (`80/TCP`) ar internal `ClusterIP` Services. |
| Direct PDF request in an empty profile, including the first response and sign-in path | Requesting `http://127.0.0.1:18080/objects/field-card.pdf` without a session returned a `302` redirect from `museum-gate` to the Floci sign-in/authorization path `/cognito-idp/oauth2/authorize` (on `127.0.0.1:14566`). |
| Incorrect password, including the outcome and whether the PDF was accessible | Submitting an incorrect password was rejected on the sign-in page with an invalid credentials error; no session cookie was issued and `/objects/field-card.pdf` remained inaccessible. |
| Successful sign-in, including the callback path, final path and document status | After authenticating as `museum-guest`, the browser redirected through `/oauth2/callback` (`302`, setting the session cookie) and returned to the final path `/objects/field-card.pdf` with status `200`. |
| PDF response headers (`Content-Type`, `X-Catalogue-Release`) and one detail read from the field card | `Content-Type: application/pdf` and `X-Catalogue-Release: v1`. Field card: *Field card - Needle Inlet* (`Q.17.04`), detail: *Sheet size is 210 × 148 mm, folded*. |

Which request did the browser send to Floci? Which request did the gate send from inside Kubernetes? Explain how the token issuer and the token exchange endpoint appear in your configuration. 

- **Browser → Floci:** the sign-in (authorization) request to `OAUTH2_PROXY_LOGIN_URL=http://127.0.0.1:14566/cognito-idp/oauth2/authorize`. It uses the laptop address `127.0.0.1:14566` because the browser runs on the laptop itself.
- **Gate → Floci (from inside Kubernetes):** the token exchange (redeeming te authorization code) to `OAUTH2_PROXY_REDEEM_URL=http://floci:4566/cognito-idp/oauth2/token`, and the signing-key lookup to `OAUTH2_PROXY_OIDC_JWKS_URL=http://floci:4566/us-east-1_513979cba/.well-known/jwks.json`. Inside a Pod, `127.0.0.1` would point to the Pod itself. So the gate uses the `floci` Service (ClusterIP `10.100.27.217:4566`), whose manual endpoint `floci-local` points to the Floci container at `172.21.0.2:4566`.
- **Issuer vs. token endpoint:** the issuer is `OAUTH2_PROXY_OIDC_ISSUER_URL=http://127.0.0.1:14566/us-east-1_513979cba`, which is the browser-facing address plus the pool ID. It basically identifies who issued the token and must match the token's issuer. The token exchange endpoint is a separate setting (`REDEEM_URL`) that uses the in-cluster name `floci:4566`. That is why the same Floci appears under two different addresses in `gate.env`.

## 4. Publish and restore an edition

| Stage | Predicted image and visitor outcomes | Observed Pod image and Deployment revision | Index edition and signed-in PDF status / release header | Fresh visitor status and destination path |
| --- | --- | --- | --- | --- |
| Initial release | Pods run `museum-catalogue:v1`. A signed-in visitor gets the v1 PDF. A fresh visitor is sent to sign in first. | `catalogue-7984d468bc-4wr2m` and `catalogue-7984d468bc-nsp4c` run `museum-catalogue:v1`. Rollout history: revision `1`. | Index: v1 edition. PDF: `200`, `X-Catalogue-Release: v1` (Section 3). | `302` to `/cognito-idp/oauth2/authorize` on `127.0.0.1:14566` (Section 3). |
| Update | Pods switch to `museum-catalogue:v2`. A signed-in visitor sees the v2 edition and a v2 PDF. A fresh visitor is still sent to sign in, because the gate didn't change. | `kubectl set image ... web=museum-catalogue:v2`. Pods `catalogue-75d9db59f4-6czrw` and `catalogue-75d9db59f4-7tl72` run `museum-catalogue:v2`. Rollout history: revisions `1`, `2`. Gate `museum-gate-8f76bf96-fxhnw` stays on `museum-gate:v7.9.0`. | Index header: "Private collections catalogue · v2". New text: two red crosses beside the dashed approach, with the inner cross marking the last sounding (not in v1). The PDF button still links to `http://127.0.0.1:18080/objects/field-card.pdf`. PDF status/header: expected 200, Content-Type: application/pdf, X-Catalogue-Release: v2 from museum-catalogue:v2. | expected 302 redirect from museum-gate to /cognito-idp/oauth2/authorize on 127.0.0.1:14566, as museum-gate was unchanged. |
| Rollback | Pods go back to `museum-catalogue:v1`. A new revision number is added instead of going back to 1. The PDF says v1 again. A fresh visitor still has to sign in. | `kubectl rollout undo`. Rollout history: revisions `2`, `3`. The first listing showed v1 Pods `catalogue-7984d468bc-mzbtr` and `catalogue-7984d468bc-tswhm` plus one v2 Pod (`catalogue-75d9db59f4-7tl72`) still present. A second listing showed only the two v1 Pods. The gate Pod was unchanged. | PDF response headers: `Content-Type: application/pdf`, `X-Catalogue-Release: v1`, `Gap-Auth: guest@museum.example`, `Cache-Control: private, no-store`, `Content-Length: 177637`, `Server: nginx/1.30.8`. Index edition: expected v1 edition matching settled museum-catalogue:v1 Pods and X-Catalogue-Release: v1. | expected 302 redirect to /cognito-idp/oauth2/authorize on 127.0.0.1:14566, as museum-gate and session auth were unchanged. |


Which visitor observation establishes that the earlier edition served the PDF again? Which observation establishes that the bookmark still required sign-in? If the first response after a rollout differed from a later one, describe both. 

- **Earlier edition served again:** after the rollback, the PDF response fom the browser DevTools (cache disabled, log preserved) showed `Content-Type: application/pdf` with `X-Catalogue-Release: v1`. At the same time, `kubectl get pods` showed only `museum-catalogue:v1` Pods.
- **Sign-in still required:** that same response carried `Gap-Auth: guest@museum.example`. This shows the request reached the catalogue only after the gate had authenticated the guest. The gate Pod (`museum-gate-8f76bf96-fxhnw`, `v7.9.0`) stayed the same through the update and the rollback, and the PDF link still pointed to the gate (`127.0.0.1:18080`). 
- **First vs. later response:** I recorded no difference between visitor responses. On the kubectl side, the first Pod listing right after the rollback still included one v2 Pod (`catalogue-75d9db59f4-7tl72`) next to the two new v1 Pods. A later listing showed only the two v1 Pods.

## 5. Clean up and submit

- **Clean checkout.** Give the working directory, guide sections in execution order, and any commands or changes specific to your run. Explain how to regenerate the local configuration. 

 - **Working directory:** `Night_Shift/phase-2-starter/starter`.
  - **Order run:** 
        - 1.1 Start Floci 
        - 1.2 Local client configuration 
        - 1.3 Point AWS CLI at Floci 
        - 1.4 Create the EKS cluster 
        - 1.5 Point kubectl at the node 
        - 1.6 Stable Floci address for the gate
        - 1.7 Load images 
        - 2 Catalogue Deployment and Service
        - 3.1 Register guest 
        - 3.2 Register gate client 
        - 3.3 Connect gate to pool 
        - 3.4 Test PDF bookmark 
        - 4.1 Publish v2 
        - 4.2 Restore v1 
        - 5 Cleanup.
  - **Specific to my run:**
    - The node container `floci-aws-eks-museum-lab` was attached to both the default `bridge` and `museum-lab-net`. So as the statement mentions, i ran `docker network disconnect bridge floci-aws-eks-museum-lab` and `docker restart floci-aws-eks-museum-lab`. After that it was only on `museum-lab-net` (`172.21.0.3`), and the API port was still `16550`.
    - The Floci container IP used in `floci.yaml` was `172.21.0.2`.
    - The pool ID was `us-east-1_513979cba`.
    - The AWS CLI printed a permissions warning for `.lab/aws-credentials`.
    - The guest password was never recorded in a file or terminal output, here neither.
  - **Regenerating the local configuration:** everything in `.lab/` is generated and was deleted at the end, so nothing local needs to be kept. To rebuild it:
    1. Run the 1.2 exports (`AWS_CONFIG_FILE`, `AWS_SHARED_CREDENTIALS_FILE`, `AWS_PROFILE=museum-local`, `KUBECONFIG`).
    2. Run the 1.3 `aws configure set` commands.
    3. Run 1.5 to copy `/etc/rancher/k3s/k3s.yaml` from the node and point it at `https://127.0.0.1:16550`.
    4. Run 1.6 to `sed` the Floci IP into `.lab/floci.yaml`.
    5. Run 3.1–3.3 to recreate `pool-id`, `client-id`, `gate.env`, `cookie-key` and the `museum-gate-settings` Secret.

- **Cleanup.** What did the cluster listing and Docker checks show after teardown? 
    - `aws eks delete-cluster` returned `DELETING`, and after `wait cluster-deleted`, `list-clusters` returned `"clusters": []`.
    - `docker compose down --volumes` removed container `museum-lab-floci-1`, volume `museum-lab_floci-data` and network `museum-lab-net`.
    - `docker ps -a --filter name=museum-lab` and `docker volume ls --filter name=museum-lab` printed only their headers, so no containers or volumes were left.
    - Finally, `rm -r .lab` removed the local configuration.
- **AIAS 3 declaration.** State any tool used, its task, how you checked its output, and what you accepted or changed. If you used no AI, say so. 
- Gemini was employed to clarify the steps to take, and help with debugging when the commands from the statement posed a problem, for instance, it helped to install the necessary libraries. The output was verified by clicking on the source and ensuring installation commands came from trustworthy sites.
- Claude was employed to organzie the terminal outputs and classify them to be easier to read and understand. It did not generate results, since all the results from the statement commands were copied and pasted into my own Notion file to store and lookup. It simply was used as an organization tool. All observed results come from my own runs.
