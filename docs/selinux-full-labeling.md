# Flatcar with a fully SELinux-labeled filesystem

Working notes: how a Flatcar image gets built, where SELinux fits in today,
what has to change to label the whole filesystem, and the plan for stage 1
(image boots with everything labeled).

Audience: comfortable with Linux, new to Gentoo and Flatcar.

Statements marked **(verify)** are inferred from reading the code, not yet
confirmed on a running system.

## 1. Vocabulary in five minutes

| Term | Meaning |
|------|---------|
| Portage / `emerge` | Gentoo's package manager. Builds from source. |
| ebuild | A package recipe (bash). `foo-1.2.ebuild` builds version 1.2 of `foo`. |
| USE flag | Compile-time feature switch per package (`selinux`, `pam`, ...). |
| profile | A stack of directories with defaults: USE flags, masks, package sets. Flatcar's live in `coreos-overlay/profiles/coreos/`. |
| overlay / repo | A tree of ebuilds. Flatcar uses two: `gentoo` (git submodule, fork of upstream Gentoo) and `coreos-overlay` (Flatcar's own packages and overrides). |
| binpkg | Prebuilt package tarball. `emerge` output can be cached and reinstalled without compiling. |
| SDK container | Docker image with the Gentoo toolchain. All builds run inside it (`./run_sdk_container`). |
| board | Build target: `amd64-usr` or `arm64-usr`. Its sysroot lives in `/build/<board>` inside the SDK. |
| sysext / confext | systemd extension images overlaid on `/usr` (sysext) or `/etc` (confext) at boot. Flatcar ships containerd and docker as sysexts. |
| refpolicy | The SELinux reference policy. Gentoo packages it as `sec-policy/selinux-*`. |

## 2. How a Flatcar image is built

Everything is in this repo (`flatcar/scripts`). Paths below are relative to it.

```
host                           SDK container
----                           -------------
./run_sdk_container  ───────►  ./build_packages   emerge every package into /build/amd64-usr,
                                                  producing binpkgs
                               ./build_image      assemble the disk image from those binpkgs
                               ./image_to_vm.sh   convert to a vendor format (qemu, aws, ...)
```

### 2.1 Package sources

- `sdk_container/src/third_party/gentoo/` - upstream Gentoo ebuilds (submodule; run
  `./init-submodule.sh` first, it is not checked out by default).
- `sdk_container/src/third_party/coreos-overlay/` - Flatcar's part:
  - `coreos-base/coreos/coreos-0.0.1.ebuild` - meta package. Its dependency
    list *is* the content of the OS image.
  - `profiles/coreos/base/` - `package.use` (USE flags), `package.mask`
    (blocked versions), `package.provided` (pretend-installed), `make.defaults`.
  - `coreos/user-patches/<category>/<pkg>/*.patch` - patches applied on top of
    unmodified Gentoo ebuilds.
  - `coreos/config/env/<category>/<pkg>` - bash hooks run during that package's
    build (`cros_post_src_install_*` etc). Flatcar uses these to move files
    from `/etc` and `/var` into `/usr`.
  - `sys-kernel/coreos-modules/files/*config*` - kernel config.
  - `sys-kernel/bootengine` - the initrd (dracut modules), source in
    `github.com/flatcar/bootengine`.

### 2.2 `build_packages`

Runs `emerge` for `coreos-base/coreos` and friends against the board sysroot.
For unmodified packages it downloads binpkgs from Flatcar's binhost instead of
compiling. Measured on a nightly: 70 minutes on 24 cores, because many packages
still compiled from source. `./run_sdk_container` needs `-U`, otherwise it
rewrites `version.txt`.
Changing a patch or hook means bumping/rebuilding that one package:
`emerge-amd64-usr <category>/<pkg>`.

### 2.3 `build_image`

Driver: `build_image` → `create_prod_image` in
`build_library/prod_image_util.sh` → `start_image` / `finish_image` in
`build_library/build_image_util.sh`.

1. **Partition and format** - `build_library/disk_util` creates the disk image
   from `build_library/disk_layout.json` and loop-mounts the partitions under
   `__build__/images/.../prod-image-rootfs`:

   | # | Label | FS | Mount | Notes |
   |---|-------|----|-------|-------|
   | 1 | EFI-SYSTEM | vfat | `/boot` | kernel, grub. No xattrs. |
   | 3 | USR-A | btrfs (zstd), dm-verity | `/usr` | read-only OS. |
   | 4 | USR-B | - | | second slot for A/B updates |
   | 6 | OEM | btrfs | `/oem` | cloud-specific bits |
   | 9 | ROOT | ext4 | `/` | state; grows on first boot |

2. **Install** - `emerge --root=<rootfs>` installs the binpkgs. Files land
   mostly in `/usr`; some in `/etc` and `/var`.
3. **Base sysexts** - `build_library/sysext_prod_builder` builds containerd and
   docker sysexts (`build_sysext`, EROFS via `systemd-repart`) and drops them in
   `/usr/share/flatcar/sysext/`.
4. **`finish_image`** - the Flatcar-specific part, in this order:
   1. kernel to `/boot`, `systemd-sysusers`, generate tmpfiles rules for `/var`
   2. `semodule` compiles the SELinux policy modules into
      `/etc/selinux/mcs/` (line ~639)
   3. `systemd-tmpfiles --create` populates `/etc`
   4. `setfiles` labels **`/etc` only** (line ~681)
   5. `/etc` is copied to `/usr/share/flatcar/etc` and packed into a confext
      image `/usr/lib/confexts/00-flatcar-default.raw`
   6. **everything on the root partition except mount points is deleted**
      (line ~735). The shipped ROOT partition is empty.
   7. `/usr` is made read-only, dm-verity hash computed and written into the
      kernel image, grub installed.

Output: `__build__/images/images/amd64-usr/latest/flatcar_production_image.bin`.

Side products of the same run: the developer container, the "flatcar
container" tarball (`create_prod_tar`), extra sysexts (`create_prod_sysexts`:
podman, zfs, nvidia, ...), OEM sysexts (`create_oem_sysexts`).

