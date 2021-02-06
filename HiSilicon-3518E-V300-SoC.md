# Hi3518E V300 Consumer Camera SoC

## Datasheet

Hi3518E V300 is a new-generation SoC designed for consumer cameras. It introduces a new-generation ISP and the latest H.265 video encoder. It supports human detection, providing intelligent applications such as facial and abnormal sound detection. It uses the advanced low-power technology and architecture design. All of these features enable Hi3518E V300 to lead the industry in the low bit rate, high picture quality, and low power consumption. It also integrates with the POR, RTC, and audio codec, greatly reducing the EBOM cost for customers.

### Processor Core

- ARM Cortex-A7@ 900 MHz, 32KB I-Cache, 32KB D-Cache /128KB L2 cache
- NEON acceleration and the integrated floating-point processing unit (FPU)

### Video Encoding

- H.264 BP/MP/HP, supporting I-/P- frames
- H.265 MP, supporting I-/P- frames
- MJPEG/JPEG baseline encoding

### Video Encoding Performance

- Maximum resolution for H.264 /H.265 encoding: 2304 x 1296 (with the width up to 2304)
- Real-time multi-stream H.264/H.265 encoding capability: −2048 x 1536@20 fps + 720x576@20 fps −2304 x 1296@20 fps + 720x576@20 fps −1920 x 1080@30 fps + 720x576@30 fps
- JPEG snapshot at 3M (2304 x 1296)@5 fps
- CBR, VBR, FIXQP, AVBR, QPMAP and CVBR bit rate control modes
- Intelligent encoding mode
- Up to 60 Mbit/s output bit rate
- Encoding of eight ROIs

### Intelligent Video Analysis

- Integrated IVE, supporting human detection for intelligent applications such as facial and abnormal sound detection
- Various intelligent analysis applications, such as intelligent motion detection, perimeter defense, and video diagnosis 

### Video and Graphics Processing

- 3DNR, image enhancement, and DCI
- Anti-flicker for output videos and graphics
- 1/15x to 16x video and graphics scaling
- Overlaying of videos and graphics
- Image rotation by 90°, 180°, or 270°
- Image mirror and flip
- OSD overlaying of eight regions before encoding 

### ISP

- 4 x 4 pattern RGB-IR sensor
- 3A (AE, AF, and AWB) function. The third-party 3A algorithms are supported.
- FPN removal and DPC
- LSC, LDC, and purple edge correction
- Direction-adaptive demosaic
- Gamma correction, DCI, and color management and enhancement
- Adaptive region de-fog
- Multi-level NR (BayerNR and 3DNR) and sharpening enhancement
- Local tone mapping
- Sensor built-in WDR
- 2F-WDR frame-based mode
- DIS
- Intelligent ISP tuning and ISP tuning tools for the PC

### Audio Encoding and Decoding

- Voice encoding/decoding complying with multiple protocols by using software
- Compliance with the G.711, G.726, and ADPCM protocols
- Audio 3A functions (AEC, ANR, and AGC)

### Security Engine

- AES/RSA encryption and decryption algorithms implemented by using hardware
- HASH (SHA1/SHA256/HMAC_SHA1/HMAC_SHA256) algorithms implemented by using hardware
- Integrated 32-kbit OTP storage space and random number generator 

### Video Interfaces

- Input −8-/10-/12-bit RGB Bayer DC timing VI −MIPI, LVDS/sub-LVDS, and HiSPi −Compatibility with mainstream HD CMOS sensors provided by Sony, ON, OmniVision, and Panasonic −Compatibility with the electrical specifications of parallel and differential interfaces of various sensors −Programmable sensor clock output −Maximum input resolution: 2304 x 1296
- Output −6-/8-bit LCD output −BT.656/BT.1120 output 

### Audio Interfaces

- Integrated audio codec, supporting 16-bit audio input and output
- Dual MIC/line-in input
- Mono line-out output
- I2S interface for connecting to external audio codec

### Peripheral Interfaces

- POR
- Integrated high-precision RTC
- Integrated 2-channel LSADC
- Three UART interfaces
- I2C, SPI, and GPIO interfaces
- Four PWM interfaces
- One SDIO 2.0 interface and one SD 2.0 card interface
- One USB 2.0 host/device port
- PMC standby control unit

### External Memory Interfaces

