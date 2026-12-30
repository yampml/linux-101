# seccomp cheatsheet for CKS

## Linux seccomp basics

seccomp (secure computing mode) is a Linux kernel feature that restricts which syscalls a process can make. A syscall is how a program asks the kernel to do something, such as open a file or create a socket.

| Mode     | `/proc/<pid>/status` | Behaviour                                                                |
| -------- | -------------------- | ------------------------------------------------------------------------ |
| Disabled | `Seccomp: 0`         | No filtering                                                             |
| Strict   | `Seccomp: 1`         | Only `read`, `write`, `_exit` and `sigreturn`; anything else is killed   |
| Filter   | `Seccomp: 2`         | A BPF program decides per syscall; containers use this mode              |

How filter mode works:

1. A process loads a BPF filter with `seccomp()` or `prctl()`. It needs `CAP_SYS_ADMIN` or the `no_new_privs` bit.
2. On each syscall, the filter reads the syscall number, CPU architecture and argument values.
3. It returns an action, such as allow, return an error or kill.

- Child processes inherit filters, and filters survive `execve`
- A loaded filter cannot be removed; you can only add stricter ones
- With several filters, the highest-precedence result wins: `KILL_PROCESS` > `KILL_THREAD` > `TRAP` > `ERRNO` > `USER_NOTIF` > `TRACE` > `LOG` > `ALLOW`
- Filters cannot follow pointers, so they cannot allow or block by file path
- In containers, the runtime turns the JSON profile into the BPF filter
- `allowPrivilegeEscalation: false` sets `no_new_privs`

### Where seccomp sits in the Linux security layers

seccomp is checked **at syscall entry**, before the kernel runs the syscall.

```text
 USERSPACE
 +---------------------------+        +------------------------------+
 | Application process       |        | Container runtime (runc)     |
 |   -> libc / lang runtime  |        | JSON profile -> BPF filter   |
 +-------------+-------------+        +--------------+---------------+
               |                                     |
               | syscall                             | installs filter before
               |                                     | the app starts
 ==============|=====================================|=================
 KERNEL SPACE  v                                     |
 ###########################################         |
 #  SECCOMP  <-- you are here              #<- - - - +
 #  Is this syscall allowed?               #--- no ---> errno / kill / trap
 ####################+######################
                     | yes (allow / log)
                     v
      +-----------------------------+
      | Syscall handler             |
      +--------------+--------------+
                     v
      +-----------------------------+
      | DAC + capabilities          |--- no ---> EACCES / EPERM
      | Does this user have rights? |
      +--------------+--------------+
                     v
      +-----------------------------+
      | LSM: AppArmor / SELinux     |--- no ---> EACCES / EPERM
      | Does policy allow this?     |
      +--------------+--------------+
                     v
      +-----------------------------+
      | Files, sockets, processes,  |
      | devices                     |
      +-----------------------------+
```

| Layer             | Question it answers                | Kubernetes setting                  |
| ----------------- | ---------------------------------- | ----------------------------------- |
| **seccomp**       | Which syscalls can be made?        | `seccompProfile`                    |
| Capabilities      | Which root powers are held?        | `capabilities.drop` / `add`         |
| DAC (permissions) | Can this user or group access it?  | `runAsUser`, `runAsGroup`, `fsGroup` |
| AppArmor, SELinux | Does policy allow this object?     | `appArmorProfile`, `seLinuxOptions` |

Namespaces (what a process can see) and cgroups (how much it can use) isolate containers alongside these checks. The diagram is simplified: capability checks happen at several points inside the kernel.

### Check a host

Check a Linux host:

```bash
grep CONFIG_SECCOMP /boot/config-$(uname -r)    # expect =y
cat /proc/sys/kernel/seccomp/actions_avail      # actions the kernel supports
grep Seccomp /proc/self/status                  # mode of the current process
```

## Must-know facts

In the Pod spec you set `securityContext.seccompProfile`.

| Type             | Meaning                                              | Extra field        |
| ---------------- | ---------------------------------------------------- | ------------------ |
| `RuntimeDefault` | The container runtime's default profile              | none               |
| `Localhost`      | A JSON profile on the node                           | `localhostProfile` |
| `Unconfined`     | No filtering; the default unless `seccompDefault` is on | none            |

- Profile root on the node: `/var/lib/kubelet/seccomp/`
- `localhostProfile` is **relative** to that root: `profiles/audit.json`
- A container-level setting overrides the pod-level one
- `privileged: true` containers always run `Unconfined`
- A missing Localhost profile gives `CreateContainerError`
- An `OCI` type also exists behind the `SecurityProfileOCI` feature gate

## Apply a profile in a Pod spec

Set it on the pod to cover every container, or on one container to override.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secure-pod
spec:
  securityContext:            # pod level
    seccompProfile:
      type: RuntimeDefault
  containers:
  - name: app
    image: nginx
    securityContext:          # container level wins
      seccompProfile:
        type: Localhost
        localhostProfile: profiles/audit.json
      allowPrivilegeEscalation: false
```

In a Deployment, DaemonSet or StatefulSet, the pod-level block goes under `spec.template.spec`.

```bash
alias k=kubectl
export do="--dry-run=client -o yaml"

