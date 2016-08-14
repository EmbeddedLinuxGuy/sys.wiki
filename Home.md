# Naming USB devices

Create e.g. /etc/udev/rules.d/8-usbstick.rules
```
KERNEL=="sd*", ATTRS{serial}=="$SERIAL", ATTRS{idVendor}=="$VENDOR", ATTRS{idProduct}=="$PRODUCT" SYMLINK+="$SYMLINK%n"
```
```
$ lsusb -vv | grep -A 5 Vendor
--
  idVendor           0x0bc2 Seagate RSS LLC
  idProduct          0x2322 
  bcdDevice            0.00
  iManufacturer           2 
  iProduct                3 
  iSerial                 1 
--
VENDOR=0bc2
PRODUCT=2322
SYMLINK=seagate

# cat /sys/kernel/debug/usb/devices | grep -E "^([TSPD]:.*|)$" | grep -A 3 Seagate
S:  Manufacturer=Seagate
S:  Product=Expansion
S:  SerialNumber=NA83HA1J
--
SERIAL=NA83HA1J

$ udevadm trigger
```
Source: https://wiki.archlinux.org/index.php/Udev
```
# mkdir /mnt/v
# cat >> /etc/fstab
/dev/my_cool_drive0    /mnt/v  auto   user,rw,umask=000              0  0
```
# Naming SD card reader

lsblk

# Sharing files over S3
https://aur.archlinux.org/packages/rclone-bin/

# Xterm titles

VT100 Escape

function title () {}

# Making an xterm icon light up
Send Notification

# Managing Java Versions

```
archlinux-java status
# Available Java environments:
#  java-7-openjdk (default)
#  java-8-openjdk/jre
java_env_name=java-8-openjdk
archlinux-java set $java_env_name
```

# Emacs key bindings
The Meta key is bound to Alt (either left or right alt). Therefore M-right is Alt-right, not ESC (right arrow). This was experimentally determined.

As per this link, M- can always be accessed by C-x @ m     
which is bound to event-apply-meta-modifier.

http://emacs.stackexchange.com/a/3991

## Ergonomics
Avoid using the left pinky finger at all. This means eliminating
* TAB
* left Control

We should eliminate left shift as well, but this is not as bad, and too ingrained.

By contradistinction, on the left:
* left Fn -> ring finger
* flag -> middle finger
* left Alt -> index finger

On the right:
* right shift -> right pinky
* right Alt -> right index
* context menu -> right middle
* right Ctrl -> right ring

# Pacman

check if PKG is installed: pacman -Q pkg

# Table of Contents

Seems like this is not possible in Github Wiki? https://github.com/isaacs/github/issues/215
* Might be possible to use ASCIIdoc: http://asciidoctor.org/news/2014/02/04/github-asciidoctor-0.1.4-upgrade-5-things-to-know/#5-table-of-contents
```
 = Document Title
:toc:
:toc-placement: preamble
```
Same situation with Gitlab?
