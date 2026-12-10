# Decisions and completed work

Finished work and the decisions behind it, kept for the _why_. One short entry each; the
full measurements and checks are in the git history of this file and of
`docs/backup/README.md`. Open work lives in [todo.md](todo.md).

## Rules that must not be undone

- **Never mount `/mnt/data/backups` whole into an app.** It holds the database dumps and
  the Proxmox configuration copy, which any app mounting it would serve to its users.
- **Restore Pulsar from PBS to a new VMID.** Snapshots taken after `backup=0` hold no
  `scsi1`, and what an in-place restore does to an excluded disk is undocumented.
- **Keep off Astra what a restore of Astra needs.** The B2 key, Zerobyte's restic password
  and the Obsidian LiveSync secrets are in the official Bitwarden cloud, and Zerobyte's
  `APP_SECRET` is saved outside Astra too, because Vaultwarden runs on Astra and goes down with it.
  The same cloud also holds Infisical's bootstrap and service token, the
  AppFlowy and Immich secrets, and the Homarr and Speedtest keys
  ([secrets.md](secrets.md)).
- **Address drives by model or UUID, never `nvmeXn1`.** The two NVMe drives swapped kernel
  names on the reboot of 2026-09-13.
- **`backup_user@pbs` cannot delete backups, on purpose.** It only holds `DatastoreBackup`,
  so a compromised Astra cannot erase its own backups; deleting snapshots is done by hand in
  the PBS web UI.
- **Do not install `grub-efi-amd64` in LXC 103.** `pbs3to4 --full` warns about it, but a
  container never boots through GRUB.

## Backups

- **2026-09-09 — Backblaze B2 adopted as the off-site target.** Immich first, then every
  other job; bucket `astra-pulsar-backup`, lifecycle `daysFromHidingToDeleting: 1`. MEGA A
  and C are frozen, MEGA B retired (see [todo.md](todo.md)).
- **2026-09-11 — Cold disk out of PBS (`backup=0` on `scsi1`).** A copy on the same Netac
  never survived its failure; the Tier 2 content goes to Backblaze instead. Accepted
  because every Tier 2 path on the Netac had an off-site copy by then.
- **2026-09-11 — One Crafty job for all three servers (Crafty Backups).** The MEGA job only
  covered Nous Deux, so Survie 1.20.4 and Roots SMP had no off-site copy until then.
- **2026-09-11 — Nightly copy of the Proxmox configuration.** Nothing else kept `/etc/pve`
  or `/etc/proxmox-backup` off the host ([proxmox-config-copy.md](backup/proxmox-config-copy.md)).
- **2026-09-13 — Whole app roots instead of per-app jobs.** The K3s Data and Docker Data
  jobs copy `/opt/k3s-data` and `/opt/docker-data` whole, so a new app is covered without a
  new job. Live database directories are excluded: their dumps are the copy.
- **2026-09-13 — No separate Zerobyte job for the dumps.** `/mnt/data/backups/dumps/` is
  already inside the Backups job.
- **2026-09-14 — Nightly database dumps.** A file-level copy of a running database may be
  corrupt; the dumps are consistent. Installed by copy in `/usr/local/sbin`, not run from
  `/opt/ops`, because that clone is editable by a user account. Restore tested end to end on
  2026-09-15 ([database-dumps.md](backup/database-dumps.md)).
- **2026-09-14 — Immich is not in the dump script.** Its PostgreSQL carries vector
  extensions, so a plain `pg_dump` cannot be restored on a vanilla server; Immich dumps
  itself into `library/backups/`, which Backblaze covers.
- **2026-09-14 — CouchDB is not dumped.** Its files are copied raw by the K3s Data job and the
  notes are end-to-end encrypted by LiveSync; a restore was tested on 2026-09-14.
- **2026-09-14 — Zerobyte restores to `/mnt/data/restore` only.** Every data mount is
  read-only, so a backup can never damage its source.
- **2026-09-15 — `zerobyte.db` joins the dumps.** `/var/lib/zerobyte` lies outside every
  Zerobyte volume, so only PBS held it.
- **2026-09-15 — Zerobyte notifies Discord only.** No ntfy webhook wanted. Messages over
  ~5,970 characters still fail (open in [todo.md](todo.md)).
- **2026-09-15 — Crafty archives stay compressed and taken live (`compress=1`,
  `shutdown=0`).** The watcher already stops Roots SMP when empty, so the 04:00 archive
  usually copies a stopped server; `shutdown=1` would restart a sleeping server while the
  watcher holds its port. Compression saves about 3G on the Netac.
