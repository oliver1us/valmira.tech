---
title: "How to create a limited-access kubeconfig in Kubernetes"
slug: "limited-access-kubeconfig"
date: 2026-12-10
description: "Create a temporary kubeconfig to inspect resources, read logs, and open a port-forward in one namespace. Verify what it allows and what it denies."
tags: ["Kubernetes", "RBAC"]
ShowToc: true
TocOpen: true
---

{{< test-shortcut target="check-access-using-the-generated-file" label="Jump to the permission checks" >}}

To troubleshoot an application, you need to see its pods, read their logs, and connect to a port. You don't need a copy of the administrator's kubeconfig. Create a `ServiceAccount`, bind it to a `Role` in the application's namespace, and issue a temporary token. The resulting file, `guest.kubeconfig`, should let you list those pods but deny the same request in `kube-system`.

**Before you start:** you'll need Bash, a `kubectl` version with `kubectl create token`, and a Kubernetes cluster with RBAC. Your administrator context must be able to create the account, its permissions, and its token. Choose a namespace other than `kube-system`, which we'll use to test the access boundary. To try logs and port forwarding, choose a running pod with a known port. Use the same Bash session in a private directory outside any repository.

## What `guest` will be able to do

| Task | Permissions in this example |
|---|---|
| Inspect pods, Services, ConfigMaps, Deployments, StatefulSets, DaemonSets, ReplicaSets, and Ingresses | `get`, `list`, and `watch` in the selected namespace |
| Read logs and open a port-forward | Only to pods in that namespace |
| Read Secrets, open a shell with `exec`, or delete pods | None |
| List namespaces | Optional; you don't need it to look up pods in a known namespace |

A port-forward lets you interact with the application listening on the port; this is not read-only access. Logs and ConfigMaps can also contain sensitive information. If you don't need them, remove those resources from the `Role`.

## Create the identity

Set `TARGET_NS` to the namespace where the application runs. `example-a` is a sample value. Check your context before creating anything.

```bash
export TARGET_NS=example-a
kubectl config current-context
kubectl get namespace "$TARGET_NS"
```

If the namespace doesn't exist and you want an empty one for the permission checks, create it with `kubectl create namespace "$TARGET_NS"`. Continue only on the intended cluster. Create a new account; if `guest` already exists in `default`, stop rather than reusing an identity with existing permissions.

```bash
kubectl create serviceaccount guest -n default
```

`default` is the account's namespace, not the scope of its permissions. Kubernetes will see `system:serviceaccount:default:guest` on every request that uses the file. To distinguish people in audit logs, use individual identities, for example via OIDC.

## Grant access in the selected namespaces

Create the `Role` and its `RoleBinding` **in the application's namespace**. The subject of the binding points **to the account in `default`**.

![The guest-reader RoleBinding in example-a binds the default/guest account to the guest-reader Role in that namespace.](rbac-scope.svg)

*Conceptual diagram. The RoleBinding's namespace limits where the permissions apply; the ServiceAccount's namespace identifies which account receives them.*

```bash
kubectl create -f - <<EOF
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: guest-reader
  namespace: "${TARGET_NS}"
rules:
  - apiGroups: [""]
    resources: ["pods", "services", "configmaps"]
    verbs: ["get", "list", "watch"]
  - apiGroups: ["apps"]
    resources: ["deployments", "statefulsets", "daemonsets", "replicasets"]
    verbs: ["get", "list", "watch"]
  - apiGroups: ["networking.k8s.io"]
    resources: ["ingresses"]
    verbs: ["get", "list", "watch"]
  - apiGroups: [""]
    resources: ["pods/log"]
    verbs: ["get"]
  - apiGroups: [""]
    resources: ["pods/portforward"]
    verbs: ["get", "create"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: guest-reader
  namespace: "${TARGET_NS}"
subjects:
  - kind: ServiceAccount
    name: guest
    namespace: default
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: guest-reader
EOF
```

Continue only if both objects were created without errors. `pods/log` and `pods/portforward` are subresources: permission to read a pod doesn't grant access to its logs or ports. [RBAC permissions add up](https://kubernetes.io/docs/reference/access-authn-authz/rbac/); other bindings for the account or its groups can grant additional access.

Need access in another namespace? In a second terminal, set `TARGET_NS` to its name and repeat just the `Role` and `RoleBinding` block. The same account and kubeconfig work in both; choose the destination with `-n`.

## Generate `guest.kubeconfig` with a temporary token

Save this block as `build-kubeconfig.sh`. It takes only the server URL and its certificate authority (CA) from your current context, not the administrator's credentials. The cluster must have a CA configured, and the machine that will use the file must be able to reach the URL.

