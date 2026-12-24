# 联通版中兴 ZXHN G7615V2 ZWRT 固件刷机与 FTTR 下行调试指南

- **源码基线**：`fxfall/ZWRT` (`next` 分支，`a73ee05`, Linux `7.3.10`, ImmortalWrt `25.12`)
- **适用机型**：中国联通 **ZTE ZXHN G7615V2**（HW V2.0，`vid=77`，`ZX279133` 133s，512 MiB / 256 MiB SPI-NAND）
- **产物与校验**：
  - `zwrt-zte-zx279133-zte_g7615v2-initramfs.itb`（`42,633,948 B` / ~`40.7 MiB`）
    - SHA256：`8c8890d45eb182c1769f0831a35e3fab73782d9159bf9b2ad898a102d9b6f6bf`
  - `zwrt-zte-zx279133-zte_g7615v2-squashfs-sysupgrade.bin`（`46,561,554 B` / ~`44.4 MiB`；内含 `kernel` `7.2 MiB` ≤ `16 MiB`、`root` `37.2 MiB` ≤ `216 MiB`）
    - SHA256：`fa76a080271498d9a30f5323385b5897431c0547e01609d571866e96833b26a4`

> **安全红线**：
> 1. 严禁替换/擦写 `mtd0` (`u-boot`)、`mtd1` (`others`)、`mtd2` (`parameter tags`)、`mtd3` (`wlan`)、`mtd4` (`usercfg`)、`mtd5` (`preplugin`)、`mtd8` (`bbt_reserved`)。
> 2. 接 3.3V TTL 串口时只接 `TX` / `RX` / `GND`（**严禁接 VCC**），波特率 `115200 8N1`。
> 3. **首次务必先通过 TFTP 纯内存启动验证并备份全部分区**，确认无误后再执行 `sysupgrade` 与 `saveenv`。
> 4. 所有带电话口的光猫均**不支持 POTS/VoIP 语音**。

---

## 一、五步刷机流程（源自 `docs/flashing/ttl-flash-g7615v2.md`）

1. **打断 U-Boot 并留档**（暂不修改 `env`）：上电快速敲回车/空格/`Ctrl+C`，执行：
   ```text
   printenv
   help bootm
   mtd list
   ```
2. **TFTP 纯内存引导测试**（电脑静态 IP `192.168.1.100/24`，网线接 LAN2~LAN4，切勿 `saveenv`）：
   ```text
   setenv ipaddr 192.168.1.1
   setenv serverip 192.168.1.100
   setenv initrd_high 0x8f800000
   ping 192.168.1.100
   tftpboot 0x88000000 zwrt-zte-zx279133-zte_g7615v2-initramfs.itb
   bootm 0x88000000#config-1
   ```
   > 必须设置 `initrd_high=0x8f800000`，防止 `512 MiB` 内存顶端 DMA/WOE 保留区发生碰撞。
3. **备份原厂只读分区与尾部 BBT**（在内存版 SSH 执行）：
   ```bash
   cat /proc/mtd
   mkdir -p /tmp/factory_backup
   for n in 0 1 2 3 4 5 8; do
       dd if=/dev/mtd${n} of=/tmp/factory_backup/mtd${n}.bin bs=131072
   done
   ```
   用 `scp -O root@192.168.1.1:/tmp/factory_backup/*.bin ./` 拉回电脑妥善保存（如需回退原厂，还建议备份原厂 `kernel1` 及 `framework`/`plugin_data`）。
4. **刷入正式固件**（确认 `grep '"ubi"' /proc/mtd` 为 `mtd7`，上传 `sysupgrade.bin` 到 `/tmp/`）：
   ```bash
   ubidetach -m 7 2>/dev/null || true
   ubiformat /dev/mtd7 -y
   sysupgrade -n /tmp/zwrt-zte-zx279133-zte_g7615v2-squashfs-sysupgrade.bin
   ```
5. **重启打断 U-Boot 修改启动环境变量**：
   ```text
   setenv mtdparts 'mtdparts=spi-nand0:256m@0x0(whole flash),3m@0x0(u-boot),2m@0x300000(others),2m@0x500000(parameter tags),2m@0x700000(wlan),8m@0x900000(usercfg),6m@0x1100000(preplugin),16m@0x1700000(kernel),216m@0x2700000(ubi),1m@0xff00000(bbt_reserved)'
   setenv initrd_high 0x8f800000
   setenv bootcmd 'mtd read kernel 0x88000000; bootm 0x88000000#config-1'
   mtd list
   saveenv
   reset
   ```
   > **联通版 `U-Boot V3.0.5P1N17` 注意**：单次粘贴超过 ~200 字符可能丢字；分段拼接时**不要加双引号 `"`**（例如 `setenv mtdparts ${p1}${p2}${p3}${p4}`），先 `mtd list` 确认无误再 `saveenv`。

