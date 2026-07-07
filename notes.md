```
[tobiko@localhost ~]$ cat /etc/os-release 
NAME="Rocky Linux"
VERSION="9.8 (Blue Onyx)"
RELEASE_TYPE="stable"
ID="rocky"
ID_LIKE="rhel centos fedora"
VERSION_ID="9.8"
PLATFORM_ID="platform:el9"
PRETTY_NAME="Rocky Linux 9.8 (Blue Onyx)"
ANSI_COLOR="0;32"
LOGO="fedora-logo-icon"
CPE_NAME="cpe:/o:rocky:rocky:9::baseos"
HOME_URL="https://rockylinux.org/"
VENDOR_NAME="RESF"
VENDOR_URL="https://resf.org/"
BUG_REPORT_URL="https://bugs.rockylinux.org/"
SUPPORT_END="2032-05-31"
ROCKY_SUPPORT_PRODUCT="Rocky-Linux-9"
ROCKY_SUPPORT_PRODUCT_VERSION="9.8"
REDHAT_SUPPORT_PRODUCT="Rocky Linux"
REDHAT_SUPPORT_PRODUCT_VERSION="9.8"
```
rocky os wants to be treated like rhel

```
[tobiko@localhost ~]$ uname -r
5.14.0-687.10.1.el9_8.0.1.aarch64
```
5.14.0 is base kernel version<br>
687.10.1 is RHEL build/patch - this increments as Red Hat ships updates<br>
el9_8 is enterprise linux 9.8<br>
aarch64 is my macbook architecture


```
[tobiko@localhost ~]$ whoami
tobiko
```
that's me

```
[tobiko@localhost ~]$ id
uid=1000(tobiko) gid=1000(tobiko) groups=1000(tobiko),10(wheel) context=unconfined_u:unconfined_r:unconfined_t:s0-s0:c0.c1023
```
wheel group gets access to sudo<br>
by default, tobiko is unprivileged user<br>