k explain pod.spec.securityContext.seccompProfile
k run secure-pod --image=nginx $do > pod.yaml
k replace --force -f pod.yaml                   # recreate a running pod
```

## Profile JSON and actions

A profile is a `defaultAction` plus optional exceptions listed under `syscalls`.

Allow-list (deny everything else). This is a shape to edit, **not a working profile**: a real container needs many more syscalls.

```json
{
  "defaultAction": "SCMP_ACT_ERRNO",
  "architectures": ["SCMP_ARCH_X86_64", "SCMP_ARCH_X86", "SCMP_ARCH_X32"],
  "syscalls": [
    {
      "names": ["read", "write", "exit", "exit_group", "futex"],
      "action": "SCMP_ACT_ALLOW"
    }
  ]
}
```

Deny-list (block a few syscalls, allow the rest):

```json
{
  "defaultAction": "SCMP_ACT_ALLOW",
  "syscalls": [
    {
      "names": ["mkdir", "mkdirat", "chmod", "fchmod", "fchmodat"],
      "action": "SCMP_ACT_ERRNO"
    }
  ]
}
```

| Action                                    | Effect                      |
| ----------------------------------------- | --------------------------- |
| `SCMP_ACT_ALLOW`                          | Allow the syscall           |
| `SCMP_ACT_ERRNO`                          | Fail it with an error code  |
| `SCMP_ACT_LOG`                            | Allow it and log it         |
| `SCMP_ACT_KILL_PROCESS`                   | Kill the process            |
| `SCMP_ACT_KILL` / `SCMP_ACT_KILL_THREAD`  | Kill only the thread        |
| `SCMP_ACT_TRAP`                           | Send `SIGSYS`               |
| `SCMP_ACT_TRACE`                          | Notify a tracing process    |
| `SCMP_ACT_NOTIFY`                         | Notify a user-space handler |

Two one-line profiles to memorise:

```json
{ "defaultAction": "SCMP_ACT_LOG" }
```

audits everything.

```json
{ "defaultAction": "SCMP_ACT_ERRNO" }
```

blocks everything, so the pod goes into `CrashLoopBackOff`.

## Node setup and kubelet default

Copy the profile to the node that runs the pod, or to every node that could.

```bash
k get pod <pod> -o wide                 # which node?
ssh <node>
sudo mkdir -p /var/lib/kubelet/seccomp/profiles
sudo cp audit.json /var/lib/kubelet/seccomp/profiles/
```

To make `RuntimeDefault` the default for all workloads on a node, edit `/var/lib/kubelet/config.yaml`:

```yaml
seccompDefault: true
```

```bash
sudo systemctl restart kubelet
systemctl status kubelet
k get nodes
```

The command-line equivalent is the kubelet flag `--seccomp-default`. It applies only to the nodes where you set it.

## Exam workflow and troubleshooting

1. Read which pod, node and profile file the task names.
2. Put the file under `/var/lib/kubelet/seccomp/` on that node.
3. Add `seccompProfile` to the manifest and recreate the pod.
4. Verify with the commands below.

```bash
k get pod <pod>
k describe pod <pod>                    # events show a bad path
k get pod <pod> -o jsonpath='{.spec.securityContext.seccompProfile}'

# on the node
sudo crictl ps --name <container>
sudo crictl inspect <container-id> | jq .info.runtimeSpec.linux.seccomp
sudo crictl inspect <container-id> | jq .info.pid
grep Seccomp /proc/<pid>/status         # 0 off, 1 strict, 2 filter
```

Find which syscalls a workload uses with a `SCMP_ACT_LOG` profile:

```bash
sudo grep syscall= /var/log/syslog      # or: sudo journalctl -k | grep syscall=
ausyscall <number>                      # number to name, if auditd tools exist
grep -w <number> /usr/include/x86_64-linux-gnu/asm/unistd_64.h
strace -c -f <command>                  # syscall summary for a command
```

| Symptom                                   | Likely cause                                                           |
| ----------------------------------------- | ---------------------------------------------------------------------- |
| `CreateContainerError`                    | Wrong path, or the file is not on that node                            |
| `CrashLoopBackOff`                        | Profile blocks a syscall the app needs                                 |
| `Operation not permitted` in app logs     | A syscall returned an error under the profile, or another control denied it |
| Profile seems ignored                     | Container is privileged, or a container-level setting overrides the pod |

## Gotchas and practice tasks

> [!WARNING]
> Write `profiles/x.json`, not `/var/lib/kubelet/seccomp/profiles/x.json`.

- `localhostProfile` goes only with `type: Localhost`.
- Use the `securityContext` field, not the old seccomp annotations.
- Pod Security `baseline` forbids `Unconfined`. `restricted` requires `RuntimeDefault` or `Localhost` to be set.
- Docker equivalent: `docker run --security-opt seccomp=profile.json nginx`.
- AppArmor controls what a program may access; seccomp controls which syscalls it may make.

Practice until each takes a few minutes:

- [ ] Run an nginx pod with `RuntimeDefault`
- [ ] Apply an audit profile and name three syscalls from the log
- [ ] Block `mkdir` and confirm it fails inside the container
- [ ] Break the profile path, read the error, fix it
- [ ] Enable `seccompDefault` on a worker and verify a new pod

---

The CKS exam is based on Kubernetes v1.37 as of 30 December 2026. seccomp sits in System Hardening (10%) ([Linux Foundation](https://training.linuxfoundation.org/certification/certified-Kubernetes-security-specialist/)).

Sources: [seccomp tutorial](https://kubernetes.io/docs/tutorials/security/seccomp) · [Seccomp and Kubernetes](https://www.kubernetes.io/docs/reference/node/seccomp/) · [seccomp(2)](https://www.man7.org/linux/man-pages/man2/seccomp.2.html)