# KV260에서 Arducam IMX219 초기화와 촬영

이 프로젝트의 AMD EDF 이미지와 KV260 J9 MIPI 커넥터를 사용해 **1920×1080 NV12, 30 fps**로 촬영한다. 최종 권장 모드는 `clean`이다. 기존에 선택한 `baseline`의 밝기와 색상 설정을 유지하고 ARM CPU에서 시간축 노이즈 제거(TNR)를 적용한다.

- **현재 테스트 보드**에서 이미 1080p 촬영 중이라면 [4. 촬영](#capture)부터 진행한다.
- **재부팅 후**에는 [1. 접속](#connect)부터 진행한다. PL을 처음 올린 뒤에는 640×480으로 먼저 프레임 수신을 확인한다.
- **새 SD 카드**에 도구가 없다면 [부록 A](#install)에서 먼저 설치한다. 보드에 저장된 파일은 SD 카드를 다시 기록하면 사라진다.

명령은 실행 위치별로 구분했다. 예시의 `192.168.0.17`은 테스트한 KV260의 IP다.

<a id="connect"></a>
## 1. 연결과 SSH 접속

KV260 전원을 끈 상태에서 IMX219 리본 케이블을 **J9**에 연결하고 커넥터 잠금 상태를 확인한 뒤 부팅한다. Raspberry Pi에서 카메라를 옮길 때는 양쪽 보드의 전원을 먼저 끈다.

**Windows PowerShell**

```powershell
ssh amd-edf@192.168.0.17
```

**KV260에서 확인**

```sh
uname -r
cat /sys/class/fpga_manager/fpga0/state
systemctl status kv260-pl-autoload --no-pager
ls -l /dev/media* /dev/video*
```

수동 로딩 이미지에서는 부팅 직후 FPGA 상태가 `unknown`이고 서비스와 카메라 장치가 없을 수 있다. 검증한 커널은 `6.18.10-xilinx-g3172f4c41932`다. 빌드에 따라 문자열이 달라질 수 있으므로 아래의 장치와 컨트롤도 확인한다.

## 2. PL 로딩과 장치 확인

**KV260에서 실행한다.** 이미 `/dev/media0`에 아래 IMX219 경로가 있으면 PL 로딩을 건너뛴다. FPGA 상태가 `operating`인데 카메라가 없다면 중복 로딩하기 전에 [문제 해결](#trouble)을 확인한다.

PL이 아직 로드되지 않은 경우에만 다음 명령을 한 번 실행한다.

```sh
p=/lib/firmware/xilinx/kv260-pl-firmware/kv260-pl-firmware
test -r "$p.bin" && test -r "$p.dtbo" && sudo fpgautil -b "$p.bin" -o "$p.dtbo"
```

`BIN FILE loaded through FPGA manager successfully` 메시지와 함께 실제 장치가 생성됐는지 확인한다. `failed to apply Overlay`가 표시되면 촬영으로 넘어가지 않는다.

```sh
v4l2-ctl --list-devices
media-ctl -d /dev/media0 -p
v4l2-ctl -d /dev/v4l-subdev2 -L | grep blc_multiplication_factor
```

| 순서 | 미디어 엔티티 | 테스트 보드의 장치 | 1080p 포맷 |
|---|---|---|---|
| 1 | `imx219 6-0010` | `/dev/v4l-subdev3` | SRGGB10_1X10 |
| 2 | `80002000.mipi_csi2_rx_subsystem` | `/dev/v4l-subdev1` | SRGGB10_1X10 |
| 3 | `b0000000.ISPPipeline_accel` | `/dev/v4l-subdev2` | RAW10 → RBG888_1X24 |
| 4 | `b0040000.v_proc_ss` | `/dev/v4l-subdev0` | RBG888_1X24 → VYYUYY8_1X24 |
| 5 | `vcap_capture_pipeline_raspi_v_p` | `/dev/video0` | NV12 |

링크가 모두 `ENABLED`이고 BLC 컨트롤의 최댓값이 `2147483647`이어야 한다. 스크립트는 표의 장치 번호와 엔티티 이름을 사용한다. 다른 보드에서 번호가 다르면 스크립트와 아래 명령의 경로를 실제 매핑에 맞춘다. C 도구는 `/dev/video0`을 직접 연다.

## 3. PL 로딩 직후 640×480으로 수신 확인

처음부터 1080p로 시작했을 때 CSI 라인 버퍼가 넘친 사례가 있었다. 다음은 실제로 수신에 성공한 초기화 순서다. 640×480 캡처가 성공하면 이후 1080p 촬영 때마다 이 단계를 반복할 필요는 없다.

**KV260에서 실행**

```sh
cd ~/kv260-test
media-ctl -d /dev/media0 --set-v4l2 '"imx219 6-0010":0 [fmt:SRGGB10_1X10/640x480 field:none],
"80002000.mipi_csi2_rx_subsystem":0 [fmt:SRGGB10_1X10/640x480 field:none],
"80002000.mipi_csi2_rx_subsystem":1 [fmt:SRGGB10_1X10/640x480 field:none],
"b0000000.ISPPipeline_accel":0 [fmt:SRGGB10_1X10/640x480 field:none],
"b0000000.ISPPipeline_accel":1 [fmt:RBG888_1X24/640x480 field:none],
"b0040000.v_proc_ss":0 [fmt:RBG888_1X24/640x480 field:none],
"b0040000.v_proc_ss":1 [fmt:VYYUYY8_1X24/640x480 field:none]'
v4l2-ctl -d /dev/video0 --set-fmt-video=width=640,height=480,pixelformat=NV12
v4l2-ctl -d /dev/v4l-subdev3 -c vertical_blanking=1227
v4l2-ctl -d /dev/v4l-subdev3 -c exposure=1500,analogue_gain=128,digital_gain=256,test_pattern=0
v4l2-ctl -d /dev/v4l-subdev2 -c bypass_blc=0,bypass_gain_control=0,bypass_ccm=1,bypass_gamma=0,bypass_awb=0
v4l2-ctl -d /dev/v4l-subdev2 -c blc_multiplication_factor=67652,blc_black_level=32,red_gain=512,green_gain=512,blue_gain=512,red_gamma=22,green_gamma=22,blue_gamma=22,awb_threshold=512
timeout 8 v4l2-ctl -d /dev/video0 --stream-poll --stream-mmap=4 --stream-count=5 --stream-to=/dev/null --verbose
```

`cap dqbuf`가 5회 나오고 마지막 번호가 `seq: 4`이면 성공이다. `VIDIOC_STREAMON`만 성공하고 `select timeout`이 나오면 프레임이 아직 전달되지 않은 상태다.

<a id="capture"></a>
## 4. 촬영

**KV260에서 실행**한다. `imx219-clean.sh`는 저장소의 [imx219-1080p.sh](sources/meta-kv260/scripts/imx219-1080p.sh)를 보드에 복사한 이름이다. 이 스크립트가 1080p 전환과 ISP 설정을 처리한다. 같은 이름의 결과는 덮어쓰므로 이전 사진을 보관하려면 먼저 복사한다.

### 권장 촬영 — 같은 프레임의 노이즈 제거 전후 저장

```sh
cd ~/kv260-test
./imx219-clean.sh clean
ls -lh before.png denoised.png before.nv12 denoised.nv12
```

90프레임을 처리한 뒤 마지막 프레임을 저장한다. PNG 변환에 시간이 더 걸리므로 두 파일 경로가 모두 출력될 때까지 기다린다.

| 파일 | 내용 |
|---|---|
| `before.png` | 같은 순간의 ISP 출력 원본 |
| `denoised.png` | 시간축 노이즈 제거 결과 |
| `before.nv12`, `denoised.nv12` | 행 패딩을 제거한 1920×1080 NV12. 각각 3,110,400바이트 |

PNG는 BT.601 전체 범위로 변환한 미리보기다. NV12 파일에는 ISP와 VPSS를 통과한 데이터가 들어 있다. 센서 RAW10 원본은 이 경로에서 저장하지 않는다.

### 다른 촬영 모드

| KV260 명령 | 용도 | PNG 결과 |
|---|---|---|
| `./imx219-clean.sh baseline` | 기본 밝기, 노이즈 제거 없이 단독 촬영 | `baseline.png` |
| `./imx219-clean.sh bright` | Gamma 제어값 16으로 밝기 비교 | `bright.png` |
| `./imx219-clean.sh bars` | IMX219 내부 컬러바로 경로 확인 | `bars1080.png` |
| `./imx219-clean.sh live` | 기본 설정으로 단독 촬영 | `live1080.png` |

위 네 모드는 6프레임 중 마지막 프레임을 사용한다. 컬러바 촬영 종료 시 스크립트가 `test_pattern=0`으로 복원한다.

## 5. Windows로 사진 가져오기

SSH 세션과 별도의 **Windows PowerShell** 창에서 실행한다. 현재 PowerShell 폴더에 저장된다.

```powershell
scp amd-edf@192.168.0.17:~/kv260-test/before.png .
scp amd-edf@192.168.0.17:~/kv260-test/denoised.png .
Start-Process .\before.png
Start-Process .\denoised.png
```

## 6. 1080p 연속 출력과 성능 확인

**KV260에서 실행**한다. `stream`은 헤더 없는 NV12를 표준 출력에 계속 쓴다. 터미널에 바이너리가 출력되지 않도록 다음처럼 소비 프로그램에 연결한다. 다른 촬영 프로그램은 먼저 종료한다.

```sh
cd ~/kv260-test
./imx219-clean.sh stream | python3 -c '
import sys, time
f = sys.stdin.buffer
size = 1920 * 1080 * 3 // 2
if len(f.read(size)) != size:
    raise SystemExit("No complete frame")
start = time.monotonic()
for i in range(60):
    if len(f.read(size)) != size:
        raise SystemExit("Short frame")
print("fps", 60 / (time.monotonic() - start))
'
```

테스트 보드에서 연속 출력 60프레임을 약 30 fps로 확인했다. 별도 `clean` 실행에서는 평균 밝기 97.98 → 98.12, 연속 프레임 사이의 표본 밝기 절대차 평균 9.11 → 0.44를 측정했다. 정지 장면의 측정값이며 움직임이 큰 장면에서는 잔상을 확인해야 한다.

### 기준 설정과 처리 위치

| 항목 | `baseline`, `clean`, `stream` 공통값 |
|---|---|
| 해상도와 프레임 주기 | 1920×1080, 수직 블랭킹 628, 약 30 fps |
| 노출과 Gain | Exposure 1500줄(약 29.28 ms), 아날로그 128, 디지털 256 |
| BLC | Black Level 32, 계수 67652 |
| ISP | RGB Gain 각 512, RGB Gamma 각 22, AWB 임계값 512, CCM 우회 |

[imx219-denoise.c](sources/meta-kv260/scripts/imx219-denoise.c)는 ARM NEON과 3개 작업 스레드로 16×8 블록의 움직임을 추정하고 정지 영역에 이전 프레임을 더 많이 반영한다. `clean`과 `stream`에서만 적용된다. 다른 앱이 `/dev/video0`을 직접 열면 필터 적용 전 영상이 나온다. 현재 PL에는 TNR IP가 없다.

<a id="install"></a>
## 부록 A. 새 SD 카드에 도구 설치

[프로젝트 빌드 안내](README.md)에 따라 `zynqmp-kv260-sdt-full`용 `kv260-image`를 준비한다. 검증 환경에서는 PL을 수동 로딩했다. [커널 레시피](sources/meta-kv260/recipes-kernel/linux/linux-xlnx_%.bbappend)에 아래 두 패치가 포함됐는지 확인한다.

- [0001-isp-restore.patch](sources/meta-kv260/recipes-kernel/linux/files/0001-isp-restore.patch) — 스트리밍 재시작 시 ISP 제어값과 출력 크기 복원
- [0002-isp-blc-range.patch](sources/meta-kv260/recipes-kernel/linux/files/0002-isp-blc-range.patch) — BLC 계수의 signed 32비트 범위 수정

**Linux 개발 PC의 프로젝트 루트**에서 실행한다. AArch64 크로스 컴파일러가 PATH에 있어야 한다. 보드에는 Python 3, media-ctl, v4l2-ctl, fpgautil, timeout이 필요하다. 아래 절차는 촬영 도구를 홈 디렉터리에 설치하며 이미지를 다시 기록할 필요가 없다.

```bash
board=amd-edf@192.168.0.17
src=sources/meta-kv260/scripts
out=$(mktemp -d)
aarch64-linux-gnu-gcc -O3 -pthread -mcpu=cortex-a53 "$src/imx219-denoise.c" -o "$out/imx219-denoise" &&
ssh "$board" 'mkdir -p ~/kv260-test' &&
scp "$out/imx219-denoise" "$board:~/kv260-test/" &&
scp "$src/imx219-1080p.sh" "$board:~/kv260-test/imx219-clean.sh" &&
ssh "$board" 'cd ~/kv260-test && chmod +x imx219-clean.sh imx219-denoise'
```

<a id="trouble"></a>
## 부록 B. 문제가 발생했을 때

**KV260에서 진단 로그 수집**

```sh
v4l2-ctl -d /dev/v4l-subdev1 --log-status
grep -E '80002000|xilinx_framebuffer' /proc/interrupts
v4l2-ctl -d /dev/v4l-subdev2 -C blc_multiplication_factor,blc_black_level,bypass_gain_control
v4l2-ctl -d /dev/v4l-subdev3 -C test_pattern,exposure,analogue_gain
sudo dmesg | tail -n 80
```

| 증상 | 확인 및 조치 |
|---|---|
| PL 로딩 후에도 장치가 없음 | BIN과 DTBO가 같은 설계에서 생성됐는지 확인한다. 커널 로그에서 IMX219의 I²C 인식과 오버레이 오류를 확인한다. 케이블 재장착 전에는 전원을 끈다. |
| `select timeout` 또는 `Capture stalled` | CSI의 `Streamline Buffer Full Error events`와 DMA 인터럽트 증가 여부를 확인한다. 오버플로가 발생했다면 작업을 저장하고 보드를 재부팅한 뒤 PL 로딩과 640×480 수신 확인부터 다시 진행한다. 최초 1080p 직접 시작 오류의 근본 원인은 아직 확인되지 않았다. |
| 검은 화면 또는 `Check ISP kernel patches` | BLC 계수가 `-2147483648`이거나 최댓값이 `2147483648`이면 패치가 반영된 커널로 부팅했는지 확인한다. 기준 설정은 `67652`다. |
| 두 번째 캡처부터 색상 순서가 달라짐 | Gain 우회 시 Bayer 설정이 초기화된 사례가 있다. 기준 스크립트의 `bypass_gain_control=0`과 RGB Gain 512를 유지한다. |
| NV12 원본 크기가 예상보다 큼 | 보드의 DMA stride가 3840바이트이면 1080p 한 프레임은 6,220,800바이트다. 촬영 도구가 각 줄의 유효한 1920바이트만 저장한다. |
| `Number of planes: 0` 표시 | 이 드라이버에서 실제 캡처가 성공해도 관찰됐다. `cap dqbuf`, 파일 크기, 실제 영상으로 수신을 판단한다. |
| `imx219-denoise` 실행 실패 | 스크립트와 실행 파일이 같은 디렉터리에 있는지, 실행 권한 및 AArch64 빌드 여부를 확인한다. |
