---
status: accepted (provisional)
---

# Stay on Gentoo refpolicy

Flatcar ships Gentoo's refpolicy with a container module; most of the Kubernetes ecosystem is written against Fedora's `selinux-policy` plus `container-selinux`. We stay on refpolicy: Flatcar already packages and patches it, upstream Flatcar is unlikely to accept a policy swap, and Giant Swarm clusters already run containers confined under refpolicy's container types. This is only proven with an unlabelled host (everything `kernel_t`), so revisit at the container-runtime stage, once refpolicy's host domains (`init_t`, `container_engine_t`, kubelet) have to work together with its container module.

## Revisited at container-runtime stage

Still holds. Refpolicy already has what the runtimes need: its `docker` module (`sec-policy/selinux-docker`, which Flatcar did not ship) labels `/usr/bin/{containerd,containerd-shim-runc-v2,dockerd,docker-proxy}` `dockerd_exec_t`, so with that module the daemons and the shims run as `dockerd_t`, an engine domain from the container module. runc run by the shim stays in `dockerd_t`. Docker containers and CRI pods run as `container_t` with their own MCS pair, and `ctr run` (no label) runs as `spc_t`. No new domains were needed. The gaps, all patched in the Flatcar policy patch:

- Neither moby's containerd image store nor containerd's CRI mounts the container rootfs with a `context=` label, so its files keep the snapshot's `container_ro_file_t`, which refpolicy lets containers only read and only privileged containers execute. Added: `container_t` may enter `container_ro_file_t` and manage it.
- Engine name transitions cover the podman and docker graph driver directories, not containerd's `snapshots` and `sandboxes`; added.
- The `volumes` name transition contradicts the file contexts (`volumes` itself and docker's `metadata.db` became `container_file_t`); replaced by `_data`.
- `:z`/`:Z` on a directory in a home needs `dockerd_t` to search home directories and `relabelfrom` `user_home_t`; BuildKit's attempt to keep the client's `user_home_t` xattr is dontaudited.
- Smaller items: `/opt/containerd` (containerd's opt plugin, silently denied by refpolicy), `/proc/pressure` for dockerd, `~/.docker` created by the CLI as `unconfined_t`, `/var/lib/etcd` created by tmpfiles.

Container-side rules that existed only because the host ran everything as `kernel_t` and kept container storage `var_lib_t` are gone. Kubernetes (kubelet, CNI, the `kubernetes` refpolicy module) is the next test of this decision.