- **2026-09-23 — `Mega A`, `Mega C` and `Mega D` left as is, purge planned for
  ~2027-03-23.** No migration of their frozen snapshots to Backblaze. Replaces the earlier
  `todo.md` dates for `Mega A` and `Mega D` with a single date six months out, tracked as
  an open item in [todo.md](todo.md). The Portainer job's own cleanup stays open on its
  original date, it was never on MEGA.
- **2026-09-25 — Secrets copied by hand to the official Bitwarden cloud only.** Whether to
  add an automated encrypted copy is still open ([todo.md](todo.md)).
- **2026-10-05 — `Mega B` purged with `Mega A`, `Mega C` and `Mega D`, ~2027-03-23.**
  The four MEGA repositories go on the same day. Replaces the 2026-09-09 choice to keep
  `Mega B` on MEGA with no purge date. Its snapshots hold the only copy of the Immich
  database dumps from July and August 2026, and go with it.
- **2026-11-01 — Filebrowser Quantum 2.0.2 stores its data in SQLite.** The upgrade replaced
  the BoltDB `database.db` with `database.sqlite`, imported once from the renamed
  `database.db.old`. The file is still copied raw by the K3s Data job and has no line in
  the dump script ([database-dumps.md](backup/database-dumps.md)).
- **Films are not backed up.** They can be downloaded again.

## Storage

- **2026-09-09 — Space reclaimed on the Netac.** `fstrim -av` in Pulsar returned 137G of
  dead space left by the deleted Kiwix library; `tune2fs -m 1` released 38G of ext4 reserve
  that PBS could never use; AdGuard's query log went from 90 to 7 days.
- **2026-09-11 — Crafty growth cut at the source.** Survie 1.20.4 and Nous Deux archive
  schedules paused (worlds no longer played); only Roots SMP archives daily.
- **2026-09-13 — Data placed by value, not by service.** Irreplaceable data (databases,
  configs, photos, worlds) lives on the WD Blue with three copies: the disk, PBS, Backblaze.
  Replaceable data or copies (films, ISOs, lab VMs, Crafty archives, the PBS datastore) live
  on the Netac with no backup required. No hardware purchase (both M.2 slots taken, no room
  for a SATA drive); no ZFS mirror, since a dead disk is handled by restoring within hours.
- **2026-09-15 — Personal files on their own virtual disk, `drive`.** A dedicated 64G thin
  disk on the WD Blue (`scsi2`), not a folder of the system disk: a full `drive` must not
  stop the apps. Filled on 2026-09-20 with `rsync -a` as root to keep the `1000:1000` owner
  both apps need; the originals on the Netac were deleted on 2026-09-21 after a second
  checksum comparison. Films stay on the Netac, shown read-only.
- **2026-09-21 — Old PBS snapshots of `vm/100` deleted.** The seven snapshots that still
  held the cold disk took about 350G of the datastore. The history of Pulsar's system disk
  before 2026-09-12 went with them.