```
[tobiko@localhost ~]$ dnf check-update
Rocky Linux 9 - BaseOS                           11 MB/s | 7.4 MB     00:00    
Rocky Linux 9 - AppStream                        11 MB/s |  11 MB     00:01    
Rocky Linux 9 - Extras                           36 kB/s |  17 kB     00:00    

NetworkManager.aarch64                 1:1.54.3-3.el9_8                baseos   
NetworkManager-adsl.aarch64            1:1.54.3-3.el9_8                baseos   
NetworkManager-bluetooth.aarch64       1:1.54.3-3.el9_8                baseos   
NetworkManager-config-server.noarch    1:1.54.3-3.el9_8                baseos   
NetworkManager-libnm.aarch64           1:1.54.3-3.el9_8                baseos   
NetworkManager-team.aarch64            1:1.54.3-3.el9_8                baseos   
NetworkManager-tui.aarch64             1:1.54.3-3.el9_8                baseos   
NetworkManager-wifi.aarch64            1:1.54.3-3.el9_8                baseos   
NetworkManager-wwan.aarch64            1:1.54.3-3.el9_8                baseos   
bind-libs.aarch64                      32:9.16.23-40.el9_8.2           appstream
bind-license.noarch                    32:9.16.23-40.el9_8.2           appstream
bind-utils.aarch64                     32:9.16.23-40.el9_8.2           appstream
buildah.aarch64                        2:1.43.1-2.el9_8                appstream
cockpit.aarch64                        356.2-1.el9_8.rocky.0.1         baseos   
cockpit-bridge.noarch                  356.2-1.el9_8.rocky.0.1         baseos   
cockpit-packagekit.noarch              356.2-1.el9_8.rocky.0.1         appstream
cockpit-storaged.noarch                356.2-1.el9_8.rocky.0.1         appstream
cockpit-system.noarch                  356.2-1.el9_8.rocky.0.1         baseos   
cockpit-ws.aarch64                     356.2-1.el9_8.rocky.0.1         baseos   
cockpit-ws-selinux.aarch64             356.2-1.el9_8.rocky.0.1         baseos   
containernetworking-plugins.aarch64    1:1.9.0-3.el9_8                 appstream
coreutils.aarch64                      8.32-41.el9_8                   baseos   
coreutils-common.aarch64               8.32-41.el9_8                   baseos   
dracut.aarch64                         057-117.git20260625.el9_8       baseos   
dracut-config-rescue.aarch64           057-117.git20260625.el9_8       baseos   
dracut-network.aarch64                 057-117.git20260625.el9_8       baseos   
dracut-squash.aarch64                  057-117.git20260625.el9_8       baseos   
evince.aarch64                         40.5-4.el9_8.1                  appstream
evince-libs.aarch64                    40.5-4.el9_8.1                  appstream
evince-nautilus.aarch64                40.5-4.el9_8.1                  appstream
evince-previewer.aarch64               40.5-4.el9_8.1                  appstream
evince-thumbnailer.aarch64             40.5-4.el9_8.1                  appstream
expat.aarch64                          2.5.0-6.el9_8.1                 baseos   
firefox.aarch64                        140.12.0-1.el9_8                appstream
flatpak.aarch64                        1.12.9-4.el9_8.1                appstream
flatpak-libs.aarch64                   1.12.9-4.el9_8.1                appstream
flatpak-selinux.noarch                 1.12.9-4.el9_8.1                appstream
flatpak-session-helper.aarch64         1.12.9-4.el9_8.1                appstream
gdm.aarch64                            1:40.1-44.el9_8                 appstream
giflib.aarch64                         5.2.1-10.el9_8.2                appstream
glibc.aarch64                          2.34-272.el9_8                  baseos   
glibc-all-langpacks.aarch64            2.34-272.el9_8                  baseos   
glibc-common.aarch64                   2.34-272.el9_8                  baseos   
glibc-gconv-extra.aarch64              2.34-272.el9_8                  baseos   
glibc-langpack-en.aarch64              2.34-272.el9_8                  baseos   
gnome-shell.aarch64                    40.10-35.el9_8.1                appstream
gnutls.aarch64                         3.8.10-4.el9_8                  baseos   
hplip-common.aarch64                   3.21.2-6.el9_8.4                appstream
hplip-libs.aarch64                     3.21.2-6.el9_8.4                appstream
iwl100-firmware.noarch                 39.31.5.1-161.el9_8             baseos   
iwl1000-firmware.noarch                1:39.31.5.1-161.el9_8           baseos   
iwl105-firmware.noarch                 18.168.6.1-161.el9_8            baseos   
iwl135-firmware.noarch                 18.168.6.1-161.el9_8            baseos   
iwl2000-firmware.noarch                18.168.6.1-161.el9_8            baseos   
iwl2030-firmware.noarch                18.168.6.1-161.el9_8            baseos   
iwl3160-firmware.noarch                1:25.30.13.0-161.el9_8          baseos   
iwl5000-firmware.noarch                8.83.5.1_1-161.el9_8            baseos   
iwl5150-firmware.noarch                8.24.2.2-161.el9_8              baseos   
iwl6000g2a-firmware.noarch             18.168.6.1-161.el9_8            baseos   
iwl6000g2b-firmware.noarch             18.168.6.1-161.el9_8            baseos   
iwl6050-firmware.noarch                41.28.5.1-161.el9_8             baseos   
iwl7260-firmware.noarch                1:25.30.13.0-161.el9_8          baseos   
kernel.aarch64                         5.14.0-687.17.1.el9_8           baseos   
kernel-core.aarch64                    5.14.0-687.17.1.el9_8           baseos   
kernel-modules.aarch64                 5.14.0-687.17.1.el9_8           baseos   
kernel-modules-core.aarch64            5.14.0-687.17.1.el9_8           baseos   
kernel-tools.aarch64                   5.14.0-687.17.1.el9_8           baseos   
kernel-tools-libs.aarch64              5.14.0-687.17.1.el9_8           baseos   
libeconf.aarch64                       0.4.1-7.el9_8                   baseos   
libertas-sd8787-firmware.noarch        20260609-161.el9_8              baseos   
libexif.aarch64                        0.6.22-6.el9_8.1                appstream
libldb.aarch64                         4.23.5-10.el9_8                 baseos   
libpng.aarch64                         2:1.6.37-15.el9_8.2             baseos   
libsane-hpaio.aarch64                  3.21.2-6.el9_8.4                appstream
libsmbclient.aarch64                   4.23.5-10.el9_8                 baseos   
libsolv.aarch64                        0.7.24-5.el9_8                  baseos   
libtasn1.aarch64                       4.16.0-10.el9_8                 baseos   
libusbx.aarch64                        1.0.30-1.el9_8                  baseos   
libwbclient.aarch64                    4.23.5-10.el9_8                 baseos   
libxml2.aarch64                        2.9.13-14.el9_8.1               baseos   
linux-firmware.noarch                  20260609-161.el9_8              baseos   
linux-firmware-whence.noarch           20260609-161.el9_8              baseos   
man-pages.noarch                       6.04-10.el9_8                   baseos   
mutter.aarch64                         40.9-33.el9_8                   appstream
netronome-firmware.noarch              20260609-161.el9_8              baseos   
nftables.aarch64                       1:1.0.9-7.el9_8                 baseos   
openssl.aarch64                        1:3.5.5-4.el9_8                 baseos   
openssl-fips-provider.aarch64          1:3.5.5-4.el9_8                 baseos   
openssl-libs.aarch64                   1:3.5.5-4.el9_8                 baseos   
passt.aarch64                          0^20251210.gd04c480-5.el9_8     appstream
passt-selinux.noarch                   0^20251210.gd04c480-5.el9_8     appstream
podman.aarch64                         6:5.8.2-3.el9_8                 appstream
poppler.aarch64                        21.01.0-24.el9_8.1              appstream
poppler-cpp.aarch64                    21.01.0-24.el9_8.1              appstream
poppler-glib.aarch64                   21.01.0-24.el9_8.1              appstream
poppler-utils.aarch64                  21.01.0-24.el9_8.1              appstream
python3-libxml2.aarch64                2.9.13-14.el9_8.1               baseos   
python3-nftables.aarch64               1:1.0.9-7.el9_8                 baseos   
python3-perf.aarch64                   5.14.0-687.17.1.el9_8           appstream
python3-urllib3.noarch                 1.26.5-8.el9_8                  baseos   
qemu-guest-agent.aarch64               17:10.1.0-17.el9_8.3            appstream
rsync.aarch64                          3.2.5-7.el9_8.2                 baseos   
samba-client-libs.aarch64              4.23.5-10.el9_8                 baseos   
samba-common.noarch                    4.23.5-10.el9_8                 baseos   
samba-common-libs.aarch64              4.23.5-10.el9_8                 baseos   
selinux-policy.noarch                  38.1.75-2.el9_8                 baseos   
selinux-policy-targeted.noarch         38.1.75-2.el9_8                 baseos   
sos.noarch                             4.11.0-1.el9_8                  baseos   
sqlite-libs.aarch64                    3.34.1-10.el9_8                 baseos   
systemd.aarch64                        252-67.el9_8.4.rocky.0.1        baseos   
systemd-libs.aarch64                   252-67.el9_8.4.rocky.0.1        baseos   
systemd-pam.aarch64                    252-67.el9_8.4.rocky.0.1        baseos   
systemd-rpm-macros.noarch              252-67.el9_8.4.rocky.0.1        baseos   
systemd-udev.aarch64                   252-67.el9_8.4.rocky.0.1        baseos   
tzdata.noarch                          2026b-1.el9_8                   baseos   
vim-common.aarch64                     2:8.2.2637-26.el9_8.6           appstream
vim-enhanced.aarch64                   2:8.2.2637-26.el9_8.6           appstream
vim-filesystem.noarch                  2:8.2.2637-26.el9_8.6           baseos   
vim-minimal.aarch64                    2:8.2.2637-26.el9_8.6           baseos   
webkit2gtk3.aarch64                    2.52.4-1.el9_8                  appstream
webkit2gtk3-jsc.aarch64                2.52.4-1.el9_8                  appstream
xorg-x11-server-Xorg.aarch64           1.20.11-34.el9_8.2              appstream
xorg-x11-server-Xwayland.aarch64       24.1.9-4.el9_8.2                appstream
xorg-x11-server-common.aarch64         1.20.11-34.el9_8.2              appstream
```
kernel.aarch64 <br>5.14.0-687.17.1.el9_8<br>
vs<br>
5.14.0-687.10.1.el9_8.0.1.aarch64 (from uname -r)

