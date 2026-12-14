# QOCAST

**QO-100 DATV transmit and receive console for Windows, controlled from your browser**, by HB9IIU.

QOCAST sends DVB-S2 video to the QO-100 satellite with an **ADALM-Pluto** or a
**FISHBall** (Tezuka firmware), and shows what comes back with one or two receivers.
Everything is on one page. Nothing to install: unzip and start.

![QOCAST main page](images/screenshot.png)

## QOCAST Plus

Have a **FISHBall 7020**? Try **[QOCAST Plus](https://github.com/HB9IIU/QOCAST-Plus)**: one FISHBall both transmits and receives, so no separate receiver is needed. It needs Tezuka firmware, an Ethernet connection, and your LNB on the receive input through a bias-T. It is an early release.

## What's new in 0.16.4

- Camera: new Zoom slider (1x to 4x), also while on air
- Camera: new Settings button (focus, exposure, white balance...)
- MiniTiouner Pro 2: fixed receiver 2 not working. Thank you Freddy ON1AVO for testing!
- Receivers: less delay after a hiccup in the signal

**Please note:** AV1 and H.266 are experimental and encoded by the processor, so they need a powerful PC. On a slower computer, tests take longer, the picture size is reduced, and the video may freeze. For everyday use, H.264 or H.265 is recommended.

Older versions: see the **[Releases](../../releases)** page.

## Settings that fit your picture

A fixed table of encoder settings only suits "average" pictures. A detailed film or
a busy camera scene can overflow the stream, and viewers see glitches.

So QOCAST **tests what you actually send** and adapts the settings to it:

- **Films:** the hardest parts of the film are tested at the first Start. The result
  is saved, so the next Start is immediate.
- **Camera, phone camera and OBS:** a 20-second test with your own scene.
- **On air:** QOCAST keeps watching and tells you if something is wrong.

## Features

- **Sources:** testcards with melody, your own pictures and slideshows with music,
  webcam, phone camera (iPhone with Moblin, Android with QOCAST Cam), OBS, video files
- **Spectrum:** the BATC wideband spectrum; click a free slot to transmit there,
  click a signal to receive it
- **Receive:** one or two receivers in the page; your own signal comes back while you transmit
- **Safe start:** the stream starts muted; the Pluto only transmits when you raise the TX power
- **Monitoring:** TX preview, signal health, live bitrate bar and Pluto RX spectrum
- **Extras:** overlays (callsign, locator, time, scrolling text), sound sync by clapping,
  beacon calibration, Local mode without the satellite, BATC chat
- **Any device:** also use it from a tablet or phone on your home network
- **Help page:** step-by-step setup inside QOCAST

## What you need

- **Windows 10 or 11**, 64-bit
- **ADALM-Pluto** or **FISHBall**, connected by USB or Ethernet, with one of these firmwares:
  - [PlutoDVB2](https://github.com/F5OEO/plutosdr-fw/releases) by F5OEO
  - [Tezuka](https://github.com/F5OEO/tezuka_fw) with the DATV modulator
    (Zynq 7020 boards, such as the FISHBall 7020)

  Only the official firmwares from these two links are supported.
- **An NVIDIA graphics card is recommended.** QOCAST is developed and tested with one.
  Intel graphics, AMD graphics or the processor alone also work, with less testing.
- **To receive (optional):** a MiniTiouner or PicoTuner with its Windows driver,
  or an RTL-SDR, and an LNB

## Getting started

1. Download `QOCast-Portable-x64.zip` from the **[Releases](../../releases)** page.
2. Unzip it to a folder you can write to, and run `QOCast.exe`.
3. The page opens in your browser. Enter your callsign, name and locator; QOCAST looks for your Pluto.
4. To end, press **Quit** at the top of the page.

**Updating:** unzip the new version, then copy the `data` folder from the old version into it.
It holds your settings, films, pictures and music.

**Other devices:** open `http://qocast.local:6969`. There is no password, so anyone on
your home network can open it.

## Antivirus warning

Some antivirus programs may flag or quarantine QOCAST files, because the application
is not digitally signed and not widely distributed
([Microsoft explains why](https://support.microsoft.com/en-us/windows/security/threat-malware-protection/smart-app-control-frequently-asked-questions)).

If this happens, make sure you downloaded QOCAST from this page, check the detection,
then restore the file and restart QOCAST. You can also
[report the false positive](https://learn.microsoft.com/en-us/defender-xdr/submission-guide).

## Credits

- **Evariste F5OEO** for the Pluto firmware
- **Tom ZR6TG** for OpenTuner, whose tuner code QOCAST uses
- **Rudy DH1RK** for his OpenTuner AV1 converter, which the receivers use to show AV1. Thank you!
- **OnAir** (adswill) for the receiver code that DATVision builds on
- **F1EJP** for DATV-Easy, the reference for the encoder settings
- **BATC** for the wideband spectrum and chat
- **AMSAT-DL** and everyone who keeps QO-100 running
- **Jochem PE0JHM**, **Peter PF2A** and **Freddy ON1AVO** for testing and valuable feedback

## Licences and source code

QOCAST includes FFmpeg (GPL build with x264, x265, VVenC, SVT-AV1 and dav1d, without
fdk-aac), TSDuck and the Varela Round font. The licences are in the `licenses` folder.

- Tuner service (code from OpenTuner, GPLv3):
  [QOCAST-OpenTuner](https://github.com/HB9IIU/QOCAST-OpenTuner)
- AV1 converter by DH1RK: GPLv3
- RTL-SDR receiver, datvrx and rtl_iq (GPLv3):
  [DATVision](https://github.com/HB9IIU/DATVision), built on [OnAir](https://github.com/adswill/OnAir)

73 from HB9IIU!