- **2026-09-22 — Netac split into LVM compartments.** One ext4 filesystem holding the PBS
  datastore, the Pulsar cold disk and the ISOs let any of them starve the others. The Netac
  is now VG `netac`: LV `pbs` (300G, fixed), LV `files` (32G, fixed, mounted at
  `/mnt/pve/vault` under the old name and path so the CD-ROM references of lab VMs 105–108
  needed no change) and the thin pool `thin` for Pulsar's cold disk
  ([infrastructure.md](infrastructure.md#disks)). Chunk size forced to 64 KiB
  (`lvcreate -c 64k`) to match `pve/data`: LVM's default for a pool this size was 512 KiB
  and warned about slow zeroing.
  **Incident, same day:** the live `qm disk move 100 scsi1 vault-thin` wrote all 500G of the
  virtual disk and filled the pool to 96 %. `fstrim` in Pulsar barely moved it, even after
  `umount /mnt/data`: other mount namespaces still held the disk, and the move had left
  Proxmox's `zeroinit` filter on `drive-scsi1`. Growing `thin` to 620G spent the ~100G
  reserve. On 2026-09-23, `qm shutdown 100` then `qm start 100` let `fstrim` hand the space
  back (pool down to about 14 %). After any live `qm disk move` onto a thin pool: stop and
  start the VM from Proxmox, then run `fstrim`.

## PBS (LXC 103)

- **2026-09-12 — PBS upgraded to 3.4.9, then to 4 on 2026-09-13.**
  `proxmox-backup-manager versions` prints the APT _candidate_, not the installed version:
  check with `dpkg`. The root disk was grown from 8G to 16G first, as the upgrade guide
  asks for 10G free.
- **2026-09-12 — `nesting=1` on LXC 103.** Without it, every unit that asks systemd for
  sandboxing died with `226/NAMESPACE`, so `logrotate` had never run since install.
- **2026-09-13 — LXC 103 on the host's time zone.** Its jobs ran two hours late in UTC.
- **2026-09-13 — Astra rebooted onto kernel `7.0.14-16-pve`.** Every guest came back on its
  own (`onboot: 1`).

## Monitoring

- **2026-09-11 — Alerts on `vault` at 75 %, on LXC 101 and on LXC 103**, through Beszel,
  plus a Kuma DNS monitor for AdGuard ([monitoring.md](monitoring.md)).
- **2026-09-25 — Uptime Kuma reorganised and closed to the Internet**
  ([monitoring.md](monitoring.md#uptime-kuma)). One group held all 30 monitors and two
  outages each sent 25 alerts with nothing naming the cause: groups now follow what fails
  together, with a `Core` group for what everything else depends on. The UI moved to
  `uptime.lan`; only a badge and the push paths stay public, on `kuma-probe.enoal.fr`, so
  UptimeRobot can still watch Kuma. A second, louder Discord channel was dropped: the phone
  cannot treat two channels differently, and no alert may wake anyone at night.
- **2026-10-06 — The thin pools `local-lvm` and `vault-thin` get an alert.** `local-lvm`
  had its volumes add up to 766G for 794G, and nothing would have said when one snapshot
  more took it above. A script on Astra now pushes to Kuma every 5 min: `down` above 100 %
  provisioned, 90 % real fill or 80 % metadata ([monitoring.md](monitoring.md)). The
  snapshots `Before-Dotfiles` (VM 108) and `Before_update` (LXC 101) were deleted the same
  day, bringing `local-lvm` down to 682G.

## Security

Fixes from the security audit of 2026-09-08 for apps with more privileges than they need.
A container that holds host-level privileges turns a flaw in one small app into control of
Pulsar.

- **2026-09-14 — Classic Filebrowser removed (`ca56a5a`).** The project was archived on
  2026-09-01 and gets no security fixes; `drive.enoal.fr` now reaches Filebrowser Quantum.
- **2026-09-14 — Filebrowser Quantum as uid 1000 (`c1b5a9e`)** and **2026-09-15 — SFTPGo
  as uid 1000 (`e87b3b6`).** As root, SFTPGo's account could read and delete the dumps. See
  [`k3s/filebrowser-quantum/README.md`](../k3s/filebrowser-quantum/README.md) for what
  undoes the ownership.
- **2026-09-15 — Cloudflare tunnel removed (`90d75ad`).** It ran with no route at all.
- **2026-09-15 — dashdot without privileged mode (`dc21b1d`).** It ran `privileged: true`
  with `/` mounted: a flaw in it was root on Pulsar. Now uid 1000 with five read-only
  mounts; the data-disk mount needs the empty `/mnt/data/.dashdot`.
- **2026-09-15 — portracker without ptrace or `SYS_ADMIN` (`dfa6af3`).** The host PID
  namespace with `SYS_PTRACE` let it attach to any host process. It still lists every port,
  but no longer names the program behind host ports (`sudo ss -tulpn` on Pulsar does).
- **2026-09-15 — CrowdSec bans reach the containers.** NPM restores the visitor's address
  behind Cloudflare, then the bouncer was hooked into `DOCKER-USER`, in that order, or the
  first ban would have cut every public site
  ([`docker/crowdsec/README.md`](../docker/crowdsec/README.md)).
- **2026-10-05 — CrowdSec bans also block traffic through Cloudflare (`a272bc5`).** The
  `cloudflare-sync` service writes CrowdSec's own bans into the WAF custom rule _CrowdSec
  bans_ on `enoal.fr`, once a minute; a ban on a phone's 4G address showed Cloudflare's
  block page. The Worker Bouncer failed to deploy on 2026-09-15, and an IP list, tried
  first, locked every list write of the account from 2026-10-04 (`429`, code `10040`).
  The community list stays on the firewall alone: it would not fit, and over 18 days it
  would have stopped 97 attack attempts through NPM
  ([`docker/crowdsec/README.md`](../docker/crowdsec/README.md#bans-behind-cloudflare)).
- **2026-10-05 — Samba, the k3s API and AdGuard limited to the LAN and the VPN.** The
  box's IPv6 firewall is on, and each machine also filters on its own, so a box reset
  exposes nothing private. Only IPv4 is allowed: no device used them over IPv6
  ([infrastructure.md](infrastructure.md#firewalls)).
- **2026-10-06 — PBS limited to the LAN and the VPN, like AdGuard.** Its web UI, backup
  API, SSH and Beszel agent accept only IPv4 from the LAN and the VPN; every client already
  used them that way ([infrastructure.md](infrastructure.md#firewalls)).
- **2026-10-11 — Disk alert on Astra raised from 75 % to 85 %.** The PBS garbage
  collection runs once a week (Sunday 05:00) and frees about 30 GiB at once, so
  `pbs-datastore` fills all week and peaked at 75.6 % just before it, which tripped the
  old alert every week. At 85 % the alert fires with about 47 GB still free
  ([monitoring.md](monitoring.md)).
- **2026-10-12 — Astra limited to the LAN and the VPN.** Pulsar, the most exposed machine,
  shares Astra's network, and root on Astra controls every guest and backup. SSH refuses
  passwords since 2026-10-11, root included, and the Proxmox firewall now lets only the LAN
  and the VPN reach SSH, the web UI, SPICE, NUT and ping; `rpcbind` is off
  ([infrastructure.md](infrastructure.md#firewalls)).
- **2026-10-18 — Names behind Cloudflare refuse requests that skip it.** NPM answers 403
  to an HTTPS request for `enoal.fr` or a subdomain that arrives without Cloudflare's
  client certificate (Authenticated Origin Pulls, zone-level, own CA), except from the LAN
  and the VPN. The DNS-only names are left out. The settings sit in two central files
  rather than in each host's Advanced tab, so they are versioned in one place. Four and a
  half days of observation before the refusal: every request from Cloudflare carried the
  certificate ([docker/npm/README.md](../docker/npm/README.md#requests-that-skip-cloudflare)).
- **2026-10-20 — No SSH from Pulsar to Astra, AdGuard and PBS.** Pulsar is the machine
  that serves the Internet, and nothing on it needs SSH towards the other three: no
  configuration, scheduled task or monitor uses it. Their firewalls now refuse port `22`
  from `192.168.1.201`, so a tool that tries fails at once. AdGuard and PBS answer with an
  ICMP "port unreachable": Astra's bridge firewall drops the TCP reset of a container as
  invalid, which left Pulsar waiting for a timeout. The Proxmox configuration copy at 01:30
  runs the other way, from Astra to Pulsar, and is not affected
  ([infrastructure.md](infrastructure.md#firewalls)).
- **2026-10-27 — DMARC policy set to `quarantine`.** Cloudflare's security scan flagged the
  `p=none` record. Every `@enoal.fr` sender goes through Resend: test messages from
  Gmail and Wallos passed DMARC, and no legitimate sender failed in the aggregate reports.
  `reject` follows after a few weeks of clean reports
  ([email.md](email.md#dns-authentication-records)).
- **2026-11-02 — Traefik trusts `10.42.0.1/32` only.** Behind NPM, every app saw
  `10.42.0.1` instead of the visitor. The wide private ranges of an earlier, undocumented
  configuration were not restored. Quantum's logs stay on `10.42.0.1` until a stable
  release has `http.trustedProxies`
  ([infrastructure.md](infrastructure.md#traefik-and-the-visitors-address)).
- **2026-11-02 — The Minecraft proxy scenario bans for real.** After a month in simulation,
  the addresses it had flagged were all hosting and transit ranges, hitting in bursts
  at the same hours with packets no Minecraft client sends. A ban lasts 4 h and can be
  lifted in the Web UI
  ([docker/crowdsec/README.md](../docker/crowdsec/README.md#minecraft-proxy-scans)).
- **2026-11-03 — CrowdSec and a LAN filter cover the k3s ports.** kube-proxy accepts their
  traffic ahead of UFW and of every iptables chain the bouncer can use. The bouncer runs in
  its nftables mode, which filters before k3s, and the table `k3s_guard` drops the k3s ports
  coming from the LAN, SFTPGo aside. Source ranges on the Kubernetes services were set
  aside: they do not cover NodePorts
  ([infrastructure.md](infrastructure.md#firewalls)).

## Apps

- **2026-12-10 — n8n, webcheck, dashdot, the Docker registry and its UI, Homer and the
  GitHub runners are disabled.** None of them was in use any more. Their data stays on
  Pulsar, still copied by the K3s Data job; n8n leaves the nightly database dumps.