difference is .17 vs .10, which is kernel wanting a patch

core system components:<br>
selinux-policy<br>
openssl: https connection, verifies cert, encrypts<br>
systemd<br>
glibc<br>

cockpit and systemd have `.rocky.0.1` added to suffix, which makes it distinct from actual rhel


### down below are paid features on rhel not avail on rocky
```
[tobiko@localhost ~]$ dnf updateinfo list
Last metadata expiration check: 0:00:39 ago on Mon 06 Jul 2026 08:26:21 PM CDT.
```
rocky gives binaries

```
[tobiko@localhost ~]$ dnf updateinfo list --security
Last metadata expiration check: 0:01:00 ago on Mon 06 Jul 2026 08:26:21 PM CDT.
```
but rhel gives ops intelligence and support which is wrapped around those binaries<br>
this would usually output curated errata by the team at Red Hat

rhel also includes **kpatch** which allows reboot-free kernel patching 

rhel vs rocky - paying for rhel is like an insurance, having people ready at all time to support and provide accountability where uptime is a constant necessity


```
[tobiko@localhost ~]$ sudo dnf history
ID     | Command line              | Date and time    | Action(s)      | Altered
--------------------------------------------------------------------------------
     1 |                           | 2026-07-06 20:11 | Install        | 1182 EE
```
view every dnf command run ever