### 2.4 What happens at boot

1. grub loads the kernel, passing the verity root hash.
2. The initrd (bootengine) sets up dm-verity, mounts ROOT at `/sysroot` and
   USR at `/sysroot/usr`.
3. Still in the initrd: `/etc` is mounted as an overlayfs (lower = the
   confext `00-flatcar-default.raw` plus systemd's meta layer, upper = `/etc`
   on ROOT), tmpfiles recreates the
   missing rootfs skeleton (`/var`, symlinks like `/bin -> usr/bin`), Ignition
   applies user provisioning on first boot.
4. switch-root. systemd (PID 1) loads the SELinux policy from
   `/etc/selinux/`. No policy is loaded in the initrd.
5. `systemd-sysext` overlays the sysext images onto `/usr`. Stock Flatcar
   does this in the initrd; with full labelling it moves to the real root,
   after the policy is loaded (section 7).

Consequences that matter for labeling:

- `/usr` labels can only come from build time: it is read-only and
  verity-protected. Good news: labels are xattrs inside the filesystem, so they
  are covered by verity and shipped by updates.
- `/` and `/var` are created at first boot, before any policy is loaded.
  Measured: they still end up about 99% labelled at runtime; only a handful of
  early-created files stay unlabelled (see section 7).
- `/etc` is an overlay. Changing a label at runtime copies the file up into
  the upper layer, pinning it against future updates. Labels in the lower
  layer must already be right.
- An update replaces `/usr` only. An older ROOT keeps whatever labels it has.

## 3. SELinux in Flatcar today

- Kernel: `CONFIG_SECURITY_SELINUX=y`, in `CONFIG_LSM`.
- Policy: Gentoo refpolicy, type `mcs`, modules base, container, dbus,
  policykit, sssd, unconfined (stage 2 adds docker, stage 3 kubernetes). Flatcar's changes are one patch:
  `coreos/user-patches/sec-policy/flatcar-selinux-patches/0001-Flatcar-modifications.patch`.
