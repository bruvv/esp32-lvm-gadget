# esp32-lvm-gadget

用 ESP32-S3 充当 USB Mass Storage gadget，把 usblvm2 的 128 MiB 恶意 PV 镜像喂给目标主机，同时记录主机发出的所有 READ/WRITE，用于判断真机到底卡在 udev 触发、LVM 版本还是 heap 布局。

目标板：**Waveshare ESP32-S3-RS485-CAN**（ESP32-S3R8，16MB Flash，8MB OPI PSRAM）。

## 为什么这块板可行

- USB-C 是 ESP32-S3 原生 USB（D-/D+ = GPIO19/20），可用于 USB-OTG device 模式。
- 板载没有 USB-UART 桥，只有一个 USB-C 口，所以设备插到车机时不能用同一口做串口调试 → 遥测走 **Wi-Fi SoftAP + HTTP**。
- 板载 RS485 用 GPIO17/18/21，CAN 用 GPIO15/16，GPIO1/2 引到 SH1.0 端子；均不与 USB GPIO19/20 冲突。
- 16MB Flash：固件 + 10.5KB 镜像头随便放，不需要 SD 卡。

## 虚拟磁盘设计

- 目标容量：262144 × 512 B = **128 MiB**（与 QEMU 测试中的 `/dev/vdb` 完全一致）。
- 镜像里非零的只有 15 个扇区：LBA 0（v2 payload）、LBA 1（`LABELONE`）、LBA 8..20（MDA header + metadata）。
- `usb_blob.h` 保存前 21 个扇区（10,752 字节）；读其他 LBA 时填 0。
- 所有 WRITE(10) 都被接受并记录；LBA 131072（64 MiB）的写入内容会被完整捕获（即 root 脚本写回的 marker）。
- payload 使用 v2 版本（不依赖 `/tmp`，绝对路径 `dd`），镜像来源：`/tmp/usb_v2.img`（基于 exact 300.12 的 `lvm_e300_adapt1_ROOT.img.gz`）。

## Arduino IDE 设置

核心：`esp32 by Espressif Systems` 3.x

| 选项 | 值 |
|---|---|
| Board | ESP32S3 Dev Module |
| Flash Size | 16MB (128Mb) |
| PSRAM | OPI PSRAM |
| Partition Scheme | 16M Flash (3MB APP/9.9MB FATFS)（任意 16M 方案） |
| USB Mode | **USB-OTG (TinyUSB)** |
| USB CDC On Boot | **Disabled** |
| USB MSC On Boot | **Disabled** |
| USB DFU On Boot | **Disabled** |

注意：不要把 `USB MSC On Boot` 打开——那样核心会在启动时自动创建 FirmwareMSC（固件拖放更新用的 FAT 盘），会和本 sketch 自己的 `USBMSC` 冲突。

## 编译与烧录

1. 用 Arduino IDE 打开 `esp32-lvm-gadget.ino`（同目录需有 `usb_blob.h`）。
2. 板子 Type-C 接 Mac，按设置编译。
3. 如无法自动进入下载：按住 **BOOT**，点一下 **RESET**，松开 BOOT，再点 Upload。
   （固件运行后 USB 口处于 OTG 设备模式；下次重新烧录同样用 BOOT+RESET 进 ROM 下载模式。）

## 使用

1. 把板子从 Mac 拔下，插到目标主机的 USB-C 口（板子由该口 5V 供电）。
2. 车机应枚举出一个 128 MiB 的 USB 大容量存储设备。
3. Mac 连接 Wi-Fi：
   - SSID：`lvm-gadget`
   - 密码：`lvmtest123`
4. 读取遥测（ESP32 AP 默认 IP `192.168.4.1`）：

```bash
curl -s http://192.168.4.1/          # 汇总 JSON
curl -s http://192.168.4.1/events    # 逐条 READ/WRITE/START STOP 事件
curl -s http://192.168.4.1/marker    # 标记扇区捕获内容（hex + ascii）
curl -s http://192.168.4.1/reset     # 清空计数和事件
```

如果 Mac 连上 AP 后没有外网，不影响本地访问；测完切回原 Wi-Fi 即可。

## 遥测字段说明

`GET /`：

```json
{
  "reads": 12,
  "writes": 0,
  "read_sector0": true,
  "read_label": true,
  "read_mda": true,
  "read_other": false,
  "startstop": false,
  "marker": false,
  "first_read_lba": 0,
  "marker_len": 0
}
```

- `read_sector0`：主机读过 LBA 0（payload/引导扇区）
- `read_label`：读过 LBA 1（`LABELONE` LVM2 label → blkid 识别）
- `read_mda`：读过 LBA 8..20（MDA/metadata → `pvscan` 真正解析）
- `read_other`：读过 LBA ≥ 21
- `marker`：LBA 131072 被写入过；`GET /marker` 查看内容

## 判读

| 现象 | 结论 |
|---|---|
| 只有枚举/READ CAPACITY，`read_sector0=false` | 车机只枚举，没扫描块设备（udev 未触发 / 端口策略 / 车机未完全唤醒） |
| `read_label=true`，`read_mda=false` | blkid 认出 `LVM2_member`，但 `69-dm-lvm.rules` 的 root `pvscan` 没执行 |
| `read_mda=true`，`marker=false` | `pvscan` 跑了，exploit 没到 `exec_cmd`（udev/heap 偏移不匹配，或真机 lvm 版本不对/已修复） |
| `marker=true` | 成功；`GET /marker` 能看到 `MARKER-7f3a9` / `uid=0(root)` 等回写内容 |

## 备注

- 单 USB 口限制：USB 被车机占用时无法用 USB 串口调试；如果确实想要有线调试，可把 GPIO1/2（SH1.0 端子的 TX/RX）接到 3.3V USB-TTL，在 sketch 里加一路 UART 输出。
- 供电：板子直接从车机 USB-C 取 5V。若 Wi-Fi 发射导致掉电/重启，可改用 7–36V 端子供电（注意共地），或降低 Wi-Fi 发射功率。
- `/tmp/usb_v2.img` 的 SHA-256 为 `02ba8f3e33fdff5d2ebce0928c9665ac224d7c248d04dd5bad6e0fb3f30916bd`；`usb_blob.h` 对应前 21 个扇区。
