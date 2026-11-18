---
status: accepted (provisional)
---

# Writable SELinux module store next to the vendor store in /usr

Flatcar builds its policy module store at image build time into `/usr/lib/selinux/policy/<type>` and used to point `/var/lib/selinux` at it with a tmpfiles symlink. That store is read-only, so `semodule -i` on a node could not work, and the symlink was never even created (`systemd_tmpfiles_t` may not create a `semanage_store_t` symlink). Admins need local modules (site rules, third-party software), and those must survive reboots and updates without stopping vendor policy updates from taking effect.

Decision:

- Vendor modules go into the store at priority 100: `build_selinux_policy` (build_image_util.sh) installs them with `-X 100`, and a `semodule` wrapper for the `sec-policy` category in `profile.bashrc` does the same for the SDK board root (`selinux-policy-2.eclass` calls plain `semodule`). `semodule -i` on a node uses 400, so a local module overrides a vendor module of the same name, and `semodule -r` of a local module leaves the vendor one in place.
- `/var/lib/selinux` is a real, writable store. `flatcar-selinux-store.service` (sysinit, before most services) creates it as a copy of the vendor store on first boot and records the vendor `policy.kern` checksum in `flatcar-vendor-policy.sha256`. Policy builds go to `/etc/selinux/<type>`, i.e. the `/etc` overlay's upper layer, where they shadow the vendor policy shipped in `/usr/share/flatcar/etc`.
- After a `/usr` update the checksum differs. The initrd (bootengine, `initrd-setup-root`) then removes `/etc/selinux/<type>` from the upper layer before the `/etc` overlay is mounted, so PID 1 loads the new vendor policy, never a stale local build that may lack types used in the new `/usr`. The service then swaps the vendor modules (priority 100) in the store for the new ones and, if the node has local changes (modules at other priorities, disabled modules, non-empty `*.local` files), runs `semodule -B`, which rebuilds and loads the policy with them. Without local changes it just recopies the vendor store.

Consequence: after an update, local modules are missing from the moment the policy loads until the service has run (early in sysinit). Units ordered before it run under the vendor policy only. Accepted, because the alternative failure mode (stale policy, unknown types in `/usr`) breaks enforcing boots.

Alternatives considered:

- Store in `/etc/selinux` (Fedora CoreOS / ostree): the store lives in `/etc` and is 3-way merged on update. Flatcar has no 3-way merge; an `/etc` copy of the vendor store would shadow every later vendor update, which is the known FCOS problem of base policy updates not applying once the store was touched.
- Rebuild the policy in the initrd: correct from the first instruction, but needs libsemanage, secilc and the store in the initrd and adds seconds to every updated boot. Revisit if the window without local modules turns out to matter.
- Keep the store read-only and let admins ship modules as CIL in a sysext/confext that is compiled at build time: no runtime `semodule`, and every site rule needs a custom image. Rejected for the general case; still possible on top.
- Vendor modules at 400 (as before): local modules with the same name replace vendor ones silently and `semodule -r` removes vendor modules.
