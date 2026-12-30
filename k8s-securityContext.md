# Kubernetes `securityContext` Cheatsheet

- [1. Linux](#1-linux)
- [2. Kubernetes](#2-kubernetes)
- [3. CKS exam](#3-cks-exam)

---

## 1. Linux

A container is a process on the node's kernel. `securityContext` sets that process's identity and restrictions.

```text
 +--------------------------------------------------------------+
 |                        USER SPACE                            |
 |                                                              |
 |   container process                                          |
 |   UID / GID / groups   <- runAsUser, runAsGroup, fsGroup     |
 |   no_new_privs         <- allowPrivilegeEscalation: false    |
 +-------------------------------|------------------------------+
                                 | syscall, e.g. openat()
 +-------------------------------v------------------------------+
 |                          KERNEL                              |
 |                                                              |
 |   [1] seccomp            is this syscall allowed?            |
 |            |             <- seccompProfile                   |
 |            v                                                 |
 |   [2] permissions +      do UID/GID or a capability          |
 |       capabilities       permit this?  <- capabilities       |
 |            |                                                 |
 |            v                                                 |
 |   [3] LSM                does the security policy allow it?  |
 |       AppArmor/SELinux   <- appArmorProfile, seLinuxOptions  |
 |            |                                                 |
 |            v                                                 |
 |        resource (file, socket, device, ...)                  |
 +--------------------------------------------------------------+
```

This is simplified: the exact checks depend on the syscall.

### Key ideas

| Concept | Meaning |
|---|---|
| UID / GID | Numbers. The kernel does not need them to exist in `/etc/passwd` |
| Capabilities | Root's power split into pieces (`CAP_NET_ADMIN`, `CAP_SYS_ADMIN`, ...) |
| `no_new_privs` | `execve` cannot grant more privileges (setuid bits are ignored) |
| seccomp | Filters syscalls |
| AppArmor / SELinux | Mandatory access control, applies to root too |

### Try it on a Linux host

```bash
# Identity, capabilities, no_new_privs and seccomp mode of the current process
grep -E 'Uid|Gid|Groups|Cap|NoNewPrivs|Seccomp' /proc/self/status

# Decode a capability mask
capsh --decode=00000000a80425fb

# Run as a UID that has no /etc/passwd entry
sudo setpriv --reuid=12345 --regid=12345 --clear-groups id

# Root without CAP_CHOWN: the chown fails
sudo capsh --drop=cap_chown -- -c 'f=$(mktemp); chown 1000 "$f"'
```

---

## 2. Kubernetes

### Levels

- `spec.securityContext`: applies to all containers.
- `spec.containers[].securityContext` (also `initContainers`): applies to one container and **overrides** the Pod value.

### Fields

| Field | Pod | Container | Purpose |
|---|:---:|:---:|---|
| `runAsUser` | ✅ | ✅ | Process UID |
| `runAsGroup` | ✅ | ✅ | Primary GID |
| `runAsNonRoot` | ✅ | ✅ | Refuse to start as UID 0 |
| `supplementalGroups` | ✅ | ❌ | Extra GIDs |
| `fsGroup` | ✅ | ❌ | Group ownership of supported volumes |
| `fsGroupChangePolicy` | ✅ | ❌ | `Always` (default) or `OnRootMismatch` |
| `sysctls` | ✅ | ❌ | Namespaced kernel parameters |
| `seccompProfile` | ✅ | ✅ | Syscall filter |
| `appArmorProfile` | ✅ | ✅ | AppArmor profile (stable since v1.31) |
| `seLinuxOptions` | ✅ | ✅ | SELinux label |
| `capabilities` | ❌ | ✅ | `add` / `drop`, written without `CAP_` |
| `privileged` | ❌ | ✅ | Removes most isolation |
| `allowPrivilegeEscalation` | ❌ | ✅ | `false` sets `no_new_privs` |
| `readOnlyRootFilesystem` | ❌ | ✅ | Read-only root filesystem |
| `procMount` | ❌ | ✅ | Masking of `/proc` |

`allowPrivilegeEscalation` is always true if the container is privileged or has `CAP_SYS_ADMIN`.

`hostUsers`, `hostNetwork`, `hostPID` and `hostIPC` are fields of `spec`, **not** of `securityContext`.

### Hardened Pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: hardened
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    runAsGroup: 3000
    fsGroup: 2000
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: app
      image: busybox
      command: ["sleep", "3600"]
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop: ["ALL"]
      volumeMounts:
        - name: tmp
          mountPath: /tmp
  volumes:
    - name: tmp
      emptyDir: {}
```

### Profiles

```yaml
securityContext:
  seccompProfile:
    type: Localhost            # RuntimeDefault | Localhost | Unconfined
    localhostProfile: profiles/audit.json   # relative to /var/lib/kubelet/seccomp/
  appArmorProfile:
    type: Localhost            # RuntimeDefault | Localhost | Unconfined
    localhostProfile: k8s-deny-write        # profile name, already loaded on the node
```

### Capabilities

```yaml
securityContext:
  capabilities:
    drop: ["ALL"]
    add: ["NET_BIND_SERVICE"]
```

---

## 3. CKS exam

### Pod Security Standards: what `restricted` requires

| Setting | Required value |
|---|---|
| `runAsNonRoot` | `true` |
| `runAsUser` | not `0` |
| `allowPrivilegeEscalation` | `false` |
| `capabilities.drop` | includes `ALL` |
| `capabilities.add` | only `NET_BIND_SERVICE` |
| `seccompProfile.type` | `RuntimeDefault` or `Localhost` |

`restricted` also includes the `baseline` rules (no privileged containers, no host namespaces, ...) and limits volume types. It does **not** require `readOnlyRootFilesystem`.

```bash
# See which existing Pods would violate the level, without changing anything
kubectl label --dry-run=server --overwrite ns <ns> \
  pod-security.kubernetes.io/enforce=restricted

# Enforce it
kubectl label --overwrite ns <ns> \
  pod-security.kubernetes.io/enforce=restricted
```

### Fast commands

```bash
kubectl explain pod.spec.securityContext
kubectl explain pod.spec.containers.securityContext

# Most securityContext fields cannot be edited on a running Pod
kubectl get pod <pod> -o yaml > pod.yaml
# edit pod.yaml, then:
kubectl replace --force -f pod.yaml

# For a Deployment, edit the Pod template
kubectl edit deploy <name>
```

### Verify

```bash
kubectl exec <pod> -- id
kubectl exec <pod> -- grep -E 'Cap|NoNewPrivs|Seccomp' /proc/1/status   # Seccomp: 2 = filtered
kubectl exec <pod> -- cat /proc/1/attr/current                          # AppArmor / SELinux label
kubectl exec <pod> -- touch /test                                       # should fail if rootfs is read-only
```

### Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `CreateContainerConfigError`: image will run as root | `runAsNonRoot: true`, image user is root | Set a non-zero `runAsUser` |
| `CreateContainerConfigError`: non-numeric user | Image uses a user name | Set a numeric `runAsUser` |
| `Read-only file system` | `readOnlyRootFilesystem: true` | Mount an `emptyDir` on the writable path |
| `Operation not permitted` | Dropped capability or seccomp | Add only the capability needed, or adjust the profile |
| `Permission denied` | UID/GID or LSM policy | Check ownership, `fsGroup`, AppArmor/SELinux logs |
| Container fails to start with `Localhost` profile | Profile missing on that node | Install or load it on the node; check `kubectl describe pod` |

### Exam traps

- Container settings override Pod settings. Check **every** container and init container.
- `capabilities`, `privileged`, `allowPrivilegeEscalation` and `readOnlyRootFilesystem` go at container level only.
- Write `NET_ADMIN`, not `CAP_NET_ADMIN`.
- `localhostProfile` is a **file path** for seccomp but a **profile name** for AppArmor.
- A `Localhost` profile must exist on the node where the Pod runs.
- After changing a Pod, confirm it is `Running`.