- Default mode: permissive.
- `/usr` is unlabeled. So no domain transition ever happens and **every host
  process runs as `kernel_t`**. This is deliberate: the stated use case is "limit
  containers, not the host". The Flatcar policy patch is largely
  `allow kernel_t ...` rules collected from test failures.
- systemd's own SELinux access checks are compiled out
  (`coreos/user-patches/sys-apps/systemd/0004-systemd-Disable-SELinux-permissions-checks.patch`).
- Ignition is built with `distro.selinuxRelabel=false`
  (`sys-apps/ignition/*.ebuild`).
- The policy module store is moved from `/var/lib/selinux` to
  `/usr/lib/selinux/policy` (`coreos/config/env/sys-apps/policycoreutils`),
  with `/var/lib/selinux` a symlink to it, so `semodule -i` on a node
  fails. Stage 3 keeps the vendor store in `/usr` (modules at priority 100)
  and makes `/var/lib/selinux` a writable store kept in step with it
  (ADR 0003).
- `/usr/sbin/selinuxenabled` is removed from the image because it confused
  Ansible (`profiles/coreos/targets/generic/make.defaults`).
- Full labeling was tried and left commented out in `finish_image`:
  ```
  # TODO: Breaks the system:
  # sudo setfiles ... "${real_root_fs_dir}"
  # sudo setfiles ... "${real_root_fs_dir}"/usr
  ```
  Introduced in b723d2f15a ("Ship /etc from /usr through an overlay mount").
  No record of *how* it broke, and it does not reproduce: with both lines
  enabled the image builds and boots cleanly in permissive mode (section 7).
- Audit drops AVC messages twice: `/etc/audit/rules.d/80-selinux.rules`
  (`exclude,never 1400-1499`) and `99-default.rules` (exclude everything).
  On the exclude list any matching rule drops the record whatever its action
  (`kernel/auditfilter.c:audit_filter`), so the `never` rule drops AVCs
  instead of keeping them.
- `/usr/share/flatcar/etc` is the one labelled part of `/usr` today: it
  carries `/etc` labels, which `file_contexts` does not expect at that path.

## 4. What full labeling changes

The moment `/usr/lib/systemd/systemd` carries `init_exec_t`, PID 1 transitions
to `init_t` and every service moves to its own domain. The host stops being
`kernel_t`. That is the point, and also why it "breaks the system": the
policy has never been exercised that way on Flatcar's filesystem layout.

Parts that need to change, grouped by repo location:

