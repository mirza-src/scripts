---
status: accepted (provisional)
---

# Stay on Gentoo refpolicy

Flatcar ships Gentoo's refpolicy with a container module; most of the Kubernetes ecosystem is written against Fedora's `selinux-policy` plus `container-selinux`. We stay on refpolicy: Flatcar already packages and patches it, upstream Flatcar is unlikely to accept a policy swap, and Giant Swarm clusters already run containers confined under refpolicy's container types. This is only proven with an unlabelled host (everything `kernel_t`), so revisit at the container-runtime stage, once refpolicy's host domains (`init_t`, `container_engine_t`, kubelet) have to work together with its container module.
