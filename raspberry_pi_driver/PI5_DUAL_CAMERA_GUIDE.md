# 树莓派 5 双路 CAM-AR0234-GS 使用说明（Kurokesu 开源方案）

本文说明如何在 **Raspberry Pi 5** 上同时接入 **两路 CAM-AR0234-GS**（CAM-AR0234-GS-C 彩色 / CAM-AR0234-GS-M 单色）全局快门相机，并完成驱动安装、双路配置、同步采集、外部触发与硬件同步、故障排查。

方案基于 Kurokesu 开源代码：

| 组件 | 来源 |
| --- | --- |
| 内核驱动 + dtoverlay | [Kurokesu/ar0234-rpi-driver](https://github.com/Kurokesu/ar0234-rpi-driver) |
| libcamera / IPA（含 AR0234 支持） | [Kurokesu/libcamera `kurokesu` 分支](https://github.com/Kurokesu/libcamera/tree/kurokesu) |
| rpicam-apps | [Kurokesu/rpicam-apps `kurokesu` 分支](https://github.com/Kurokesu/rpicam-apps/tree/kurokesu)（经 Kurokesu apt 源随 `rpicam-apps` 安装） |

**适用环境**：Raspberry Pi OS Bookworm / Trixie，内核 6.12+（本文档整理时验证环境：Pi 5 + Debian 13 Trixie + 内核 6.18.65+rpt-rpi-2712 + 双路 AR0234）。

> [!NOTE]
> 本仓库 `raspberry_pi_driver/` 下提供的预编译驱动包同样基于上述 Kurokesu 代码构建，但其 `.ko` 仅匹配内核 `6.12.47+rpt-rpi-2712`（`install.sh` 会拒绝其他内核）。**其他内核版本（如 6.18.x）请使用本文第 3.1 节的 DKMS 安装方式**，驱动随内核升级自动重新编译。

---

## 1. 硬件连接

1. **断电操作**：树莓派关机断电后再插拔相机排线。
2. 将两路相机分别接入树莓派 5 的两个 MIPI CSI 口：
   - 一路接 **CAM1** 口（对应 `dtoverlay=ar0234`）
   - 另一路接 **CAM0** 口（对应 `dtoverlay=ar0234,cam0`）
3. 树莓派 5 的**两个 CSI 口均支持 4-lane**，双路 4-lane 无需担心端口能力。
4. **外部触发 / 频闪引脚**：模组的 `TRIG`（触发输入）与 `FLASH`（频闪同步输出）位于 AUX 连接器上。
   - 双路硬件同步时，将**两路 `TRIG` 并接到同一触发源**，并共地。
   - 电平注意：Kurokesu 模组的 `TRIG`/`FLASH` 为 **1.8V 逻辑**（直连传感器）；INNO-MAKER 模组的触发输入为**光耦隔离**。请按所购模组的硬件文档接线，切勿把 3.3V/5V 信号直接灌入 1.8V 逻辑的 `TRIG`。

## 2. 系统更新

```bash
sudo apt update && sudo apt full-upgrade -y
sudo reboot
```

## 3. 安装驱动与相机栈

### 3.1 方式 A：Kurokesu apt 仓库（推荐）

DKMS 驱动 + Kurokesu 维护的 libcamera / rpicam-apps，**内核升级后驱动自动重编**，后续随 `apt upgrade` 更新。

```bash
# 启用 Kurokesu apt 源（已启用则跳过）
curl -fsSLO https://apt.kurokesu.com/setup.sh
sudo sh setup.sh

# 安装驱动与相机栈
sudo apt update
sudo apt install -y ar0234-rpi-dkms rpicam-apps
```

> [!NOTE]
> 若之前手动安装过本仓库的预编译驱动（往 `/lib/modules/...` 拷贝过 `ar0234.ko`），请先将其删除再安装 DKMS 版，避免两个模块争抢设备。

### 3.2 方式 B：源码编译

适用于需要修改驱动、使用最新未发布特性，或无法使用 apt 源的环境。

**驱动**：

```bash
sudo apt install -y git dkms
cd ~
git clone https://github.com/Kurokesu/ar0234-rpi-driver.git
cd ar0234-rpi-driver
# 若曾用 apt 装过驱动，先执行: sudo apt remove ar0234-rpi-dkms
sudo ./install.sh
```

**libcamera（`kurokesu` 分支）**：

```bash
sudo apt remove --purge 'rpicam-apps*' librpicam-app1
sudo apt install -y libboost-dev libgnutls28-dev openssl libtiff-dev pybind11-dev \
    qtbase5-dev libqt5core5a libqt5gui5 libqt5widgets5 meson cmake \
    python3-yaml python3-ply libglib2.0-dev libgstreamer-plugins-base1.0-dev

cd ~
git clone https://github.com/Kurokesu/libcamera.git --branch kurokesu
cd libcamera
meson setup build --buildtype=release \
    -Dpipelines=rpi/vc4,rpi/pisp -Dipas=rpi/vc4,rpi/pisp \
    -Dv4l2=enabled -Dgstreamer=enabled -Dtest=false -Dlc-compliance=disabled \
    -Dcam=disabled -Dqcam=disabled -Ddocumentation=disabled -Dpycamera=enabled
ninja -C build
sudo ninja -C build install
```

**rpicam-apps（`kurokesu` 分支，必须在 libcamera 之后编译）**：

```bash
sudo apt install -y cmake libboost-program-options-dev libdrm-dev libexif-dev \
    libavcodec-dev libavdevice-dev libavformat-dev libswresample-dev \
    libepoxy-dev libpng-dev libwayland-dev wayland-protocols libwayland-bin

cd ~
git clone https://github.com/Kurokesu/rpicam-apps.git --branch kurokesu
cd rpicam-apps
meson setup build -Denable_libav=enabled -Denable_drm=enabled -Denable_egl=enabled \
    -Denable_wayland=enabled -Denable_qt=enabled -Denable_opencv=disabled \
    -Denable_tflite=disabled -Denable_hailo=disabled
meson compile -C build
sudo meson install -C build
sudo ldconfig

rpicam-still --version    # 应显示本地构建的日期时间
```

> [!TIP]
> - 内存 ≤1GB 的机型，`ninja`/`meson compile` 加 `-j 1` 防止内存耗尽。
> - Bookworm 自带 `libav*` 版本过旧，编译新版 rpicam-apps 时需按 Kurokesu `BUILDING.md` 处理（回退 rpicam-apps v1.9.0 或禁用 libav）。

### 3.3 从源码安装迁移到 apt 的一次性清理

若此前从源码装过驱动或相机栈，先清理再执行 3.1：

```bash
cd ~/ar0234-rpi-driver && git pull && sudo ./uninstall.sh

# 删除 /usr/local 下源码安装的 libcamera / rpicam / libpisp（注意会删除同名文件）
sudo find /usr/local -depth \( -name '*libcamera*' -o -name '*rpicam*' -o -name '*libpisp*' \) -exec rm -rf {} +
```

## 4. 双路配置（config.txt）

```bash
sudo nano /boot/firmware/config.txt
```

1. 将文件顶部的 `camera_auto_detect` 设为 `0`：

   ```ini
   camera_auto_detect=0
   ```

2. 在文件底部 `[all]` 区添加**两行** dtoverlay：

   ```ini
   [all]
   dtoverlay=ar0234,cam0
   dtoverlay=ar0234
   ```

   - 第一行：CAM0 口的那一路相机。
   - 第二行：CAM1 口的那一路相机（默认口，不带 `cam0` 参数）。
   - **两路各占一条，缺一条就只识别一路**；`cam0` 与实际物理端口要对应。

3. 每路可独立追加参数，例如两路都用 4-lane、CAM0 口用 360 MHz（8-bit）：

   ```ini
   [all]
   dtoverlay=ar0234,cam0,4lane,link-frequency=360000000
   dtoverlay=ar0234,4lane
   ```

4. 保存后重启生效：

   ```bash
   sudo reboot
   ```

## 5. 验证双路识别

```bash
rpicam-hello --list-cameras
```

应列出 **两个** `ar0234` 节点（cam0 一侧的 i2c 节点路径与 cam1 不同，均为 `ar0234@10`），单路示意：

```text
Available cameras
-----------------
0 : ar0234 [1920x1200 10-bit GRBG] (/base/axi/pcie@1000120000/rp1/i2c@80000/ar0234@10)
    Modes: 'SGRBG10_CSI2P' : 960x600 [236.85 fps - (0, 0)/1920x1200 crop]
                             1280x720 [198.49 fps - (320, 240)/1280x720 crop]
                             1920x1080 [133.58 fps - (0, 60)/1920x1080 crop]
                             1920x1200 [120.45 fps - (0, 0)/1920x1200 crop]
1 : ar0234 [1920x1200 10-bit GRBG] (...cam0 侧总线.../ar0234@10)
    Modes: ...
```

```bash
dmesg | grep -i ar0234    # 两路都应打印 chip id / link frequency / lanes
```

分别预览/拍照（序号与物理口的对应关系以 `--list-cameras` 输出中的路径为准）：

```bash
rpicam-hello -t 0 --camera 0
rpicam-hello -t 0 --camera 1

rpicam-still --camera 0 -n -o cam0.jpg
rpicam-still --camera 1 -n -o cam1.jpg
```

## 6. 双路同时采集

两路相机是独立设备，可用两个进程并行采集：

```bash
# 两路同时录 10 秒 H.264（1920×1200）
rpicam-vid -t 10000 --camera 0 --width 1920 --height 1200 -o cam0.h264 &
rpicam-vid -t 10000 --camera 1 --width 1920 --height 1200 -o cam1.h264 &
wait
```

- 桌面同时开两路预览会争抢显示；无头采集请加 `-n`（`--nopreview`）。
- 常用命令（分辨率/预览窗口关系、raw DNG、高帧率、手动曝光等）见本目录 [AR0234_COMMANDS.md](AR0234_COMMANDS.md)。

## 7. dtoverlay 参数总表

`ar0234` overlay 支持逗号分隔的选项；双路场景下**每条 dtoverlay 行可配置不同的值**（每路独立）：

| 选项 | 说明 | 默认值 |
| --- | --- | --- |
| `cam0` | 使用 CAM0 口（不加则使用 CAM1） | cam1 |
| `4lane` | 4-lane MIPI CSI-2 | 2-lane |
| `link-frequency=<Hz>` | MIPI 链路频率：`450000000`（仅 10-bit）或 `360000000`（仅 8-bit） | 450000000 |
| `rotation=<deg>` | 传感器安装旋转 | 180 |
| `orientation=<n>` | 相机朝向（0 前 / 1 后 / 2 外置） | 2 |
| `media-controller=0` | 使用旧版 unicam 驱动 | 开启（media-controller） |
| `external-trigger` | 脉冲/自动触发模式（TRIG 引脚） | 关 |
| `sync-sink` | 多传感器同步模式（帧时序锁定 TRIG） | 关 |
| `always-on` | 常供电（禁止运行时电源管理断电） | 关 |
| `flash` | 启用 FLASH 输出（曝光期间高电平） | 关 |
| `flash-lead=<n>` | 频闪提前量，0–127，约 3.4 µs/单位（4-lane；2-lane 约 6.8 µs） | 0 |
| `flash-lag=<n>` | 频闪滞后量，0–127，单位同上 | 0 |

> [!NOTE]
> 本仓库预编译驱动包（内核 6.12.47 专用）在上述参数之外额外提供 **`mono`** 参数（单色 GS-M 模块，输出 Y10，自动使用 `ar0234_mono` tuning）。Kurokesu 主线 overlay 无此参数；单色模块使用 DKMS/主线方案时的 tuning 配置请联系技术支持。

## 8. 输出格式与帧率

默认 450 MHz / 10-bit；360 MHz 仅支持 8-bit（位深与链路频率由传感器 PLL 约束绑定）。表中为**单路**理论最大帧率：

| 分辨率 | 360 MHz / 2-lane / 8-bit | 450 MHz / 2-lane / 10-bit | 360 MHz / 4-lane / 8-bit | 450 MHz / 4-lane / 10-bit |
| --- | --- | --- | --- | --- |
| 960×600（2×2 binning） | 119 fps | 119 fps | **237 fps** | **237 fps** |
| 1280×720（裁切） | 100 fps | 100 fps | 200 fps | 200 fps |
| 1920×1080（裁切） | 67 fps | 67 fps | 134 fps | 134 fps |
| 1920×1200（全分辨率） | 60 fps | 60 fps | **120 fps** | **120 fps** |

- 树莓派 5 双路 4-lane 可同时按上表满载运行（每路独立 CFE）。
- 触发模式下帧率另受触发频率限制，见第 9 节。
- 高帧率采集请绕开预览（`--nopreview`/`--save-pts`），示例见 [AR0234_COMMANDS.md](AR0234_COMMANDS.md)。

## 9. 双路硬件同步与外部触发

AR0234 的两种外部触发模式都使用模组 `TRIG` 引脚作为输入；触发脉冲只负责启动采集，**曝光时间仍由传感器积分时间（`--shutter`）决定**。

### 9.1 模式选择

| 模式 | overlay 参数 | 行为 | 适用 |
| --- | --- | --- | --- |
| 同步跟随 | `sync-sink` | 连续出流，帧时序锁定外部 `TRIG`；曝光与读出流水重叠，帧率可更高 | 双路/多路**帧同步**（同频同相） |
| 外部触发 | `external-trigger` | 待机等待 `TRIG`：脉冲模式每个高脉冲采一帧（脉宽 ≥125 ns）；自动模式 `TRIG` 保持高则按设定帧率连续出帧 | 单帧抓拍、低频触发 |

双路同步接线：两路 `TRIG` 并接同一信号源，共地。配置示例（两路都开 sync-sink）：

```ini
[all]
dtoverlay=ar0234,cam0,sync-sink
dtoverlay=ar0234,sync-sink
```

运行时也可切换触发模式：

```bash
# 0=关闭, 1=external-trigger, 2=sync-sink
echo 1 | sudo tee /sys/module/ar0234/parameters/trigger_mode
```

> [!IMPORTANT]
> **模块参数是全局的**：多路场景下对两路同时生效。若两路要用不同模式，只能通过各自的 dtoverlay 参数配置；设备树设置优先于模块参数。

### 9.2 触发模式的曝光约束

触发模式下**必须固定快门与增益**（AGC 在触发模式下会不稳定）：

```bash
rpicam-hello -t 0 --shutter 10000 --gain 2.0
```

快门值（µs）须满足：

```
exposure_time < 触发周期 − (1 / max_fps) − ~1.6 ms
```

`max_fps` 取第 8 节表中对应模式的值，~1.6 ms 为 MIPI 唤醒与传感器内部开销。例：全分辨率 4-lane 10-bit（max 120 fps）以 30 Hz 触发：`1/30 − 1/120 − 1.6 ms ≈ 23.7 ms`（最大曝光）。

脉冲模式最大触发频率：

| 分辨率 | 2-lane | 4-lane |
| --- | --- | --- |
| 1920×1200（全分辨率） | 30 Hz | 60 Hz |
| 960×600（2×2 binning） | 60 Hz | 120 Hz |

### 9.3 libcamera 超时设置

libcamera 在 1 秒收不到帧即报超时。触发信号晚于相机启动、或触发间隔超过 1 秒时，调大超时（Pi 5 / CM5）：

```bash
cp /usr/share/libcamera/pipeline/rpi/pisp/example.yaml timeout.yaml
# 编辑 timeout.yaml：去掉 "camera_timeout_value_ms": 前的注释，改为 60000（60 秒）
export LIBCAMERA_RPI_CONFIG_FILE=$HOME/timeout.yaml
```

## 10. FLASH 频闪输出

`FLASH` 引脚在传感器曝光期间输出高电平，用于同步外部补光（频闪/LED）。

```ini
# 基本启用
dtoverlay=ar0234,flash

# 频闪起点提前约 34 µs（4-lane，flash-lead=10 × 3.4 µs）
dtoverlay=ar0234,4lane,flash,flash-lead=10

# 频闪起点滞后约 34 µs
dtoverlay=ar0234,4lane,flash,flash-lag=10
```

- `flash-lead`/`flash-lag` 取值 0–127；单位约 **3.4 µs（4-lane）/ 6.8 µs（2-lane）**。
- 一般个位数延迟即可满足多数场景；大延迟配短曝光不推荐。
- 短曝光时（< ~450 µs（4-lane）/ < ~900 µs（2-lane））不要使用 `flash-lead`。
- 触发模式下，触发脉宽 < ~1.5 ms 时 FLASH 输出被抑制。

## 11. 故障排查

| 现象 | 排查 |
| --- | --- |
| `No cameras available!` | 检查 `camera_auto_detect=0`；两条 `dtoverlay` 都在 `[all]` 区且与实际端口匹配；`dmesg \| grep -i ar0234` 看 probe 日志 |
| 只识别到一路 | 缺一条 dtoverlay（cam0 口要加 `,cam0`）；对应排线/端口 |
| `failed to read chip id`（-121 / EREMOTEIO） | 传感器 I2C 无应答：**断电**后重插排线、确认端口 |
| `Could not create camera helper for ar0234` | 系统装的是原生 libcamera，按第 3.1 节安装 Kurokesu 相机栈 |
| `Camera frontend has timed out!`（触发模式） | `TRIG` 无脉冲或间隔 >1 s；按 9.3 调大 libcamera 超时 |
| 双路不同触发模式不生效 | 运行时 `trigger_mode` 是全局参数；改用两条 dtoverlay 的 `external-trigger`/`sync-sink` 分别配置 |
| 单色模块图像偏色 | 需 `mono` 参数与 `ar0234_mono` tuning：使用本仓库预编译驱动包（限内核 6.12.47）或联系技术支持 |
| 内核升级后相机消失 | DKMS 重编需时间；`dpkg -l ar0234-rpi-dkms`、`modinfo ar0234` 检查 |

## 12. 参考

- Kurokesu/ar0234-rpi-driver（驱动源码、overlay、安装说明）：https://github.com/Kurokesu/ar0234-rpi-driver
- Kurokesu/libcamera `kurokesu` 分支（BUILDING.md 源码编译说明）：https://github.com/Kurokesu/libcamera/tree/kurokesu
- Kurokesu apt 源：https://apt.kurokesu.com
- Kurokesu 234x-CSI 模组 wiki（AUX 连接器引脚定义）：https://wiki.kurokesu.com/books/mipi-csi2-camera-modules/page/234x-csi
- 本仓库命令速查：[AR0234_COMMANDS.md](AR0234_COMMANDS.md)