---

## 二、FTTR 下行组网启用与调试手册

> 固件默认保持 `zte_fttr.global.enabled='0'` 和 `zmesh.roompon.enabled='0'`（避免未接光纤/未核验校准前直接点灯）。系统日志环形缓冲已默认设为 `1 MiB`。

### 1. 启用 FTTR 下行 mini-OLT 与 RoomPON（按需）
```bash
# 开启下行 FTTR 光口控制面（默认 dba_mode='static'、rogue_detect='1'、auto_bridge='1'、hairpin='1'、hw_upstream='1'、onu_optical_fix='1'）
uci set zte_fttr.global.enabled='1'
uci commit zte_fttr
/etc/init.d/zte-fttrd restart

# 若接中兴原厂 FTTR 从光猫（如 G1615 系列），按需开启 RoomPON 主控管理（TCP 23002/23003）：
# uci set zmesh.roompon.enabled='1'
# uci commit zmesh
# /etc/init.d/zmeshd restart
```

### 2. 提升从光猫上线成功率的常用调优参数（`/etc/config/zte_fttr`）
- **`drift_control`**：`auto`（G7615V2 原生 1.244G 默认关）/ `monitor`（仅读取记录漂移日志，强烈建议排障时开启）/ `1`（主动跟随漂移）
- **`dba_mode`**：`static`（默认，均分最稳） / `hw`（硬件 DBA；出问题时可用 `fttr-debug dba-static` 无损切回）
- **`loid_auth`**：`legacy`（默认仅 SN）/ `loid` / `loid_pw` / `accept_any`（配合 `loid_profile 'ct_fttr'` 或自定义 `loid` + `loid_password`）
- **`mcast_unicast`**：`auto`（默认兼容 G1615 丢组播问题）/ `1` / `0`
- **联通 EPON 上行兼容**：如遇局端严格校验 4 字节短型号 `"6152"`，执行：
  `uci set pon.main.onu_model='6152' && uci commit pon && /etc/init.d/zte-pond restart`

### 3. 内置调试工具与命令速查
- **一键综合诊断**（已内置 `/usr/sbin/fttr-debug`）：
  - `fttr-debug status`：只读输出版本、配置（已脱敏）、进程/端口、ZX279201 sysfs、`ubus zte.fttr status`、`zte-miniolt-ctl`、I2C 总线、`zwrt-ppu-selftest --quick` 与过滤后的 `logread`/`dmesg`
  - `fttr-debug bundle`：保存到 `/tmp/fttr-diag-<时间戳>.txt`
  - `fttr-debug watch`：每 2 秒刷新 FTTR 状态、收发包计数与最新日志
  - `fttr-debug probe-i2c`：列出并只读扫描 FTTR UX3326 BoB 所在 I2C 总线
  - `fttr-debug hw-diag --force-stop`：停掉 `zte-fttrd` 并运行 `--bob-check` + `--diag`（全寄存器转储）
  - `fttr-debug capture mini-olt 30`：抓取 OMCI (`0x88b5`) 报文到 `/tmp/*.pcap`
  - `fttr-debug capture br-lan 30`：抓取 RoomPON (`23002/23003`) 与 OMCI 报文
  - `fttr-debug capture fttr0 30`：抓取从光猫业务帧
  - `fttr-debug rescan` / `fttr-debug reauth` / `fttr-debug dba-static`
- **底层的专项调试工具**：
  - `zte-fttrd --reg <addr> [<val>]`（停掉守护进程后直读/写 ZX279201 寄存器）
  - `ubus call zte.fttr action '{"cmd":"dba_test_block"}'` / `'{"cmd":"eqd_nudge","onu_id":0,"value":8}'`
  - `zwrt-ppu-selftest --all`（9 域硬件加速全量自检）
  - `zte-ponctl status` / `zte-ponctl ddm` / `zte-ponctl omci-dump` / `zte-onu-diag snapshot`
  - `mdio`（排查 `lan1` 2.5G 口 `RTL8226B` vs `ZX279051` PHY ID）
  - `i2cdetect` / `i2cget`、`tcpdump`、`strace`、`iperf3`、`mtr`、`ss`、`conntrack`、`htop`、`lsof`、`pciutils`、`usbutils`、`ubi-utils`、`uboot-envtools`、`ttyd` 网页终端。

### 4. 关于代理核心（Prism）
- 固件已集成 `luci-app-prism` 与 **`sing-box`** 核心二进制；**Mihomo** 核心未直接打进镜像，如需使用可在 LuCI 的 **Prism** 页面中自行上传或在线下载对应 `arm64` 核心（`216 MiB` UBI 剩余约 `170+ MiB` 空间非常充裕）。