- SDRAM interface −Built-in 512 Mb DDR2 
- SPI NOR flash interface−1-/2-/4-line mode−Maximum capacity: 256 MB
- SPI NAND flash interface−1-/2-/4-line mode −Maximum capacity: 1 GB
- eMMC 4.5 interface −4-bit data width

### Boot

- Booting from the SPI NOR flash memory, SPI NAND flash memory, or eMMC
- Secure boot

### SDK

- Huawei LiteOS/Linux-4.9-based SDK
- High-performance H.264 PC decoding library
- High-performance H.265 PC, Android, and iOS decoding libraries 

### Physical Specifications

- Power consumption−Typical power consumption in the 1080P30/3M20 scenario: 700 mW
- Operating voltages −0.9 V core voltage −3.3 V I/O voltage (±10%) −1.8 V SDRAM interface voltage
- Packaging −9 mm x 9 mm, 88 pins, 0.35 mm ball pitch, QFN package


![functional-block-diagram](https://raw.githubusercontent.com/4c0n/LscSmartConnectDoorbell/main/images/3518E-functional-block-diagram.png)


## More info

### MPP

*Media Processing Platform*

This the part of the SoC that is responsible for handling the audio and video data.

It consist out of several components:

| Abbreviation | Name                       |
|--------------|----------------------------|
| vi           | Video Input                |
| ai           | Audio Input                |
| vo           | Video Output               |
| ao           | Audio Output               |
| vpss         | Video Processing SubSystem |
| vda          | Video Detection Analysis   |
| venc         | Video Encoder              |
| vdec         | Video Decoder              |
| aenc         | Audio Encoder              |
| adec         | Audio Decoder              |


These components need to be configured and bound together in order to establish a video or image.


![mpp-block-diagram](https://github.com/4c0n/LscSmartConnectDoorbell/blob/main/images/3518E-mpp-block-diagram.jpg)

#### VI

The video input device, also referred to as Dev0, receives its input from an ADC (analog digital converter) or from a sensor.
It supports: ITU-R BT656/601/1120 interface or Digital Camera interface, MIPI Rx (including MIPI interface, LVDS interface and HISPI interface).

It is possible to connect `vi` directly to `venc`, in that case `vi` would be in offline mode and write its data to the DDR2 RAM first.
When `vi` is connected to `vpss`, `vi` is in online mode and streams its data directly to `vpss` without writing it to the DDR2 RAM.

**Connections:**

| Component | in/out |
|-----------|--------|
| vo        | out    |
| vpss      | out    |
| venc      | out    |

#### VPSS

VPSS (Video Process Sub-System) supports unified pre-processing of an input image, such as denoising, de-interlacing, etc., and then zooms and sharpens each channel separately, and finally output many different resolutions image.

The specific image processing functions supported by the VPSS unit include FRC (Frame Rate Control), Crop, NR (Noise Reduce), LDC (Lens Distortion Correction), Rotate, Cover/Overlay, Scale, Mirror/Flip, Fish Eye, etc.

**Connections:**

| Component | in/out |
|-----------|--------|
| vi        | in     |
| vdec      | in     |
| vo        | out    |
| venc      | out    |

#### VENC

This module supports multiple real-time encoding, and each encoding is independent, the encoding protocol and encoding profile can be different. This module supports video encoding, and at the same time, it dispatches the Region module to superimpose and block the encoded image content.

The following encodings are supported:

| Codec |
|-------|
| H264  |
| H265  |
| JPEG  |
| MJPEG |

#### VDA

The Video Detection Analysis component gets its data from `vpss` and can perform a variety of analyses on it:

| Analysis                           | Abbreviation |
|------------------------------------|--------------|
| Motion Detection                   | Md           |
| Occlusion Detection                | Od           |
| Canny Edge Detection               | Canny        |
| Gaussian Mixture Model             | Gmm2         |
| Sobel Edge Detection               | Sobel        |
| *?? Lucas-Kanade Corner Detection* | St_Lk        |

**Full Datasheet**

**SDK**

Best place to download the SDK other than from Huawei:
https://dl.openipc.org/SDK/HiSilicon/Hi3516Ev200_16Ev300_18Ev300

You will have to become a backer of the OpenIPC project to get access, however they also have to go through a lot of trouble to be able to offer the amount of SDK downloads that they do.

It contains the base needed to produce a firmware and a toolchain for cross compiling binaries to run on the device.
It also includes many useful examples, which provide a lot of information on how to setup, configure and use the MPP components.