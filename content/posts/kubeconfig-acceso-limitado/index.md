---
title: "Cómo crear un kubeconfig con acceso limitado en Kubernetes"
date: 2026-12-10
description: "Crea un kubeconfig temporal para consultar recursos, leer logs y abrir un port-forward en un namespace. Verifica qué permite y qué deniega."
tags: ["Kubernetes", "RBAC"]
ShowToc: true
TocOpen: true
---

{{< test-shortcut target="comprobar-el-acceso-con-el-archivo-generado" label="Ir a comprobar los permisos" >}}

Para investigar una aplicación necesitas ver sus pods, leer sus logs y conectarte a un puerto, no una copia del kubeconfig de administrador. Crea una `ServiceAccount`, asígnale un `Role` en el namespace de la aplicación y emite un token temporal. El archivo resultante, `guest.kubeconfig`, debe permitir listar esos pods y denegar la misma consulta en `kube-system`.

**Antes de empezar:** necesitas Bash, una versión de `kubectl` con `kubectl create token` y un clúster de Kubernetes con RBAC. Tu contexto de administrador debe poder crear la cuenta, sus permisos y su token. Elige un namespace distinto de `kube-system`, que usaremos para comprobar el límite del acceso. Para probar logs y port-forward, elige un pod en ejecución con un puerto conocido. Usa la misma sesión de Bash en un directorio privado fuera de repositorios.

## Qué podrá hacer `guest`

| Tarea | Permisos del ejemplo |
|---|---|
| Consultar pods, Services, ConfigMaps, Deployments, StatefulSets, DaemonSets, ReplicaSets e Ingresses | `get`, `list` y `watch` en el namespace elegido |
| Leer logs y abrir un port-forward | Solo a pods en ese namespace |
| Leer Secrets, abrir una shell con `exec` o eliminar pods | Ninguno |
| Listar namespaces | Opcional; no hace falta para consultar pods en un namespace conocido |

Un port-forward permite interactuar con la aplicación que escucha en el puerto; no es acceso de solo lectura. Los logs y ConfigMaps también pueden contener información sensible. Si no los necesitas, quita esos recursos del `Role`.

## Crear la identidad

Asigna a `TARGET_NS` el namespace donde está la aplicación. `example-a` es un valor de ejemplo. Comprueba el contexto antes de crear nada.

```bash
export TARGET_NS=example-a
kubectl config current-context
kubectl get namespace "$TARGET_NS"
```

Si el namespace no existe y quieres uno vacío para la prueba de permisos, créalo con `kubectl create namespace "$TARGET_NS"`. Continúa solo en el clúster correcto. Crea una cuenta nueva; si `guest` ya existe en `default`, detente para no reutilizar una identidad con permisos previos.

```bash
kubectl create serviceaccount guest -n default
```

`default` es el namespace de la cuenta, no el destino de sus permisos. Kubernetes verá `system:serviceaccount:default:guest` en todas las solicitudes que usen el archivo. Para distinguir a personas en la auditoría, usa identidades individuales, por ejemplo mediante OIDC.

## Asignar permisos en los namespaces elegidos

El `Role` y su `RoleBinding` se crean **en el namespace de la aplicación**. El sujeto del binding apunta **a la cuenta en `default`**.

![El RoleBinding guest-reader de example-a vincula la cuenta default/guest con el Role guest-reader del mismo namespace.](rbac-scope.svg)

*Diagrama conceptual. El namespace del RoleBinding limita dónde se conceden los permisos; el namespace de la ServiceAccount identifica a quién se conceden.*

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