```bash
#!/usr/bin/env bash
set +x
set -euo pipefail
umask 077
set -o noclobber
: "${TARGET_NS:?Set TARGET_NS first}"

server=$(kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}')
ca=$(kubectl config view --raw --minify --flatten \
  -o jsonpath='{.clusters[0].cluster.certificate-authority-data}')
: "${server:?Missing API server URL}" "${ca:?Missing cluster CA}"
token=$(kubectl create token guest -n default --duration=1h)
: "${token:?Missing guest token}"

cat > guest.kubeconfig <<EOF
apiVersion: v1
kind: Config
clusters:
- name: lab
  cluster:
    server: ${server}
    certificate-authority-data: ${ca}
users:
- name: guest
  user:
    token: ${token}
contexts:
- name: guest@lab
  context:
    cluster: lab
    user: guest
    namespace: "${TARGET_NS}"
current-context: guest@lab
EOF
```

```bash
bash build-kubeconfig.sh
```

The script creates the file with restricted permissions and won't overwrite an existing regular file. `--duration=1h` requests one hour; the server determines the actual lifetime. Transfer the file privately: anyone holding it can use the token until it expires. The context's namespace sets a default; RBAC enforces the limit.

## Check access using the generated file

The `guest` function uses the new file without changing your usual context. Each comment gives the expected answer; `kubectl auth can-i` returns a nonzero exit code when the answer is `no`.

```bash
guest() { kubectl --kubeconfig=./guest.kubeconfig "$@"; }

guest auth can-i list pods -n "$TARGET_NS"                           # yes
guest auth can-i get pods --subresource=log -n "$TARGET_NS"          # yes
guest auth can-i create pods --subresource=portforward -n "$TARGET_NS" # yes
guest auth can-i get secrets -n "$TARGET_NS"                         # no
guest auth can-i create pods --subresource=exec -n "$TARGET_NS"      # no
guest auth can-i delete pods -n "$TARGET_NS"                         # no
guest auth can-i list pods -n kube-system                            # no
```

![Using the same kubeconfig, guest lists sample-pod as Running in example-a; listing pods in kube-system returns Forbidden.](guest-pods-rbac.png)

*Transcript from the iximiuz Labs test (K3s): the same `guest` account sees `sample-pod` in `example-a` and gets `Forbidden` in `kube-system`.*

To try the actual task, list the pods and set the three variables: choose a running pod, its application's port, and an available local port. For a multi-container pod, add `-c` and the container name to the `logs` command.

```bash
guest get pods -n "$TARGET_NS"
POD=sample-pod
POD_PORT=80
LOCAL_PORT=8080
guest logs -n "$TARGET_NS" "$POD" --tail=20
guest port-forward -n "$TARGET_NS" "pod/$POD" "$LOCAL_PORT:$POD_PORT"
```

While the tunnel is open, connect your client to `localhost` on the local port you chose. Close the tunnel with `Ctrl+C`. If you're investigating why a Deployment reverted to its previous replica count, [What is GitOps? The case of the disappearing replica]({{< relref "/posts/que-es-gitops" >}}) explains what to compare its state with.

## Optional: allow listing namespaces

If you also need to discover namespace names, create these objects **as the administrator**. Continue only if both are new; check the result with the limited identity:

```bash
kubectl create clusterrole guest-list-namespaces --verb=get,list --resource=namespaces &&
  kubectl create clusterrolebinding guest-list-namespaces \
    --clusterrole=guest-list-namespaces --serviceaccount=default:guest &&
  guest get namespaces
```

The permission is cluster-scoped because Namespace objects don't belong to a namespace. It lets you read their metadata, not the pods they contain.

## When the result doesn't match

| Symptom | What to check |
|---|---|
| `Unauthorized` when reusing the file | The token may have expired. From the authorized context, generate another file in a new private directory. |
| `Forbidden` when reading logs or opening a tunnel | As the administrator, check `kubectl get rolebinding guest-reader -n "$TARGET_NS" -o yaml`, the `Role` it references, and the verb for the subresource. |
| `yes` where you expected `no` | Confirm you used `guest` and inspect the bindings for the account and its groups. A narrower role doesn't revoke existing permissions. |
| The tunnel opens but the connection is refused | Check that the pod is running and the application is listening on the remote port you chose. |

To withdraw access to the pods, delete the binding **as the administrator** in each namespace where you created it. If you enabled namespace listing, also remove its `ClusterRoleBinding` with `kubectl delete clusterrolebinding guest-list-namespaces`. With the token still valid, repeat the check that previously returned `yes`:

```bash
kubectl delete rolebinding guest-reader -n "$TARGET_NS"
guest auth can-i list pods -n "$TARGET_NS"  # no
```