| Area | File(s) | Change |
|------|---------|--------|
| Build-time labeling of `/usr` and `/etc` | `build_library/build_image_util.sh` (`finish_image`) | Run `setfiles` over the whole tree, not just `/etc` (`/boot` needs no special handling: `setfiles` skips it without error). Must happen before `/etc` is copied to `/usr/share/flatcar/etc` and before the rootfs is wiped. |
| Paths Flatcar relocated | policy patch (`*.fc`, `file_contexts.subs_dist`) | The policy knows FHS paths. Flatcar moved things: `/usr/share/flatcar/etc` (should be labeled like `/etc`), `/usr/lib/selinux/policy` (like `/var/lib/selinux`), `/usr/share/baselayout/{passwd,shadow,...}`, `/usr/lib/pam`, `/usr/lib/flatcar`, `/usr/share/containerd`, `/oem`. Path equivalences are the cheap fix. |
| confext image | `finish_image` (`systemd-repart --make-ddi=confext`) | xattrs survive into the image (confirmed). The `.raw` file itself is created after `setfiles` and ends up unlabelled. |
| Sysexts | `build_sysext`, `build_library/sysext_prod_builder` | Label the sysext tree with the base image's `file_contexts` before packing. Otherwise containerd, runc and docker stay unlabeled, and so do the merged directories they share with the base (`/usr/bin`, `/usr/lib`, `/usr/share`), which causes denials in nearly every domain. The overlay root `/usr` itself shows as `tmpfs_t`. |
| Kernel | `sys-kernel/coreos-modules/files/*config*` | `CONFIG_EROFS_FS_SECURITY=y` is already set (confirmed). Policy needs `fs_use_xattr` for erofs, btrfs, overlay; labels on all three are honoured at runtime. |
| Rootfs created at boot (done, stage 1) | bootengine (initrd), tmpfiles, a new unit | `/`, `/var`, `/etc` upper are created with no policy loaded. Needs a relabel after policy load on first boot, or policy-aware creation in the initrd. Must not relabel overlay files whose label is already right (copy-up). |
| Ignition-written files (done, stage 1) | `sys-apps/ignition/*.ebuild` | Flip `selinuxRelabel` to true so Ignition labels what it writes; needs `setfiles` in the initrd. |
| Policy for host domains | policy patch | Later stages. The `kernel_t` allow-rules become irrelevant; real domains (`init_t`, `sshd_t`, `dockerd_t`, ...) need to work. `dockerd_t` covers containerd, the shims, dockerd, docker-proxy and runc as run by the shim; `container_runtime_t` is a file type, not a domain. |
| systemd access checks | systemd patch 0004 | Later stage: drop it once policy covers systemd. |
| Tests | `mantle` repo (kola `coreos.selinux.*`) | Expect `kernel_t` contexts in places **(verify)**. |
| Other artifacts | dev container, container tarball, OEM/extra sysexts | Inherit or need the same labeling. |

Open risks:

- User edits under `/etc/selinux` copy the policy up into the upper layer.
  After an update, `/usr` labels come from the new policy but the loaded
  policy is the old one.
- Machines updated from an older release have an unlabeled ROOT. They need the
  same first-boot relabel, triggered by something other than "first boot".
- Image size: one xattr per inode on btrfs; `/usr` has little headroom
  (`fs_blocks` in `disk_layout.json`).

## 5. Stages

1. Boot with the entire filesystem labeled, permissive mode. (done)
2. Boot in enforcing mode. (done, section 7; non-blocking denials remain)
3. Container runtimes confined properly (containerd, runc, docker; drop the
   `kernel_t` rules). (done, section 7)
4. Kubernetes node: kubelet, CNI, CSI, the kola `kubeadm` tests in enforcing.
5. Upstreaming: update path for existing machines, test suite, systemd patch.

## 6. Stage 1 plan (revised 2026-11-17)

Goal: the fully labelled image (see `GLOSSARY.md`) boots in **enforcing**
mode. Permissive boot is already achieved (section 7).

Done when, on amd64 QEMU in enforcing mode:

- `systemctl is-system-running` reports `running`
- SSH login as `core` works
- `docker run --rm busybox true` works
- `restorecon -Rnv` reports nothing to change on `/usr`, `/etc` and `/`,
  excluding container storage under `/var/lib` (container-runtime stage;
  clean including storage since stage 2)

Work, in order:

1. Label the base sysexts at build time with the image's `file_contexts`.
2. Fix the merged `/usr` view: the overlay root shows as `tmpfs_t` and
   directories shared with a sysext as `unlabeled_t`. This is the root blocker.
3. Label the confext `.raw`. Path equivalence for `/usr/share/flatcar/etc`
   if cheap, otherwise defer.
4. Relabel `/sysroot` (minus `/usr`) in the initrd before switch-root, in a
   local `flatcar/bootengine` clone, triggered by "root not yet labelled";
   enable Ignition's `selinuxRelabel` (ADR 0002).
5. Audit: let only AVC messages through instead of dropping everything; raise
   the audit backlog limit so enforcing-boot denials are not lost.
6. Build-time assertion: fail the image build if any inode on `/usr` lacks a
   label.
