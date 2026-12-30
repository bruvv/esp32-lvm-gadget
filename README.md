# esp32-lvm-gadget

Use an ESP32-S3 as a USB Mass Storage gadget to present the 128 MiB malicious PV image from usblvm2 to the target host, while recording every READ/WRITE issued by the host. This helps determine whether the real device is getting stuck at the udev trigger, the LVM version, or the heap layout.

Target board: **Waveshare ESP32-S3-RS485-CAN** (ESP32-S3R8, 16MB Flash, 8MB OPI PSRAM).

## Why this board works

- USB-C uses the ESP32-S3's native USB (D-/D+ = GPIO19/20), and can be used in USB-OTG device mode.
- The board has no USB-UART bridge and only one USB-C port, so when the device is plugged into the car head unit, that port cannot also be used for serial debugging → telemetry uses **Wi-Fi SoftAP + HTTP**.
- Onboard RS485 uses GPIO17/18/21, CAN uses GPIO15/16, and GPIO1/2 are routed to an SH1.0 connector; none conflict with USB GPIO19/20.
- 16MB Flash: plenty of room for the firmware and the 10.5KB image header; no SD card is needed.

## Virtual disk design

- Target capacity: 262144 × 512 B = **128 MiB** (exactly matching `/dev/vdb` in the QEMU test).
- Only 15 sectors in the image are nonzero: LBA 0 (v2 payload), LBA 1 (`LABELONE`), and LBA 8..20 (MDA header + metadata).
- `usb_blob.h` stores the first 21 sectors (10,752 bytes); reads from other LBAs return zeros.
- All WRITE(10) requests are accepted and recorded; the contents written to LBA 131072 (64 MiB) are captured in full (the marker written back by the root script).
- The payload uses the v2 version (does not depend on `/tmp`; uses an absolute path for `dd`). Image source: `/tmp/usb_v2.img` (based on `lvm_e300_adapt1_ROOT.img.gz` from exact 300.12).

## Arduino IDE setup

Core: `esp32 by Espressif Systems` 3.x

| Option | Value |
|---|---|
| Board | ESP32S3 Dev Module |
| Flash Size | 16MB (128Mb) |
| PSRAM | OPI PSRAM |
| Partition Scheme | 16M Flash (3MB APP/9.9MB FATFS) (any 16M scheme) |
| USB Mode | **USB-OTG (TinyUSB)** |
| USB CDC On Boot | **Disabled** |
| USB MSC On Boot | **Disabled** |
| USB DFU On Boot | **Disabled** |

Note: Do not enable `USB MSC On Boot`—the core will automatically create FirmwareMSC at startup (a FAT drive for firmware drag-and-drop updates), which conflicts with this sketch's own `USBMSC`.

## Build and upload

1. Open `esp32-lvm-gadget.ino` in Arduino IDE (`usb_blob.h` must be in the same directory).
2. Connect the board's Type-C port to the Mac and build using the settings above.
3. If it does not enter download mode automatically: hold **BOOT**, press and release **RESET**, release BOOT, then click Upload.
   (When the firmware is running, the USB port is in OTG device mode; to upload again, use BOOT+RESET to enter ROM download mode.)

## Usage

1. Unplug the board from the Mac and connect it to the target host's USB-C port (the board is powered by 5V from that port).
2. The car head unit should enumerate a 128 MiB USB Mass Storage device.
3. Connect the Mac to Wi-Fi:
   - SSID: `lvm-gadget`
   - Password: `lvmtest123`
4. Read telemetry (default ESP32 AP IP: `192.168.4.1`):

```bash
curl -s http://192.168.4.1/          # summary JSON
curl -s http://192.168.4.1/events    # individual READ/WRITE/START STOP events
curl -s http://192.168.4.1/marker    # captured marker-sector contents (hex + ascii)
curl -s http://192.168.4.1/reset     # clear counters and events
```

If the Mac has no internet access after connecting to the AP, local access still works; switch back to the original Wi-Fi when testing is done.

## Telemetry fields

`GET /`:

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

- `read_sector0`: the host has read LBA 0 (payload/boot sector)
- `read_label`: the host has read LBA 1 (`LABELONE` LVM2 label → recognized by blkid)
- `read_mda`: the host has read LBA 8..20 (MDA/metadata → actually parsed by `pvscan`)
- `read_other`: the host has read LBA ≥ 21
- `marker`: LBA 131072 has been written; use `GET /marker` to view the contents

## Interpretation

| Observation | Conclusion |
|---|---|
| Only enumeration/READ CAPACITY; `read_sector0=false` | The car head unit enumerated the device but did not scan the block device (udev did not trigger / port policy / head unit not fully awake) |
| `read_label=true`, `read_mda=false` | blkid recognized `LVM2_member`, but the root `pvscan` from `69-dm-lvm.rules` did not run |
| `read_mda=true`, `marker=false` | `pvscan` ran, but the exploit did not reach `exec_cmd` (udev/heap offset mismatch, or the real device's LVM version is different or patched) |
| `marker=true` | Success; `GET /marker` can show written-back content such as `MARKER-7f3a9` / `uid=0(root)` |

## Notes

- Single USB port limitation: while USB is occupied by the car head unit, USB serial debugging is unavailable. For wired debugging, connect GPIO1/2 (TX/RX on the SH1.0 connector) to a 3.3V USB-TTL adapter and add a UART output channel in the sketch.
- Power: the board draws 5V directly from the car head unit's USB-C port. If Wi-Fi transmission causes power loss or a reboot, use the 7–36V terminal for power instead (ensure a common ground), or reduce Wi-Fi transmit power.
- SHA-256 of `/tmp/usb_v2.img`: `02ba8f3e33fdff5d2ebce0928c9665ac224d7c248d04dd5bad6e0fb3f30916bd`; `usb_blob.h` corresponds to the first 21 sectors.