```
[tobiko@localhost ~]$ sudo dnf update tzdata
Last metadata expiration check: 0:02:58 ago on Mon 06 Jul 2026 09:14:26 PM CDT.
Dependencies resolved.
=======================================================================================
 Package           Architecture      Version                   Repository         Size
=======================================================================================
Upgrading:
 tzdata            noarch            2026b-1.el9_8             baseos            497 k

Transaction Summary
=======================================================================================
Upgrade  1 Package

Total download size: 497 k
Is this ok [y/N]: y
Downloading Packages:
tzdata-2026b-1.el9_8.noarch.rpm                        1.1 MB/s | 497 kB     00:00    
---------------------------------------------------------------------------------------
Total                                                  845 kB/s | 497 kB     00:00     
Rocky Linux 9 - BaseOS                                 1.7 MB/s | 1.7 kB     00:00    
Importing GPG key 0x350D275D:
 Userid     : "Rocky Enterprise Software Foundation - Release key 2022 <releng@rockylinux.org>"
 Fingerprint: 21CB 256A E16F C54C 6E65 2949 702D 426D 350D 275D
 From       : /etc/pki/rpm-gpg/RPM-GPG-KEY-Rocky-9
Is this ok [y/N]: y
Key imported successfully
Running transaction check
Transaction check succeeded.
Running transaction test
Transaction test succeeded.
Running transaction
  Preparing        :                                                               1/1 
  Upgrading        : tzdata-2026b-1.el9_8.noarch                                   1/2 
  Cleanup          : tzdata-2026a-1.el9.noarch                                     2/2 
  Verifying        : tzdata-2026b-1.el9_8.noarch                                   1/2 
  Verifying        : tzdata-2026a-1.el9.noarch                                     2/2 

Upgraded:
  tzdata-2026b-1.el9_8.noarch                                                          

Complete!
```
tzdata - a *updates* to version b<br>
tz = time zone database of entire world and daylight savings

