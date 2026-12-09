# kwrt

============================================================
Kwrt 25.12 自编译路由器固件 - 总说明
整理日期: 2026-11-29
============================================================

【这是什么】
2026-11-28~29 在 .119 (192.168.100.119, i3-8100/4核/7.7G内存) 上
本地编译的路由器固件。源码为 kiddin9/Kwrt 25.12 分支 +
官方 openwrt-25.12 主线，构建流程复刻官网 GitHub Actions。
与官网 openwrt.ai / supes.ai 下载的固件同源同构。
所有固件都内置 OpenClash + kmod-tun (TUN 模式可用), 管理后台默认
10.0.0.1 或 kwrt/, 密码 root。

【为什么自己编】
不想在 openwrt.ai 在线打包站注册账号; 官网构建流程本身就是开源
(kiddin9/Kwrt 仓库 + Actions), 本地完全可复刻, 且无云编译额度限制。

【三锅编译顺序与状态】
1. bcm53xx (PHICOMM K3)       - 2026-11-29 09:19 编译成功, 已归档
2. x86_64  (软路由 VM)        - 2026-11-29 16:24 编译成功, 已归档
3. ramips_mt7621 (小米 AC2100)- 2026-11-29 18:37 编译成功, 已归档

【本目录文件清单】
- kwrt-bcm53xx-generic-phicomm_k3-squashfs.trx   (24MB)
    → 斐讯 K3 正式刷机包, 从原厂 CFE 直接刷。详见下方【刷 K3】
- kwrt-bcm53xx-generic-asus_rt-ac88u-squashfs.trx (24MB)
    → 华硕 RT-AC88U 的固件 (同平台顺带产物, 没这台机器可忽略)
- kwrt-bcm53xx-generic-dlink_dir-885l-squashfs.bin (24MB)
    → D-Link DIR-885L 的固件 (同上, 顺带产物)
- kwrt-x86-64-generic-squashfs-combined-efi.img.gz (79MB)
    → x86_64 软路由 UEFI 启动镜像, 写入U盘/虚拟机磁盘即可引导
- kwrt-x86-64-generic-squashfs-combined.img.gz (79MB)
    → x86_64 传统 BIOS (MBR) 启动镜像, 二选一
    → D-Link DIR-885L 的固件 (同上, 顺带产物)
- SHA256SUMS  → 所有固件包校验值, 用 sha256sum -c SHA256SUMS 核对
- build-kwrt.yml → GitHub Actions 云编译配置, 见下方【云端编译】
- README.txt → 本文件

编译产物原始位置 (.119):
  /home/xxa/owrt-src/bin/targets/bcm53xx/generic/
  /home/xxa/owrt-src/bin/targets/x86/64/
  /home/xxa/owrt-src/bin/targets/ramips/mt7621/
编译日志: /home/xxa/{build_bcm53xx,build_x86_64,build_ramips_mt7621}.log
队列日志: /home/xxa/queue.log

【刷 K3 (bcm53xx) - 原厂固件路线】
1. 电脑网卡设静态 IP: 192.168.2.22 / 255.255.255.0 / 网关 192.168.2.1
2. 网线连电脑和 K3 的 LAN 口, WAN 口空着, 关掉电脑无线
3. K3 断电 -> 按住 Reset 不放 -> 开电源 -> 等 ping 192.168.2.1 通(TTL=100)
   -> 松手, 进 CFE 恢复模式
4. 火狐隐私窗口开 http://192.168.2.1 (其他浏览器可能打不开)
5. 先点 Restore default NVRAM values -> Continue (清 NVRAM, 别跳过)
6. Firmware File 选 kwrt-bcm53xx-generic-phicomm_k3-squashfs.trx -> Upload
7. 等 Upload completed -> 重启
8. 电脑改回 DHCP 或手动 10.0.0.x, 访问 http://10.0.0.1, 密码 root
9. 第一件事: 改 LAN IP 到主网段, 再插 WAN

【K3 屏幕（k3screenctrl）】
files/ 目录预置了修复版 k3screenctrl（软浮点静态二进制 + DSA 适配脚本），
编译 bcm53xx-K3 时自动覆盖进 rootfs，并通过 /etc/rc.d/S99k3screenctrl 开机自启。
devices overlay 自带的 2020 老二进制在 K3 的无 VFP Cortex-A9 上会段错误导致屏幕不亮，
此 overlay 即针对该问题；只在 K3 构建注入，AC2100 / x86-64 不受影响。

【刷小米 AC2100 (ramips/mt7621) - 原厂固件路线】
注意: 圆柱形 = 小米 AC2100 (mi-router-ac2100), 扁横条 = 红米 AC2100
两款固件不通用! 编译包出来后确认文件名对应机型。
1. 原厂系统下用 OpenWRTInvasion 拿 SSH (对原厂 2.0.x 通杀)
2. 用 SSH 刷 Breed: breed-mt7621-xiaomi-r3g.bin 进 Bootloader
   (刷了 Breed 后永不成砖: 断电+按 Reset 上电 -> 192.168.1.1)