7. Boot enforcing and fix the denials that block boot, SSH or docker, in the
   Flatcar refpolicy patch. Non-blocking denials are collected, not fixed.

Constraints: amd64 and QEMU only; labelling always on (no opt-in switch until
upstreaming); refpolicy stays (ADR 0001); nothing committed.

## 7. Results so far

Plan steps 1 and 2 are done (2026-11-16, amd64, qemu_uefi, permissive). Raw
data: `.scratch/selinux-stage1/`.

Build note: `image_to_vm.sh` needs the QEMU OEM sysext, so the image build is
`./build_image --board=amd64-usr --noextract_update --nogenerate_update --replace --oem_sysexts=qemu prod oem_sysext`.

### Baseline (unmodified image)

- All 360 processes run as `kernel_t`.
- `/usr`: 23007 of 23615 entries unlabelled; the rest is `/usr/share/flatcar/etc`.
- `/etc`: 5 of 628 unlabelled. Root partition: about 6 of 644 unlabelled.
- 0 AVC denials, even with both audit exclude rules removed.

### Both commented-out `setfiles` lines enabled

- Builds without changes (23779 files relabelled, image +10 MB) and boots:
  `running`, 0 failed units, SSH works, `docker run --rm busybox true` works.
  Enforcing mode not tested.