Fingerprint: 21CB 256A E16F C54C 6E65 2949 702D 426D 350D 275D<br>
this is to make sure that this is a legitimate release, not maliciously modified

```
[tobiko@localhost ~]$ sudo dnf history
ID     | Command line                     | Date and time    | Action(s)      | Altered
---------------------------------------------------------------------------------------
     2 | update tzdata                    | 2026-07-06 21:17 | Upgrade        |    1  <
     1 |                                  | 2026-07-06 20:11 | Install        | 1182 >E
```
dnf history now shows tzdata was updated

```
[tobiko@localhost ~]$ sudo dnf history 2
ID     | Command line                     | Date and time    | Action(s)      | Altered
---------------------------------------------------------------------------------------
     2 | update tzdata                    | 2026-07-06 21:17 | Upgrade        |    1   
```
specifically check what happened with tzdata

```
[tobiko@localhost ~]$ sudo dnf history undo 2
Last metadata expiration check: 0:09:02 ago on Mon 06 Jul 2026 09:14:26 PM CDT.
Dependencies resolved.
=======================================================================================
 Package           Architecture      Version                   Repository         Size
=======================================================================================
Downgrading:
 tzdata            noarch            2026a-1.el9               baseos            496 k

Transaction Summary
=======================================================================================
Downgrade  1 Package

Total download size: 496 k
Is this ok [y/N]: y
Downloading Packages:
tzdata-2026a-1.el9.noarch.rpm                          772 kB/s | 496 kB     00:00    
---------------------------------------------------------------------------------------
Total                                                  566 kB/s | 496 kB     00:00     
Running transaction check
Transaction check succeeded.
Running transaction test
Transaction test succeeded.
Running transaction
  Preparing        :                                                               1/1 
  Downgrading      : tzdata-2026a-1.el9.noarch                                     1/2 
  Cleanup          : tzdata-2026b-1.el9_8.noarch                                   2/2 
  Verifying        : tzdata-2026a-1.el9.noarch                                     1/2 
  Verifying        : tzdata-2026b-1.el9_8.noarch                                   2/2 

Downgraded:
  tzdata-2026a-1.el9.noarch                                                            

Complete!
```
undo the update of tzdata, so version b downgrades to a

```
[tobiko@localhost ~]$ sudo dnf history
ID     | Command line                     | Date and time    | Action(s)      | Altered
---------------------------------------------------------------------------------------
     3 | history undo 2                   | 2026-07-06 21:23 | Downgrade      |    1   
     2 | update tzdata                    | 2026-07-06 21:17 | Upgrade        |    1  <
     1 |                                  | 2026-07-06 20:11 | Install        | 1182 >E
```
successful downgrade, and history will only append, showing every action - including downgrades or removal

```
[tobiko@localhost ~]$ dnf history info 2
Transaction ID : 2
Begin time     : Mon 06 Jul 2026 09:17:34 PM CDT
Begin rpmdb    : f43b4b5cedadfb33f2189c0394f8605725261fa2a3b07a8c1d10ef56c8d27581
End time       : Mon 06 Jul 2026 09:17:34 PM CDT (0 seconds)
End rpmdb      : 5c102a0d1149486e5d4825067c7edd7dabc16bb0a42fdde6fbd332880e608f47
User           :  <tobiko>
Return-Code    : Success
Releasever     : 9
Command Line   : update tzdata
Persistence    : Persist
Comment        : 
Packages Altered:
    Upgrade  tzdata-2026b-1.el9_8.noarch @baseos
    Upgraded tzdata-2026a-1.el9.noarch   @@System
```
info flag shows which user ended up running the command