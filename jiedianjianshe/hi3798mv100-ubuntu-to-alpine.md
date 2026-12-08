# hi3798mv100（海纳思盒子）Ubuntu 20.04 → Alpine Linux 迁移手册

> 适用机型：海纳思 hi3798mv100 电视盒子 NAS（Hi3798M V100，armv7l 4×Cortex-A7，eMMC 7.4GB）
> 实测环境：原厂 Ubuntu 20.04.6 LTS / 内核 `4.4.35_ecoo_81082668` → Alpine 3.25.0 ✅ 全流程验证通过
> 文档性质：实战记录 + 可执行手册。所有命令、数值、校验值均来自一次真实成功的迁移。

---

## 0. 先读这一节

### 0.1 这台机器的特殊性（决定了整个方案）

| 事实 | 影响 |
|---|---|
| SoC 不在 mainline Linux 支持列表 | **内核不能换**，必须沿用厂商 `4.4.35_ecoo_81082668`；只换 rootfs |
| 驱动全部编译进内核（`/lib/modules` 只有 5 个 .ko） | 新系统必须带上 `/lib/modules` 和 `/lib/firmware`，否则网卡/存储全无 |
| **磁盘没有 MBR/GPT 分区表**，分区由内核参数 `blkdevparts` 现场切 | "改分区" = 改启动参数，不是 fdisk（`fdisk -l` 会显示无分区表，这是正常的） |
| 启动参数存在 eMMC 的 p2 分区，是 U-Boot env 结构，**带 CRC32** | 写错 CRC 会被 U-Boot 判为无效，回落到默认环境，可能直接不启动 |
| **没有 RTC**（`hwclock -r` 报错） | 时间必须靠网络校时；关机时间靠 `swclock` 持久化 |
| DDR 1GB，但 `mem=1G mmz=ddr,0,0,256M` 划走 256M 给媒体池 | 系统只见 720MB 内存 |
| 远程写坏启动参数 = 必须拆机接 TTL 才能救 | 每一步都要"写后读回校验"，并且把镜像留存到本地电脑 |

### 0.2 给 AI 执行者的约定

1. 按本文顺序执行，**不要跳步**，每节的"验收"不通过就停下排查，不要继续往下做。
2. 所有写入类操作（`dd`、`mkfs`、`resize2fs`）执行后**必须读回并比对 md5**。
3. 不要凭记忆编造 `blkdevparts`、CRC、分区偏移，一律从设备当前状态读取后计算。
4. 涉及重启的操作，由人类执行；远程重启可能被安全策略拦截，也可能因启动参数错误而失联。
5. 任何一步出现"内核 4.4 不支持此特性"的提示，不要绕过，回到 §5 检查 ext4 特性集。

### 0.3 最终成果（实测值，供对照）

```
Alpine 3.25.0 / OpenRC 0.64.3 / OpenSSH 10.6p2 / Samba 4.23.10
内核 4.4.35_ecoo_81082668   根分区 487.9M 用 133M（含 AdGuard Home 34M 二进制）
内存 720M（空闲 ~620M）     zram swap 256M（lzo）
SSH 密钥免密 + root 密码     时间源 chronyd -q（开机 + 每小时 cron）
```

---

## 目录