Continúa solo si se crearon los dos objetos sin errores. `pods/log` y `pods/portforward` son subrecursos: poder leer un pod no concede acceso a sus logs ni a sus puertos. [RBAC suma permisos](https://kubernetes.io/docs/reference/access-authn-authz/rbac/); otros bindings de la cuenta o de sus grupos pueden ampliar este acceso.

¿Necesitas acceso en otro namespace? En una segunda terminal, define `TARGET_NS` con el otro nombre y repite solo el bloque del `Role` y el `RoleBinding`. La misma cuenta y el mismo kubeconfig servirán para ambos; selecciona el destino con `-n`.

## Generar `guest.kubeconfig` con un token temporal

Guarda este bloque como `build-kubeconfig.sh`. De tu contexto actual toma solo la URL del servidor y su autoridad certificadora (CA); no copia las credenciales del administrador. El clúster debe tener una CA configurada y la URL debe ser accesible desde el equipo que usará el archivo.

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

El script crea el archivo con permisos restringidos y no sobrescribe un archivo normal existente. `--duration=1h` solicita una hora; el servidor decide la duración efectiva. Entrega el archivo por un canal privado: quien lo tenga podrá usar el token hasta que caduque. El namespace del contexto solo fija el destino por defecto; el límite lo impone RBAC.

## Comprobar el acceso con el archivo generado

La función `guest` usa el archivo nuevo sin cambiar tu contexto habitual. Cada comentario indica la respuesta esperada; `kubectl auth can-i` devuelve un código distinto de cero cuando responde `no`.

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

![Con el mismo kubeconfig, guest lista sample-pod en estado Running en example-a; al listar pods en kube-system recibe Forbidden.](guest-pods-rbac.png)

*Transcripción de la prueba en iximiuz Labs (K3s): la misma cuenta `guest` ve `sample-pod` en `example-a` y recibe `Forbidden` en `kube-system`.*

Para probar la tarea real, lista los pods y ajusta las tres variables: elige un pod en ejecución, el puerto de su aplicación y un puerto local libre. Con un pod de varios contenedores, añade `-c` y el nombre del contenedor al comando `logs`.

```bash
guest get pods -n "$TARGET_NS"
POD=sample-pod
POD_PORT=80
LOCAL_PORT=8080
guest logs -n "$TARGET_NS" "$POD" --tail=20
guest port-forward -n "$TARGET_NS" "pod/$POD" "$LOCAL_PORT:$POD_PORT"
```

Mientras el túnel esté abierto, conecta tu cliente a `localhost` en el puerto local elegido. Ciérralo con `Ctrl+C`. Si investigas por qué un Deployment vuelve al número anterior de réplicas, [Qué es GitOps: el caso de la réplica que vuelve]({{< relref "/posts/que-es-gitops" >}}) explica con qué comparar su estado.

## Opcional: permitir listar namespaces

Si además necesitas descubrir los nombres de los namespaces, crea estos objetos **como administrador**. Continúa solo si ambos son nuevos; comprueba el resultado con la identidad limitada:

```bash
kubectl create clusterrole guest-list-namespaces --verb=get,list --resource=namespaces &&
  kubectl create clusterrolebinding guest-list-namespaces \
    --clusterrole=guest-list-namespaces --serviceaccount=default:guest &&
  guest get namespaces
```

El permiso es de ámbito de clúster porque los objetos Namespace no pertenecen a ningún namespace. Permite leer sus metadatos, no los pods que contienen.

## Si el resultado no coincide

| Síntoma | Qué comprobar |
|---|---|
| `Unauthorized` al reutilizar el archivo | El token puede haber caducado. Desde el contexto autorizado, genera otro archivo en un directorio privado nuevo. |
| `Forbidden` al leer logs o abrir un túnel | Como administrador, revisa `kubectl get rolebinding guest-reader -n "$TARGET_NS" -o yaml`, el `Role` que referencia y el verbo del subrecurso. |
| `yes` donde esperabas `no` | Confirma que usaste `guest` y revisa los bindings de la cuenta y sus grupos. Un rol más limitado no revoca permisos existentes. |
| El túnel abre pero se rechaza la conexión | Comprueba que el pod está en ejecución y que la aplicación escucha en el puerto remoto elegido. |

Para retirar el permiso a los pods, elimina **como administrador** el binding en cada namespace donde lo creaste. Si habilitaste la consulta de namespaces, elimina también su `ClusterRoleBinding` con `kubectl delete clusterrolebinding guest-list-namespaces`. Con el token aún vigente, repite la consulta que antes devolvía `yes`:

```bash
kubectl delete rolebinding guest-reader -n "$TARGET_NS"
guest auth can-i list pods -n "$TARGET_NS"  # no
```
