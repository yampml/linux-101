# AppArmor cheatsheet for CKS

- [1. AppArmor in Linux](#1-apparmor-in-linux)
- [2. AppArmor in Kubernetes](#2-apparmor-in-kubernetes)
- [3. AppArmor for the CKS exam](#3-apparmor-for-the-cks-exam)

## 1. AppArmor in Linux

AppArmor is a Linux Security Module (LSM) that limits what a program may touch: files, capabilities and network. It is mandatory access control (MAC) based on **file paths**, added on top of normal Unix permissions.

```text
 USERSPACE
 +---------------------------+        +------------------------------+
 | Application process       |        | apparmor_parser + runc       |
 |   -> libc / lang runtime  |        | text profile -> kernel policy|
 +-------------+-------------+        +--------------+---------------+
               |                                     |
               | syscall                             | profile is loaded on the node,
               |                                     | runc assigns it by NAME before
               |                                     | the app starts
 ==============|=====================================|==========================
 KERNEL SPACE  v                                     + - - - - - - - - - - - - -+
      +-----------------------------+                                           :
      | SECCOMP                     |--- no ---> errno / kill / trap            :
      | Is this syscall allowed?    |                                           :
      +--------------+--------------+                                           :
                     | yes                                                      :
                     v                                                          :
  +--- SYSCALL HANDLER, e.g. open() ------------------------------------+       :
  |  +-----------------------------+                                    |       :
  |  | Resolve the path            |                                    |       :
  |  +--------------+--------------+                                    |       :
  |                 v                                                   |       :
  |  +-----------------------------+                                    |       :
  |  | DAC + capabilities          |--- no ---> EACCES / EPERM          |       :
  |  +--------------+--------------+                                    |       :
  |                 v                                                   |       :
  | ###########################################                         |       :
  | #  LSM: APPARMOR  <-- you are here       #< - - - - - - - - - - - - - - - - +
  | #  Does the profile allow this?          #--- no ---> EACCES + log  |
  | ####################+######################                         |
  |                     | yes                                           |
  |                     v                                               |
  |  +-----------------------------+                                    |
  |  | Open the file               |                                    |
  |  +--------------+--------------+                                    |
  +---------------------------------------------------------------------+
                     v
      +-----------------------------+
      | Files, sockets, processes,  |
      | devices                     |
      +-----------------------------+
```

### Modes

| Mode | What happens | Set with |
| --- | --- | --- |
| enforce | Violations are blocked and logged | `aa-enforce` |
| complain | Violations are logged but allowed. Explicit `deny` rules are **still blocked** | `aa-complain` |
| unconfined | No profile applies | `aa-disable` or `apparmor_parser -R` |

### Commands

| Task | Command |
| --- | --- |
| Is AppArmor enabled? | `cat /sys/module/apparmor/parameters/enabled` → `Y` |
| List profiles and modes | `sudo aa-status` |
| List loaded profile names | `sudo cat /sys/kernel/security/apparmor/profiles` |
| Load a new profile | `sudo apparmor_parser -q /etc/apparmor.d/<file>` |
| Reload after editing | `sudo apparmor_parser -r /etc/apparmor.d/<file>` |
| Unload | `sudo apparmor_parser -R /etc/apparmor.d/<file>` |
| Run a command under a profile | `sudo aa-exec -p <profile-name> -- <cmd>` |
| Find denials | `sudo dmesg \| grep -i apparmor` or `sudo journalctl -k \| grep DENIED` |
| Build a profile from behaviour | `aa-genprof <binary>`, then `aa-logprof` |

The `aa-*` helpers (except `aa-status` and `aa-exec`) usually come from the `apparmor-utils` package.

### Profile anatomy

```text
#include <tunables/global>

profile k8s-deny-write flags=(attach_disconnected) {   # NAME is what you reference
  #include <abstractions/base>

  file,            # allow all file access ...
  deny /** w,      # ... except writes (deny beats allow)
}
```

| Rule | Meaning |
| --- | --- |
| `/etc/nginx/** r,` | Read everything under the directory, recursively |
| `/var/log/nginx/*.log w,` | Write `.log` files in that directory only |
| `deny /etc/shadow rw,` | Block read and write |
| `deny /{usr/,}bin/{bash,dash} x,` | Block running these shells |
| `capability net_bind_service,` | Allow this capability (no `CAP_` prefix) |
| `deny capability sys_admin,` | Block this capability |
| `network inet tcp,` | Allow IPv4 TCP |
| `deny network raw,` | Block raw sockets |
| `audit deny /etc/** w,` | Block **and log** (plain `deny` is silent) |

- Permissions: `r` read, `w` write, `a` append, `m` memory-map as executable, `k` lock, `l` link, `x` execute.
- Execute modes in allow rules: `ix` keep this profile, `px` switch to the target’s profile, `ux` run unconfined.
- `*` stays inside one directory level. `**` crosses levels.
- Every rule ends with a **comma**.
- Anything a profile does not allow is denied. That is why a “deny writes” profile still needs `file,`.

### AppArmor vs seccomp

|  | AppArmor | seccomp |
| --- | --- | --- |
| Controls | Resources: paths, capabilities, network | Which syscalls can be made |
| Format | Text profile in `/etc/apparmor.d/` | JSON profile |
| Loaded into kernel by you? | Yes, `apparmor_parser` | No, the runtime reads the file |
| Kubernetes `localhostProfile` | Profile **name** | **File path** under `/var/lib/kubelet/seccomp/` |

## 2. AppArmor in Kubernetes

> [!IMPORTANT]
> The profile must already be loaded on the **node** that runs the pod. The pod spec only refers to it by name.

The `appArmorProfile` field has been stable since v1.31.

```text
  YOU (on every node that may run the pod)
  /etc/apparmor.d/<file> --apparmor_parser--> node kernel: profile "k8s-deny-write"
                                                               ^
  Pod YAML: appArmorProfile                                    |
     type: Localhost                                           |
     localhostProfile: k8s-deny-write                          |
          |                                                    |
          v                                                    |
     API server --> scheduler --> kubelet --> container runtime
                    (does NOT know          (containerd / CRI-O starts the process
                     which node has          confined by that profile)
                     the profile)
```

### Profile types

| `type` | Meaning | `localhostProfile` |
| --- | --- | --- |
| `RuntimeDefault` | The container runtime’s default profile | Must not be set |
| `Localhost` | A profile you loaded on the node | Required: profile **name**, not file name or path |
| `Unconfined` | No AppArmor | Must not be set |

### Pod level and container level

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web
spec:
  securityContext:                 # pod level: default for all containers
    appArmorProfile:
      type: RuntimeDefault
  containers:
  - name: app
    image: busybox:1.28
    command: ["sh", "-c", "sleep 1h"]
    securityContext:               # container level: wins over pod level
      appArmorProfile:
        type: Localhost
        localhostProfile: k8s-deny-write
  - name: sidecar                  # inherits RuntimeDefault
    image: busybox:1.28
    command: ["sh", "-c", "sleep 1h"]
```

The pod-level profile also covers init, sidecar and ephemeral containers.

### Verify

```bash
kubectl exec web -c app -- cat /proc/1/attr/current
# k8s-deny-write (enforce)

kubectl exec web -c app -- touch /tmp/test
# touch: /tmp/test: Permission denied
```

### When the profile is missing

The pod is created but never starts. `kubectl describe pod` shows an event like this (wording depends on the runtime):

```text
Error: failed to get container spec opts: failed to generate apparmor spec opts:
apparmor profile not found k8s-deny-write
```

### Things to know

- **Old annotation** (before v1.30, deprecated): `container.apparmor.security.beta.kubernetes.io/<container>: localhost/<profile>`. Recognise it, but write the field.
- **Distribution:** Kubernetes does not load profiles for you. Load them on every node, or label the nodes that have them and use `nodeSelector`. The Security Profiles Operator can automate loading.
- **Privileged containers** are not confined by AppArmor, so do not combine `privileged: true` with a profile.
- **Pod Security Standards:** `baseline` and `restricted` reject `Unconfined`. `RuntimeDefault`, `Localhost` and unset are allowed.

## 3. AppArmor for the CKS exam

The usual job is: load a given profile on the right node, attach it to a pod, and prove it works. It falls under [System Hardening (10%)](https://training.linuxfoundation.org/certification/certified-Kubernetes-security-specialist/); that page listed the exam on Kubernetes v1.35.

> [!WARNING]
> **Docs in the exam:** search `apparmor` on kubernetes.io/docs. The AppArmor wiki is not on the [allowed resources list](https://docs.linuxfoundation.org/tc-docs/certification/certification-resources-allowed), so learn the profile syntax. Check any links in the task’s Quick Reference box too.

### The 5-step routine

Example task: *apply the profile in `/etc/apparmor.d/deny-write` on `node01` to container `app` of pod `web`.*

```bash
# 1. Go to the node
ssh node01

# 2. Find the profile NAME (it can differ from the file name)
grep '^profile' /etc/apparmor.d/deny-write
# profile k8s-deny-write flags=(attach_disconnected) {

# 3. Load it (-r also works if it is already loaded) and confirm
sudo apparmor_parser -r /etc/apparmor.d/deny-write
sudo aa-status | grep k8s-deny-write
exit

# 4. Edit the pod and recreate it
kubectl get pod web -o yaml > web.yaml
vim web.yaml      # add the block below; set nodeName: node01 if not already there
kubectl replace --force -f web.yaml

# 5. Verify
kubectl get pod web -o wide
kubectl exec web -c app -- cat /proc/1/attr/current
```

```yaml
    securityContext:
      appArmorProfile:
        type: Localhost
        localhostProfile: k8s-deny-write
```

For a Deployment, edit the pod template (`kubectl edit deploy <name>`) and check the rollout.

### Traps

| Symptom or mistake | Fix |
| --- | --- |
| Used the file name in `localhostProfile` | Use the name after `profile` inside the file |
| Loaded on the control plane, pod runs on a worker | Load it on the pod’s node, or pin the pod there |
| `apparmor profile not found` event | Check `aa-status` on that node and the spelling |
| Edit to a running pod is rejected | `kubectl replace --force -f` |
| `localhostProfile` with `RuntimeDefault` | Remove it; only `Localhost` takes a name |
| Block placed on the pod when the task names one container | Put it under that container’s `securityContext` |
| Container crashes after confinement | Read `dmesg` on the node for `DENIED` |
| Profile still in complain mode | `sudo aa-enforce /etc/apparmor.d/<file>` |

### Practice drills

- [ ] Load `k8s-deny-write` and run a busybox pod under it. `touch /tmp/x` must fail.
- [ ] Switch it to complain mode and recreate the pod. Explain why `touch` still fails.
- [ ] Replace `deny /** w,` with `deny /tmp/** w,`. Test `/tmp` and `/var/tmp`.
- [ ] Reference a profile that does not exist and read the event.
- [ ] Set two containers in one pod to different profiles and verify both.
- [ ] Do the whole 5-step routine in under 5 minutes without notes.

## Sources

- [Kubernetes tutorial: Restrict a container’s access to resources with AppArmor](https://kubernetes.io/docs/tutorials/security/apparmor/)
- [apparmor.d profile syntax (Ubuntu manpage)](https://manpages.ubuntu.com/manpages/noble/man5/apparmor.d.5.html)
- [apparmor modes (Ubuntu manpage)](https://manpages.ubuntu.com/manpages/tenacious/man7/apparmor.7.html)
- [Ubuntu Server: AppArmor](https://ubuntu.com/server/docs/how-to/security/apparmor/)