- PID 1 is `init_t`. Own domains: udev, sshd, logind, networkd, resolved,
  dbus, journald and others. update_engine, locksmithd and timesyncd run as
  `initrc_t`. containerd stays `init_t` because its sysext is unlabelled
  (with labelled sysexts: `initrc_t`, because Flatcar did not ship
  refpolicy's docker module; `dockerd_t` since stage 2).
  Login shells stay in `sshd_t` / `local_login_t`; no user domain transition.
- AVC denials with both audit rules removed: 433 on a normal boot, more on
  first boot. Largest sources: `sshd_t` (partly test artefact),
  `systemd_tmpfiles_t`, `systemd_userdbd_t`, `getty_t`, `udev_t`, `chkpwd_t`.
  Top targets: `unlabeled_t` (96), `tmpfs_t` (45), `usr_t` (29).
- Unlabelled: 55 on `/usr` (sysext files, merged directories, the confext
  `.raw`), 5 on `/etc`, 5 on `/`, plus the OEM partition.
- `restorecon -Rnv` mismatches: 663 on `/usr` (602 are
  `/usr/share/flatcar/etc`), 12 on `/etc`, 511 on `/var` (docker and
  containerd storage labelled `var_lib_t`).

### Enforcing mode (same two images, no rebuild)

- Baseline boots enforcing cleanly, 0 denials: everything is `kernel_t`, so
  enforcing confines nothing.
- Labelled image does not survive enforcing. This is the likely meaning of
  "Breaks the system". `setenforce 1` at runtime: new SSH logins fail, the
  existing shell (`sshd_t`) cannot exec anything, restarted services exit 127.
  Persistent enforcing: generators and early units exit 126/127 right after
  switch-root, journald hits its start limit, `sysinit.target` is never
  reached, no getty, no SSH.
- First blocker: the sysext overlay. The merged `/usr` root is `tmpfs_t` and every
  directory a sysext also ships (`/usr/lib`, `/usr/bin`, `/usr/share`,
  `/usr/lib/systemd/system`, ...) is `unlabeled_t`, so confined domains cannot
  search `/usr/lib` and the dynamic loader fails.
- Behind that, real policy gaps (seen in permissive): memfd `tmpfs_t` files for
  `udev_t` and `systemd_networkd_t`, `usr_t` files read by tmpfiles, getty and
  chkpwd, the unlabelled `/etc/machine-id` on the login path, no transition
  from `sshd_t` / `local_login_t` to a user domain.
- Data: `.scratch/selinux-stage1/{labelled,baseline}/enforcing/`.

### Stage 1 done: enforcing boot (2026-11-17, image a11)

On amd64 QEMU, enforcing from the first boot (set through a test Ignition
config; the shipped default is still permissive), first and second boot of
the same disk:

- `systemctl is-system-running`: `running`, 0 failed units.
- SSH as `core` lands in `unconfined_u:unconfined_r:unconfined_t:s0`.
- `docker run --rm busybox true`: rc 0.
- `restorecon -Rnv` on `/usr`, `/etc` and `/` (excluding `/var/lib/docker`
  and `/var/lib/containerd`): no changes.
- 215 / 207 AVC denials, none blocking, 0 audit records lost.
- Build assertion: no inode on `/usr` without `security.selinux`.

Data: `.scratch/selinux-stage1/stage1/it9/E-boot{1,2}/`; per-iteration notes
in `it1`..`it9/notes.md`.

Why the merged `/usr` root was `tmpfs_t`, beyond unlabelled sysexts:

- bootengine merged the sysexts in the initrd, with no policy loaded. The
  overlay's top layer is systemd-sysext's meta directory on a private tmpfs;
  tmpfs is `fs_use_trans`, so it cannot carry a label from before policy
  load. Fix: the initrd merge is gone; `systemd-sysext.service` merges after
  switch-root.
- systemd 261 forks `(sd-merge)` with dlopen blocked and loads libselinux
  lazily, so labelling silently does nothing (`Refusing loading of
  'libselinux.so.1'`). Fix: user patch `0009-sysext-Load-libselinux-before-
  forking-the-merge-chil.patch`. Upstream main has the same gap.

Other changes needed to get there:

- Relabel in the initrd (`selinux_label_sysroot` in bootengine) when
  `/sysroot/var` has no label. Overlay files without xino report the lower
  layer's `st_dev`, so setfiles' `FTS_XDEV` skips them; they are passed by
  name with `setfiles -s`.
- libselinux applies `file_contexts.subs` last line first, so specific
  aliases go after the generic one.
- Audit: keep USER_AVC, CONFIG_CHANGE and 1400-1499; backlog 8192 by
  `auditctl -b` and `audit_backlog_limit=8192` on the kernel cmdline.
- openssh, pam, pambase with `USE=selinux`.
- Policy rules, each commented with its AVC in the Flatcar policy patch:
  subs for `/usr/share/flatcar/etc` and `/usr/share/baselayout`; `ssh_sysadm_login`
  on; udev reading the netlink socket the initrd created as `kernel_t`;
  `lvm_t` on the `initrc_t` udev cookie semaphore (dm-verity setup in
  `systemd-confext` hung without it); `genfscon 9p nfs_t`;
  `/usr/lib/flatcar/.*` as `bin_t`; machine-id-setup, ldconfig, random-seed,
  authorized_keys lock; container rules, replaced in stage 2 (below).
- `/etc/\.systemd-confext` is `<<none>>`: its metadata sits on a read-only
  pre-policy tmpfs that cannot be relabelled.

Open items for later stages:

- Remaining denials grouped in
  `.scratch/selinux-stage1/stage1/remaining-denials.txt`: mostly `sshd_t`
  keyrings and logind, `systemd_tmpfiles_t` creates, `udev_t` on the
  unlabelled OEM partition, `systemd_nsresourced_t`.
- containerd and dockerd run as `initrc_t`, not a runtime domain.
  Resolved in stage 2.
- Ignition's own relabel uses `setfiles -f -`, which can in theory skip an
  overlay file whose inode number collides; bootengine's relabel covers it
  on first boot. Untested.
- The bootengine changes live in an uncommitted local clone, fed to the
  build through a throwaway mirror in `workon/`
  (`.scratch/selinux-stage1/stage1/sync-bootengine.sh`).

### Stage 2 done: container runtimes (2026-11-18, image a14)

Enforcing, amd64 QEMU, first and second boot. Data:
`.scratch/selinux-stage2/it3/E-boot{1,2}/`; notes in `it1`..`it3/notes.md`.

- containerd, the shims, dockerd, docker-proxy and runc run as `dockerd_t`.
  The only `kernel_t` processes are kernel threads. Cause of the old
  `initrc_t`: Flatcar did not ship `sec-policy/selinux-docker`, whose file
  contexts already cover the sysext paths in `/usr/bin`.
- Containers run as `container_t` with a distinct MCS pair each, through
  docker and through containerd's CRI (`crictl`, `enable_selinux`).
  `ctr run` gives `spc_t`: `ctr` has no label option and refpolicy moves an
  engine executing `container_ro_file_t` into `spc_t`.
- Passing: `docker run`, `:z` / `:Z` bind mounts, `-p`, `docker build`,
  `--tmpfs`, named volumes, `-t`, `exec`, `logs`, `ctr run`, a CRI pod
  (needs `cgroup_parent` with the systemd cgroup driver).
- 0 denials with a container type or `kernel_t`, 0 audit records lost.
  `restorecon` clean on `/`, `/var/lib/containerd`, `/var/lib/docker`,
  `/var/log/pods`, `/opt/containerd` after all tests. 228 / 216 denials at
  boot (stage 1: 215 / 207), all pre-existing combinations.
- Removed: the whole Flatcar `kernel_t` block and the "system not labelled"
  container hacks, including `container_t var_lib_t:file entrypoint`.
  Kept, proven hit with an auditallow module: `container_t kernel_t:system
  module_request` (containers with NET_ADMIN can autoload rtnl-link
  modules; existing Flatcar decision for flannel) and the stage 1 udev
  netlink rule.

refpolicy gaps found (details in ADR 0001):

- moby's containerd image store and containerd's CRI do not apply a mount
  label to the container rootfs, so it stays `container_ro_file_t`, which
  refpolicy only lets `container_t` read. Worked around with manage rules
  for `container_t` on `container_ro_file_t`. That type carries no MCS
  categories, so writes to container rootfs are not separated between
  containers by MCS. Replaced in stage 5 by a proper mount label.
- Engine name transitions cover podman and docker graph drivers, not
  containerd's `snapshots` and `sandboxes`.
- The `"volumes"` name transition contradicts refpolicy's own file
  contexts; replaced by `"_data"`.
- `:z` in a home directory needs `dockerd_t` to search homes and relabel
  from `user_home_t`; outside homes it needs an admin-set label first.
- containerd's opt plugin is silently denied creating `/opt/containerd`
  (`files_dontaudit_manage_usr_dirs`); now labelled `container_var_lib_t`.

Build note: a binpkg is masked whenever its user patch changes, even only
the header, so `sys-apps/systemd` had to be rebuilt after patch 0009's
author line changed.

### Stage 3 done: Kubernetes the Flatcar way (2026-11-18, image a20)

Enforcing, amd64 QEMU: the sysext-bakery `kubernetes` extension via
Ignition, `kubeadm init`, Cilium. First boot, reboot, and a boot after a
simulated vendor policy change. Data: `.scratch/selinux-stage5/F4-b{1,2,3}`.

- Node Ready, all 12 pods Running, no restarts beyond the reboot.
  Workload pods run as `container_t` with distinct MCS pairs; pod-to-pod,
  service DNS, hostPath and emptyDir writes, `exec` and `logs` pass.
  Privileged pods (cilium, kube-proxy) run as `spc_t`, kubelet as
  `kubelet_t`, kubeadm as `kubeadm_t`.
- 0 denials with container, kube or policy store types. `restorecon -n`
  clean on the Kubernetes paths and `/`, except `/var/lib/containerd`:
  containerd's CRI now gives writable snapshots and sandbox files the pod's
  `container_file_t` label with MCS, where `file_contexts` says
  `container_ro_file_t`. Those paths are `<<none>>` since stage 5.
- etcd crash-looped after every reboot: its files carried the categories
  of its old pod (an MCS constraint, no AVC). `/var/lib/etcd` is now
  `container_etcd_file_t` with a `range_transition` to `s0`. Other
  hostPath data that must outlive a pod needs a fixed
  `seLinuxOptions.level`.
- Extensions built outside this repository must be labelled at build time
  (ADR 0004). The unmodified bakery image made SSH unreachable; the tests
  use a copy labelled with `label-sysext.sh`.
- Extensions merged after switch-root: start jobs for their units were
  dropped from the boot transaction (requeue drop-in), and an extension
  with `tmpfiles.d` deadlocked `systemd-tmpfiles-setup-again.service`
  for about 300 seconds in any SELinux mode (ordering fixed).
- Writable store: a local module survives a reboot; with the vendor
  checksum changed, the initrd drops the stale build and the store
  service rebuilds with the local module. A real A/B update is untested.
- The documented `kubeadm.service` can hit the 90 s start timeout on slow
  image pulls (not SELinux); the tests raise `TimeoutStartSec`.

### Stage 4 done: no denials (2026-11-19, image a24)

0 AVCs and 0 `SELINUX_ERR` in the serial log and the whole journal,
including logout and shutdown, on a plain boot with SSH and console
logins and on the stage 3 cluster. Data: `.scratch/selinux-stage6/`
(`a23-*` for reboots, `a24-*`, check script `final.sh`). Stage 3 left
about 200 per boot, all in host domains.

- Labelling, not policy, for the `unlabeled_t` denials: the OEM partition
  was never labelled (`setfiles` stops at mount points); now labelled in
  `finish_image` and `install_oem_sysext`. Nodes installed earlier keep
  an unlabelled `/oem`.
- `/run` paths created before the policy loads or by `initrc_t` helpers
  (motdgen, issuegen) get file contexts and named type transitions.
- The `systemd-user` PAM file lacked `pam_selinux`, so the user manager
  stayed `init_t` and `user@.service` came up degraded.
- Hidden denials were behind kubelet's "Could not get process start
  time" (`kernel_getattr_proc`) and pam_systemd's failed CreateSession
  over varlink (pidfs getattr).
- dontaudit only where the operation is an optional probe: memory pressure
  watches on unlabelled cgroup files, capability probes in
  `systemd-nsresourced` and `systemd-hwdb`.
- Kubernetes installed outside `/usr` (image-builder's `/opt/bin`) needs
  its own file contexts or a relabel; Flatcar does not ship those.

### Stage 5 done: per-container rootfs labels (2026-11-19, image a25)

kubeadm + Cilium and docker on one VM, first boot and reboot. Data:
`.scratch/selinux-stage7/a25-B{1,2,2b}`.

- The stage 2 rules letting `container_t` manage and execute
  `container_ro_file_t` are gone. containerd's CRI already mounts each
  pod rootfs with `context=container_file_t:<pod MCS>`; a running pod's
  writable snapshot shows its categories, lower layers stay
  `container_ro_file_t:s0`.
- moby 29.9.3 with the containerd image store discarded the mount label
  (`rwLayer.Mount`). User patch
  `app-containers/docker/0001-daemon-containerd-apply-the-SELinux-mount-label-to-the-rootfs.patch`
  adds it to overlay mounts. Without it, `docker run` fails with
  "exec /bin/sh: permission denied". Candidate for upstream.
- `<<none>>` in `container.fc` for everything below containerd's
  `snapshots` and `sandboxes` (the directories keep their type), the CRI
  shm mounts, docker's per-container `hostname`/`hosts`/`resolv.conf`
  and `/var/lib/docker/rootfs`. `restorecon -Rn` reports nothing on
  `/var/lib/containerd`, `/var/lib/docker`, `/var/lib/kubelet` and `/`
  (`-x`).
- 0 AVCs. Pods `container_t` with distinct MCS; docker `run`, `exec`,
  `cp`, `commit`, `build`, `export` pass; `ctr run` is `spc_t` as before.
- Left: a running docker container's `-json.log` is created
  `container_var_lib_t`, file contexts say `container_log_t` (harmless).
  Untested: `scratch` images, the overlay2 graph driver.