- [0. 先读这一节](#0-先读这一节)
- [1. 原理：这台机器是怎么启动的](#1-原理这台机器是怎么启动的)
- [2. 目标布局与规划](#2-目标布局与规划)
- [3. 第 0 步：备份（不可跳过）](#3-第-0-步备份不可跳过)
- [4. 第 1 步：读懂并改写 p2（U-Boot env）](#4-第-1-步读懂并改写-p2u-boot-env)
- [5. 第 2 步：准备 Alpine rootfs](#5-第-2-步准备-alpine-rootfs)
- [6. 第 3 步：ext4 特性对齐（最容易失败的一步）](#6-第-3-步ext4-特性对齐最容易失败的一步)
- [7. 第 4 步：chroot 内配置](#7-第-4-步chroot-内配置)
- [8. 第 5 步：把 rootfs 复制进 p8](#8-第-5-步把-rootfs-复制进-p8)
- [9. 第 6 步：改启动参数并重启](#9-第-6-步改启动参数并重启)
- [10. 第 7 步（可选）：拆出数据分区 p10](#10-第-7-步可选拆出数据分区-p10)
- [11. 已知坑总表](#11-已知坑总表全部实测踩过)
- [12. 回退手册](#12-回退手册)
- [13-15. 附录：服务/共享/欢迎页](#13-附录-a可复用的-openrc-服务示例adguard-home)
- [16. 时间线速查](#16-时间线速查本次实测耗时)

---

## 1. 原理：这台机器是怎么启动的

```
上电
 └─ BootROM → U-Boot
      ├─ 读 p2（U-Boot env，前 4 字节是 CRC32，覆盖 byte[4:ENV_SIZE]）
      ├─ 取 env 里的 bootargs
      ├─ bootcmd: mmc read 0 0x1FFFFC0 0x7000 0xA000; bootm 0x1FFFFC0
      │            （从 p6/kernel 分区把内核搬到内存 0x1FFFFC0 再 bootm）
      └─ 内核启动，解析 bootargs 里的 blkdevparts，现场创建 /dev/mmcblk0p1..pN
           ↓
        内核追加 mem=1G mmz=ddr,0,0,256M vmalloc=500M（注意：这几个不在 env 里！）
           ↓
        mount root= 指定的分区 → /sbin/init → OpenRC
```

三个关键结论：

1. **换系统 = 换 rootfs + 改一行 `root=`**。内核、U-Boot、bootcmd 一律不动。
2. **分区表由 `blkdevparts` 定义**，格式 `mmcblk0:<size>(<name>),<size>(<name>),...`，尺寸单位是 1024 进制（K/M/G），最后一段写 `-` 表示"剩余全部"。
3. **`mem=1G mmz=... vmalloc=500M` 是内核/引导层追加的**，不在 env 的 bootargs 字符串里（`cat /proc/cmdline` 能看到 bootargs 后面接了这一串）。所以改分区**不会**破坏内存配置，但也**不要**试图写进 bootargs（会重复）。

### 1.1 原厂分区表（实测）

| 设备 | 偏移 | 大小 | 名称 | 用途 |
|---|---|---|---|---|
| p1 | 0 | 1M | boot | 引导 |
| p2 | 1M | 1M | bootargs | **U-Boot env（改启动参数就改这里）** |
| p3 | 2M | 4M | baseparam | 板级参数 |
| p4 | 6M | 4M | pqparam | 画质参数 |
| p5 | 10M | 4M | logo | 开机画面 |
| p6 | 14M | 20M | kernel | 内核 |
| p7 | 34M | 64M | busybox | 恢复/工具系统 |
| p8 | 98M | **512M** | backup | 原厂整机备份包所在分区 |
| p9 | 610M | 剩余 **6606M** | ubuntu | 原厂 Ubuntu 根文件系统 |

累计固定段 = 1+1+4+4+4+20+64+512 = **610 MB**，磁盘总量 **7216 MB**（`cat /sys/block/mmcblk0/size` ÷ 2048）。

---

## 2. 目标布局与规划

### 方案 A（最小改动，仅换系统）

只把 Alpine 装进 **p8（512M）**，p9 的原厂 Ubuntu 原封不动 → 随时改一个参数就能回退。
Alpine 实测只占 89M，512M 完全够系统本身使用（剩余约 360M）。

### 方案 B（推荐终态：系统 + 数据盘分离）

```
p8   512M   Alpine 系统（alpine-root）        用 ~133M
p9  2760M   原厂 Ubuntu（缩容后仍可启动）      用 1.4G，剩 939M
p10 3846M   数据盘 nas-data → /srv/share      共享盘
```

理由：系统盘小反而是优点（换系统/重装不动数据）；6.4G 给一个 89M 的系统是浪费，给数据才有意义。
**注意**：p9 缩容后 ext4 的缩容下限是 **619430 块（≈2420M）**（`64bit + metadata_csum` 决定的），所以不能缩到 2G 以下。

---

## 3. 第 0 步：备份（不可跳过）

在**原厂 Ubuntu 里**执行，全部拉到本地电脑存档：

```bash
# 1) 启动参数分区（1MB，回退的核心）
dd if=/dev/mmcblk0p2 of=/root/p2-original.bin bs=1024 count=1024
md5sum /root/p2-original.bin

# 2) 原厂整机备份包（p8 上的 backup-32.gz，约 284MB）——因为要占用 p8，必须先拿出来
BK=$(find / -xdev -name 'backup-32.gz' 2>/dev/null | head -1)
ls -lh "$BK" && md5sum "$BK"

# 3) 内核模块与固件
tar -czf /root/kernel-modules.tar.gz /lib/modules/$(uname -r)
tar -czf /root/firmware.tar.gz /lib/firmware

# 4) 系统配置
tar -czf /root/etc-config.tar.gz /etc
tar -czf /root/samba.tar.gz /etc/samba
tar -czf /root/adguard.tar.gz /opt/AdGuardHome        # 二进制 + 配置 + 数据库
```

把以上文件用 `scp` 拉到本地，并**逐一比对 md5**。

> 实测值参考：`backup-32.gz` = 283965843 字节，md5 `ebbd4de5a67da77ef3337dee6bc4405a`。

**验收**：本地至少有 `p2-original.bin`（1MB，md5 与设备一致）、`backup-32.gz`、`kernel-modules.tar.gz`、`etc-config.tar.gz`。

---

## 4. 第 1 步：读懂并改写 p2（U-Boot env）

### 4.1 结构

```
偏移 0x0000  4 字节  CRC32（小端），覆盖 [4, ENV_SIZE)
偏移 0x0004  环境区   "key=value\0key=value\0...\0\0"  + 零填充到 ENV_SIZE
```

`ENV_SIZE` 不一定是 64KB，**必须实测**（本文机器是 `0x10000`）。

### 4.2 探测 ENV_SIZE + 解析（本地 Python 3）

```python
# probe_env.py —— 先确认 ENV_SIZE，再打印全部键
import struct, zlib

buf = open("p2.bin", "rb").read()
stored = struct.unpack("<I", buf[:4])[0]

env_size = None
for size in (0x10000, 0x20000, 0x40000, 0x80000, 0x100000):
    if zlib.crc32(buf[4:size]) & 0xFFFFFFFF == stored:
        env_size = size
        print("ENV_SIZE = 0x%X，CRC 校验通过 (0x%08X)" % (size, stored))
        break
assert env_size, "没有任何候选尺寸通过 CRC —— 说明不是标准 U-Boot env，停止"

data = buf[4:env_size]
end = data.find(b"\x00\x00")
for e in data[:end].split(b"\x00"):
    if b"=" in e:
        k, v = e.split(b"=", 1)
        print(k.decode(), "=", v.decode())
```

**实测输出（关键几项）**：

```
ENV_SIZE = 0x10000
bootcmd  = mmc read 0 0x1FFFFC0 0x7000 0xA000;bootm 0x1FFFFC0
bootargs = model=mv100 console=ttyAMA0,115200 root=/dev/mmcblk0p9 rootfstype=ext4 rootwait blkdevparts=mmcblk0:1M(boot),1M(bootargs),4M(baseparam),4M(pqparam),4M(logo),20M(kernel),64M(busybox),512M(backup),-(ubuntu)
bootargs_1G = mem=1G mmz=ddr,0,0,256M vmalloc=500M      # 注意：这是备用变量，未参与启动
```

### 4.3 改写并重算 CRC（本地 Python 3）

```python
# mk_p2.py —— 把 bootargs 里的片段替换掉，重算 CRC，回读自检
import struct, zlib

SRC, DST = "p2.bin", "p2-new.bin"
ENV_SIZE = 0x10000
OLDS, NEWS = "-(ubuntu)", "-(data)"          # 示例：末端拆数据分区
# 仅换系统时用：("root=/dev/mmcblk0p9", "root=/dev/mmcblk0p8")

buf = bytearray(open(SRC, "rb").read())
data = bytes(buf[4:ENV_SIZE])
end = data.find(b"\x00\x00")
entries = [e for e in data[:end].split(b"\x00") if e]

keys = {e.split(b"=",1)[0].decode(): e.split(b"=",1)[1].decode() for e in entries}
new_ba = keys["bootargs"].replace(OLDS, NEWS)
print("OLD:", keys["bootargs"])
print("NEW:", new_ba)
assert new_ba != keys["bootargs"], "替换没生效，检查 OLDS"

out_entries = []
for e in entries:
    out_entries.append(b"bootargs=" + new_ba.encode() if e.startswith(b"bootargs=") else e)

new_env = b"\x00".join(out_entries) + b"\x00"
new_data = new_env + b"\x00" * (ENV_SIZE - 4 - len(new_env))
crc = zlib.crc32(new_data) & 0xFFFFFFFF
out = bytearray(struct.pack("<I", crc) + new_data + bytes(buf[ENV_SIZE:]))

# 回读自检：模拟 U-Boot
assert zlib.crc32(bytes(out[4:ENV_SIZE])) & 0xFFFFFFFF == crc
d2 = bytes(out[4:ENV_SIZE]); e2 = d2[:d2.find(b"\x00\x00")]
kb = {}
for x in e2.split(b"\x00"):
    if b"=" in x:
        k, v = x.split(b"=",1); kb[k.decode()] = v.decode()
assert kb["bootargs"] == new_ba
for k, v in keys.items():                        # 其余键必须一字不差
    if k != "bootargs": assert kb[k] == v, k

print("新 CRC = 0x%08X，其余 %d 个键完整" % (crc, len(keys)-1))
open(DST, "wb").write(bytes(out))
```

### 4.4 写入 p2 并校验

```bash
# 上传后
dd if=/root/p2-new.bin of=/dev/mmcblk0p2 bs=1024 count=1024 conv=fsync
sync
dd if=/dev/mmcblk0p2 of=/root/p2-verify.bin bs=1024 count=1024
md5sum /root/p2-new.bin /root/p2-verify.bin      # 必须完全一致
```

**验收**：两个 md5 相同；Python 侧自检通过；本地电脑另存一份 `p2-new.bin`。

> 实测：换系统版 CRC `0xb04b63b3` / md5 `b81da9ef5ce63fe4bd5b39935bd944f4`；
> 含数据分区版 CRC `0x8b2a19b6` / md5 `d4befb9330b87781d1911cf4047628c6`。

---

## 5. 第 2 步：准备 Alpine rootfs

### 5.1 选镜像源（实测关键）

官方 CDN 约 19KB/s，**不要用**。清华镜像实测 644KB/s：

```bash
cd /tmp
wget https://mirrors.tuna.tsinghua.edu.cn/alpine/v3.25/releases/armv7/alpine-minirootfs-3.25.0-armv7.tar.gz
mkdir -p /alpine
tar -xzf alpine-minirootfs-3.25.0-armv7.tar.gz -C /alpine
```

> 注意：不要解压到将来要被覆盖的 p8 上；用**当前运行中系统的某个目录**（例：`/alpine`），最后再整体复制过去。

### 5.2 配置 apk 源

```bash
cat > /alpine/etc/apk/repositories <<'EOF'
https://mirrors.tuna.tsinghua.edu.cn/alpine/v3.25/main
https://mirrors.tuna.tsinghua.edu.cn/alpine/v3.25/community
EOF
cp /etc/resolv.conf /alpine/etc/resolv.conf
```

> 坑：清华源可能缺包（实测 `libseccomp` 返回 404）。**备用源**：
> `https://mirrors.aliyun.com/alpine/v3.25/main` 与 `.../community`，
> 缺包时临时追加到 repositories 再 `apk add` 即可。

### 5.3 带内核模块与固件

```bash
cp -a /lib/modules/4.4.35_ecoo_81082668 /alpine/lib/modules/   # 目录名按 uname -r 实际值
cp -a /lib/firmware /alpine/lib/
```

### 5.4 chroot 内装包

```bash
mount --bind /dev  /alpine/dev
mount --bind /proc /alpine/proc
mount --bind /sys  /alpine/sys
chroot /alpine /bin/sh
```

```sh
apk update
apk add --no-cache \
  openrc alpine-conf openssh openssh-server openssh-keygen \
  openssh-client-default openssh-sftp-server \
  e2fsprogs util-linux curl ca-certificates tzdata chrony \
  nano htop procps shadow samba samba-client zram-init \
  smartmontools usbutils pciutils iproute2 logrotate \
  dosfstools ntfs-3g fuse
```

> 坑①：`openssh-client-keygen` **这个包不存在**，会整批安装失败。用 `openssh-keygen`。
> 坑②：`cronie` 单独装（见 §7.5），busybox 自带 crond 在这台机器上起不住。
> 实测装机结果：chroot 内首轮 **172 个包 / 68.7 MiB**；加上后补的 `cronie` 等，最终 **176 个包**。

**验收**：`ls /alpine/sbin/init` 存在；`ls /alpine/usr/bin/ssh` 存在；`du -sh /alpine` ≈ 89M。

---

## 6. 第 3 步：ext4 特性对齐（最容易失败的一步）

**问题**：新版 `e2fsprogs` 默认会开启 `orphan_file`、`metadata_csum_seed`、`large_dir` 等特性，**4.4 内核不认，会拒绝挂载**，表现为内核 panic 或 "unknown filesystem"。

**做法**：先用旧内核能挂载的文件系统（就是原厂 p9）反查特性集，然后**用完全相同的列表**建新文件系统。

```bash
# 读出原厂根分区的特性（这就是 4.4 内核验证过能挂的列表）
tune2fs -l /dev/mmcblk0p9 | grep 'Filesystem features'
```

实测结果：

```
has_journal ext_attr resize_inode dir_index filetype extent 64bit
flex_bg sparse_super large_file huge_file dir_nlink extra_isize metadata_csum
```

```bash
mkfs.ext4 -F -L alpine-root -b 4096 -I 256 -O \
  has_journal,ext_attr,resize_inode,dir_index,filetype,extent,64bit,flex_bg,sparse_super,large_file,huge_file,dir_nlink,extra_isize,metadata_csum \
  /dev/mmcblk0p8
```

**绝对不要省略 `-O`**，也**不要**加 `-O ^metadata_csum` 之类的"简化"，就照抄上面这行。

**验收**：`dumpe2fs -h /dev/mmcblk0p8 | grep features` 与 p9 的列表完全一致。

---

## 7. 第 4 步：chroot 内配置

进入 `chroot /alpine /bin/sh` 后逐项执行。

### 7.1 基础

```sh
echo nas > /etc/hostname
cat > /etc/hosts <<'EOF'
127.0.0.1   localhost localhost.localdomain
::1         localhost localhost.localdomain
192.168.10.201  nas
EOF

ln -sf /usr/share/zoneinfo/Asia/Shanghai /etc/localtime
echo Asia/Shanghai > /etc/timezone

echo 'root:你的密码' | chpasswd
```

### 7.2 fstab（方案 A）

```
/dev/mmcblk0p8  /        ext4    defaults,noatime,errors=remount-ro  0 1
proc            /proc    proc    defaults                            0 0
sysfs           /sys     sysfs   defaults                            0 0
tmpfs           /tmp     tmpfs   defaults,nosuid,nodev,size=64M      0 0
```

> 坑：**不要**在 fstab 里加 `devtmpfs /dev` 那一行——会和 OpenRC 的 `devfs` 服务冲突。`/dev` 由内核 devtmpfs + `devfs` 服务负责。
> 第 5 字段 `0 1` 里的 `1` 很关键：让 `fsck` 在启动时检查根分区（`root` 服务 `need fsck`）。

### 7.3 网络 + 串口控制台

```sh
cat > /etc/network/interfaces <<'EOF'
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet dhcp
hostname nas
EOF

# 保留串口登录（万一同城失联，TTL 能进）
echo 'ttyAMA0::respawn:/sbin/getty -L ttyAMA0 115200 vt100' >> /etc/inittab
```

### 7.4 SSH

```sh
sed -i 's/^#*PermitRootLogin.*/PermitRootLogin yes/'   /etc/ssh/sshd_config
sed -i 's/^#*PasswordAuthentication.*/PasswordAuthentication yes/' /etc/ssh/sshd_config
ssh-keygen -A                                    # 生成主机密钥（否则 sshd 起不来）
mkdir -p /root/.ssh && chmod 700 /root/.ssh
# 把公钥写入 /root/.ssh/authorized_keys，然后
chmod 600 /root/.ssh/authorized_keys
```

> 坑：Windows 上 `ssh-keygen -N '""'` 在 PowerShell 里会把引号当密码，导致私钥被加密、登录失败。用 OpenSSH 格式的**空密码**密钥（`ssh-keygen -N "" -t ed25519 -f key`，在 bash 里执行），或用 Python `cryptography` 直接生成未加密私钥。

### 7.5 服务与运行级别（**最重要的一段**）

```sh
# sysinit 必须有 devfs，否则 /dev/pts 不会挂载 → SSH 交互登录、sftp、nano 全部报 openpty 错误
rc-update add devfs    sysinit
# 无 RTC 的机器
rc-update add swclock  boot
rc-update add networking boot
rc-update add sshd     default
rc-update add local    default
rc-update add samba    default
rc-update add cronie   default          # 见下方说明
```

最终实测运行级别：

```
sysinit : devfs
boot    : networking  swclock
default : cronie  local  samba  sshd  (adguardhome)
```

### 7.6 `/etc/local.d/*.start` 脚本（绕坑用）

`local` 服务会在 `default` 阶段执行 `/etc/local.d/*.start`。本机需要的四个：

**zram.start**
```sh
#!/bin/sh
# zram 已编译进内核，openrc 的 unload 步骤会失败，故自行创建 swap
if ! grep -q zram0 /proc/swaps 2>/dev/null; then
    if [ "$(cat /sys/block/zram0/disksize 2>/dev/null || echo 0)" = "0" ]; then
        /usr/sbin/zram-init -t swap -a lzo -- 256
    else
        /sbin/swapon /dev/zram0 2>/dev/null
    fi
fi
```

**time.start**
```sh
#!/bin/sh
# 本机无可用 RTC。chrony 守护模式在此内核上会异常退出，
# 但 chronyd -q（单次步进后退出）工作正常，配合 cron 定期校时。
/usr/sbin/chronyd -q -f /etc/chrony/chrony.conf 2>/dev/null
```

**cron 定时校时**（cronie 的 crontab，`/var/spool/cron/crontabs/root`，权限 600）
```
17 * * * * /usr/sbin/chronyd -q -f /etc/chrony/chrony.conf >/dev/null 2>&1
```

**syslog.start**
```sh
#!/bin/sh
/sbin/syslogd -O /var/log/messages -s 512
```

**netfallback.start**（可选但强烈建议：DHCP 失败时自锁 IP，避免盒子失联）
```sh
#!/bin/sh
# 保底：若 30 秒后 eth0 仍无 IPv4 地址，则用静态地址顶上
(
  sleep 30
  if ! ip -4 addr show dev eth0 2>/dev/null | grep -q 'inet '; then
    ip addr add 192.168.10.201/24 dev eth0
    ip link set eth0 up
    ip route add default via 192.168.10.1 2>/dev/null
    echo "nameserver 223.5.5.5" > /etc/resolv.conf
    echo "nameserver 119.29.29.29" >> /etc/resolv.conf
    rc-service sshd restart
    logger -t netfallback "applied static fallback 192.168.10.201/24"
  fi
) &
```

### 7.7 清理并退出

```sh
rc-update show            # 自查一遍
exit                      # 退出 chroot
umount /alpine/dev /alpine/proc /alpine/sys
```

---

## 8. 第 5 步：把 rootfs 复制进 p8

宿主机通常没有 `rsync`，用 tar 管道：

```bash
mkdir -p /mnt/new
mount /dev/mmcblk0p8 /mnt/new
cd /alpine
tar -cf - --numeric-owner \
    --exclude=./proc --exclude=./sys --exclude=./dev --exclude=./tmp \
    . | tar -xf - -p --numeric-owner -C /mnt/new
sync
```

**校验**：

```bash
# 文件清单比对（应只差 mkfs 自建的 lost+found）
diff <(cd /alpine && find . | sort) <(cd /mnt/new && find . -path ./lost+found -prune -o -print | sort) | head

# 文件系统自检
umount /mnt/new
e2fsck -f -y /dev/mmcblk0p8 | tail -3        # 必须是 clean
```

> 坑：写一个"逐项检查关键路径是否存在"的脚本时，`[ -e /mnt/new/sbin/init ]` 对**指向 chroot 内绝对路径的符号链接**会误报不存在。改用 `readlink` 或直接在 chroot 里判断。

---

## 9. 第 6 步：改启动参数并重启

用 §4.3 的脚本把 `root=/dev/mmcblk0p9` 改成 `root=/dev/mmcblk0p8`（可选追加 `console=tty0`）。
其余字符**一个都不要动**（尤其 `blkdevparts`、`model`、`console=ttyAMA0,115200`）。

```bash
dd if=/root/p2-new.bin of=/dev/mmcblk0p2 bs=1024 count=1024 conv=fsync && sync
dd if=/dev/mmcblk0p2 of=/root/p2-verify.bin bs=1024 count=1024
md5sum /root/p2-new.bin /root/p2-verify.bin     # 必须一致
```

然后**由人**执行重启（断电重启也可以，但建议干净重启：先 `sync`）。

> 首次启动必然出现 `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED` —— 这是新系统换了主机密钥，属正常现象：
> `ssh-keygen -R 192.168.10.201` 后重新连接。

### 9.1 首次启动验收清单

```bash
cat /etc/alpine-release            # 3.25.0
uname -r                           # 4.4.35_ecoo_81082668
hostname                           # nas
ip -4 addr show eth0 | grep inet   # 拿到 IPv4
ip route | head -2                 # 有 default via
df -h /                            # 根分区 ≈488M
free -m                            # 720M，空闲 >600M
cat /proc/swaps                    # /dev/zram0 256M
rc-status default                  # sshd/local/samba/cronie 全部 started
mount | grep /dev/pts              # 必须有（没有就说明 devfs 没启用，见 §7.5）
date                               # 时间正确
```

**任何一项不达标，先排查再继续**，尤其 `/dev/pts` 和时间。

---

## 10. 第 7 步（可选）：拆出数据分区 p10

前提：p9 上的原厂系统要保留且可启动。

### 10.1 先给 p9 缩容（p9 未挂载状态下）

```bash
mount | grep mmcblk0p9          # 必须无输出
e2fsck -f -y /dev/mmcblk0p9
resize2fs /dev/mmcblk0p9 2600M  # 不要低于 619430 块（≈2420M）
dumpe2fs -h /dev/mmcblk0p9 | grep -E 'Block count|Free blocks'
e2fsck -f -y /dev/mmcblk0p9
```

> 实测：缩到 `2400M` 会报 `New size smaller than minimum (619430)`。
> 缩到 `2600M` = 665600 块，用 387941 块（1.48G），剩 1.06G。
> 缩容期间不要断电——这是整个流程里最怕中断的一步。

### 10.2 改 blkdevparts 加数据分区

把末端 `-(ubuntu)` 改成 `2760M(ubuntu),-(data)`：

| 段 | 计算 |
|---|---|
| 固定段合计 | 610 MB |
| p9 新尺寸 | 2760 MB（文件系统 2600M，留 160M 余量） |
| p10 起点 | (610 + 2760) × 1048576 = **3533701120** 字节 |
| p10 大小 | 7216 − 3370 = 3846 MB = **4032823296** 字节 |

### 10.3 重启前先把 p10 格式化好（避免重启后裸分区）

分区设备还没出现，用 loop 设备按偏移直接格式化：

```bash
OFF=3533701120
SIZE=4032823296
losetup -o $OFF --sizelimit $SIZE /dev/loop0 /dev/mmcblk0
mkfs.ext4 -F -L nas-data -b 4096 -I 256 -O \
  has_journal,ext_attr,resize_inode,dir_index,filetype,extent,64bit,flex_bg,sparse_super,large_file,huge_file,dir_nlink,extra_isize,metadata_csum \
  /dev/loop0
dumpe2fs -h /dev/loop0 | grep -E 'Block count|Filesystem UUID'
losetup -d /dev/loop0
```

记下 UUID，写进 fstab（**必须带 `nofail`**，否则盘有问题会卡启动）：

```
UUID=<上一步的UUID>  /srv/share  ext4  defaults,noatime,nofail  0 2
```

把 `/srv/share` 原有内容临时挪到 `/root/share-old/`（新分区挂上会遮住原目录），重启后复制回去。

---

## 11. 已知坑总表（全部实测踩过）

| # | 现象 | 根因 | 处理 |
|---|---|---|---|
| 1 | 新系统起不来 / 内核报 unknown filesystem | 新版 mkfs 默认开了 4.4 不认的特性 | §6：照抄原分区的 `-O` 列表 |
| 2 | SSH 能连上但 `ssh -t` 报 `openpty: No such file or directory`，sftp/nano 坏 | sysinit 运行级别为空，`devfs` 没启用，`/dev/pts` 未挂 | `rc-update add devfs sysinit` |
| 3 | 系统时间是 1970，`ntpd -q` 怎么都不生效 | busybox ntpd 对 >1000 秒偏移直接丢弃 | 改用 `chronyd -q`（单次步进后退出） |
| 4 | 时间莫名跳回几天前 | `swclock` 的关机时间文件缺失，拿别的文件 mtime 兜底 | 确认 `/var/lib/misc/openrc-shutdowntime` 存在且 mtime 正确（干净关机自动写入），或 `rc-service swclock stop/start` 触发一次 |
| 5 | `chronyd` 后台运行约 7 秒消失、留下僵尸 pid | 该内核上守护模式异常（SIGALRM） | 只做 `-q` 单次校时 + cron 每小时 |
| 6 | zram 服务 `[crashed]`，无法 start/stop | 内核只编入 `lzo`（无 lz4）；zram 内建导致 `modprobe -r` 失败 | 算法用 lzo；改用 `/etc/local.d/zram.start` 创建 |
| 7 | 定时任务从不执行 | busybox crond 在此环境起不住 | `apk add cronie`，服务名是 **`cronie`** 不是 `crond`；crontab 在 `/var/spool/cron/crontabs/root` |
| 8 | `apk add` 整批失败 | 包含不存在的包名 `openssh-client-keygen` | 改为 `openssh-keygen` |
| 9 | `apk add libseccomp` 404 | 清华源缺包 | 临时切阿里云源 |
| 10 | `resize2fs` 报 `smaller than minimum (619430)` | `64bit + metadata_csum` 的缩容下限 | 最小约 2420M，取 2600M |
| 11 | `fstab` 里加 devtmpfs 行后启动异常 | 与 `devfs` 服务职责冲突 | 删掉那行，`/dev` 交给 devfs |
| 12 | 判断文件存在误报 | `[ -e ]` 对指向 chroot 绝对路径的链接返回假 | 用 `readlink`/chroot 内判断 |
| 13 | 提示 `Service 'hwdrivers' needs non existent service 'dev'` | 未安装 mdev/udev 提供者 | 无害，可忽略；本机驱动全部内建 |
| 14 | 输错 `ssh nas "reboot"` 报 `Could not resolve hostname nas` | `Host nas` 别名只存在于本地 SSH 配置，不在盒子里 | 在盒子内用 `reboot` |

---

## 12. 回退手册

**回到原厂 Ubuntu**（p9 只要没被格式化就一定能起）：

```bash
dd if=/root/backup/p2-original.bin of=/dev/mmcblk0p2 bs=1024 count=1024 conv=fsync
sync && reboot
```

`p2-original.bin` 里的 `blkdevparts` 是 `-(ubuntu)`，即 p9 占满剩余空间。若此前已把 p9 缩容到 2.6G，回退后 Ubuntu 仍可启动（文件系统比分区小是合法的），只是 p10 会消失（数据不丢，写回含 p10 的参数即恢复）。

**若启动参数写坏导致完全不启动**：只能物理介入——接 TTL 串口（115200）在 U-Boot 里 `setenv` 修复，或用 HiTool + 原厂固件重刷。所以务必：写入前后各算一次 CRC、读回比对 md5、镜像存本地一份。

---

## 13. 附录 A：可复用的 openrc 服务示例（AdGuard Home）

```sh
cat > /etc/init.d/adguardhome <<'EOF'
#!/sbin/openrc-run

name="AdGuard Home"
description="DNS filtering server"

command="/opt/AdGuardHome/AdGuardHome"
command_args="--no-check-update -c /opt/AdGuardHome/AdGuardHome.yaml -w /opt/AdGuardHome"
command_background=true
pidfile="/run/${RC_SVCNAME}.pid"
output_log="/var/log/adguardhome.log"
error_log="/var/log/adguardhome.err"

depend() {
	need net
	after firewall
}
EOF
chmod +x /etc/init.d/adguardhome
rc-update add adguardhome default
rc-service adguardhome start

# 验证
nslookup www.baidu.com 127.0.0.1
```

> 这台机器的 AdGuard 是 34M 的静态 arm 二进制，直接从原系统 `/opt/AdGuardHome` 整目录拷过来即可，无需重新下载。
> openrc 的 `command_background=true` + `pidfile` 是让前台程序后台化的关键，缺了会显示 started 但进程立刻退出。

---

## 14. 附录 B：Samba 最小可用配置

```ini
[global]
   workgroup = WORKGROUP
   server string = hi3798mv100 NAS
   netbios name = NAS
   server role = standalone server
   security = user
   map to guest = bad user
   guest account = root
   log file = /var/log/samba/log.%m
   logging = file
   server min protocol = SMB2
   client min protocol = SMB2
   unix charset = UTF-8
   load printers = no
   printing = bsd
   printcap name = /dev/null
   disable spoolss = yes
   wide links = no

[share]
   comment = hi3798 共享目录
   path = /srv/share
   browseable = yes
   read only = no
   writable = yes
   guest ok = yes
   force user = root
   force group = root
   create mask = 0666
   directory mask = 0777
```

验证：

```bash
testparm -s
rc-service samba start
smbclient -L localhost -N
smbclient //localhost/share -N -c 'ls'
```

---

## 15. 附录 C：SSH 登录欢迎页（`/etc/motd`）

由 openssh 的 `PrintMotd`（默认 yes）在**交互式登录**时打印，`ssh host "cmd"` 不会打印，不污染脚本输出。

```
================================================================
  hi3798mv100 NAS  ·  Alpine Linux 3.25  ·  [ p8 / 512M ]
================================================================

  系统切换    执行后需 reboot（约 40 秒）

    /root/boot-ubuntu.sh     切回原厂 Ubuntu   (p9, 2.7G)
    /root/boot-alpine.sh     切回 Alpine + 数据盘   (p8 + p10)

  注意  切到 Ubuntu 时数据分区 p10 会暂时不可见，文件不会丢失；
        切回 Alpine 后自动恢复。

----------------------------------------------------------------
    数据盘    /srv/share                (p10, 3.8G)
    SMB       \\192.168.10.201\share
    AdGuard   http://192.168.10.201:3000
    DNS       192.168.10.201
    备份      /root/backup/             日志 /var/log/messages
    校时      chronyd -q (cron 每小时)  交换 zram 256M
----------------------------------------------------------------
```

---

## 16. 时间线速查（本次实测耗时）

| 阶段 | 说明 |
|---|---|
| 备份 | 拉 284M 原厂包 + 全套配置，约 10 分钟（受网速限制） |
| 建 rootfs + 装包 | 172 包 / 68.7MiB，约 15 分钟 |
| 配置 + chroot 自检 | 约 20 分钟 |
| mkfs + tar 复制 + e2fsck | 约 5 分钟 |
| 改 p2 + 校验 + 重启 | 约 3 分钟 |
| 首次启动排障（时间/PTY/zram/cron） | 约 40 分钟（踩完上面 14 个坑） |
| 可选：缩 p9 + 加 p10 | 约 20 分钟 |

---

## 17. 参考

- 海纳思固件与文档：`https://ecoo.top/download/`
- 同款 SoC 的 Debian 13 armhf 纯 rootfs（同内核，可直接借鉴分区/启动做法）：`https://bbs.histb.com/d/4769`
- Alpine 3.23 镜像帖（仅百度网盘）：`https://bbs.histb.com/d/3789`
- TTL / HiTool 刷机教程：`https://bbs.histb.com/d/613`
- 内核升级说明：`https://www.ecoo.top/docs/nas-skill/kernel/`
- Alpine minirootfs 清华镜像：`https://mirrors.tuna.tsinghua.edu.cn/alpine/v3.25/releases/armv7/`

---

**免责声明**：改启动参数属于高风险操作，写错可能导致设备无法启动、需要拆机接 TTL 才能恢复。请务必完成 §3 的全部备份并保存到另一台设备上再动手。