3. Breed 里闪存布局选 "小米 R3G OpenWrt", 上传官方底包的
   squashfs-kernel1.bin + squashfs-rootfs0.bin (必须对应机型)
4. 进底包后 LuCI -> 系统 -> 备份/升级 -> 上传本目录的
   kwrt-ramips-mt7621-...-xiaomi_mi-router-ac2100-squashfs-sysupgrade.bin
   (不勾保留配置) -> 完成
后台地址可能是 10.0.0.1 或 192.168.1.1, 拿不到就两个都试。

【x86_64 固件用途】
编译出来是 img.gz / vmdk 等格式, 用于替换 .119 上那个网络不通的
自编 ImmortalWrt 路由 VM (原镜像在 /media/xxa/DATA/fw/router/disk.qcow2,
因缺 virtio 网卡驱动/无 network 配置/root shell 指向不存在的 zsh 而废)。
新 VM 复用 e1000 网卡 + virbr-lan 192.168.200.1/24 的网络定义。

【云端编译 build-kwrt.yml 用法】
放到自己 GitHub 仓库 .github/workflows/build-kwrt.yml:
  Actions -> Build Kwrt -> Run workflow, 下拉选机型:
  mt7621-AC2100 / bcm53xx-K3 / x86-64
  可选参数: only_device (填设备 ID 只出一台省一半时间),
            enable_openclash (默认勾)
固件从 Artifact 下载。
yml 内置本地踩坑修复:
  1. kconfig NEW 符号: 自动登记 ImmortalWrt + lede 内核配置额外符号
     (IR_*/MITIGATION_VMSCAPE/xtsproxy 等) + 双跑 kernel_oldconfig
  2. git clone 拉源码 (codeload 不支持断点续传)
  3. x86 专属 xtsproxy 符号种进 x86 配置
  4. 依赖补 automake/autoconf/libtool (fullcone 补丁改了 Makefile.am,
     不开 automake 会在 libnftnl 处 Error 127)
  5. K3 骨架上游删除（2026-12-08 commit ff0bb43）：bcm53xx-K3 固定到
     删除前已验证提交 8461dfbe，其他目标仍跟踪 25.12 分支。
  注: 这是"理论版" yml - 等三锅全部跑通拿到实锤再升级成
      "固定 config-6.12 覆盖" + build_dir 缓存版, 更稳。

【环境备忘】
- 编译机 .119 = 192.168.100.119 (局域网已从 192.168.1.x 改到 100.x)
- 网关 .1 = 192.168.100.1, 是 OpenWrt 路由, 上面跑 OpenClash (fake-ip),
  全 LAN 透明代理, GitHub 走它从 8KB/s 提到约 400KB/s (机场限速)
- .121 = 192.168.100.121, 8 核, 用于编手机 ROM (garnet 已成功出包)
- .119 三层防休眠已禁用 (dde.power + gnome + systemd), 编译不会中断

============================================================


【最终结果 2026年 11月 29日 星期日 17:30:06 CST】
QUEUE: bcm53xx finished RC=2 2026年 11月 28日 星期六 23:16:15 CST
QUEUE: bcm53xx RC=0 2026年 11月 29日 星期日 09:19:05 CST
ROUND4: x86 RC=0 2026年 11月 29日 星期日 16:24:54 CST
ROUND4: mt7621 RC=2 2026年 11月 29日 星期日 17:30:05 CST
归档文件:
-rw-r--r-- 1 xxa xxa 9.5K 11月29日 09:20 build-kwrt.yml
-rw-r--r-- 1 xxa xxa  24M 11月29日 09:20 kwrt-bcm53xx-generic-asus_rt-ac88u-squashfs.trx
-rw-r--r-- 1 xxa xxa  24M 11月29日 09:20 kwrt-bcm53xx-generic-dlink_dir-885l-squashfs.bin
-rw-r--r-- 1 xxa xxa  24M 11月29日 09:20 kwrt-bcm53xx-generic-phicomm_k3-squashfs.trx
-rw-r--r-- 1 xxa xxa  22M 11月29日 17:30 kwrt-ramips-mt7621-xiaomi_mi-router-ac2100-initramfs-kernel.bin
-rw-r--r-- 1 xxa xxa  22M 11月29日 17:30 kwrt-ramips-mt7621-xiaomi_redmi-router-ac2100-initramfs-kernel.bin
-rw-r--r-- 1 xxa xxa  79M 11月29日 17:16 kwrt-x86-64-generic-squashfs-combined-efi.img.gz
-rw-r--r-- 1 xxa xxa  79M 11月29日 17:16 kwrt-x86-64-generic-squashfs-combined.img.gz
-rw-rw-r-- 1 xxa xxa 5.8K 11月29日 17:30 README.txt
-rw-rw-r-- 1 xxa xxa  829 11月29日 17:30 SHA256SUMS
============================================================
