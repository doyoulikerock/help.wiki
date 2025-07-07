```


root@phcc1000:~/ap.libavsys# pactl list cards
카드 #0
        이름: alsa_card.pci-0000_01_00.0
        드라이버: module-alsa-card.c
        소유자 모듈: 4
        속성:
                alsa.card = "2"
                alsa.card_name = "00 Pro Capture HDMI 4K"
                alsa.long_card_name = "00 Pro Capture HDMI 4K"
                alsa.driver_name = "ProCapture"
                device.bus_path = "pci-0000:01:00.0"
                sysfs.path = "/devices/pci0000:00/0000:00:01.1/0000:01:00.0/sound/card2"
                device.bus = "pci"
                device.vendor.id = "1cd7"
                device.vendor.name = "Nanjing Magewell Electronics Co., Ltd."
                device.product.id = "0012"
                device.string = "2"
                device.description = "00 Pro Capture HDMI 4K"
                module-udev-detect.discovered = "1"
                device.icon_name = "audio-card-pci"
        프로파일:
                input:stereo-fallback: 스테레오 입력 (sinks: 0, sources: 1, priority: 51, available: 예)
                input:multichannel-input: 멀티채널 입력 (sinks: 0, sources: 1, priority: 1, available: 예)
                off: 끄기 (sinks: 0, sources: 0, priority: 0, available: 예)
        활성 프로파일: input:stereo-fallback
        포트:
                analog-input: 아날로그 입력 (priority: 10000, latency offset: 0 usec)
                        프로파일 부분: input:stereo-fallback
                multichannel-input: 다채널 입력 (priority: 0, latency offset: 0 usec)
                        프로파일 부분: input:multichannel-input

카드 #1
        이름: alsa_card.pci-0000_06_00.0
        드라이버: module-alsa-card.c
        소유자 모듈: 5
        속성:
                alsa.card = "3"
                alsa.card_name = "00 Pro Capture HDMI"
                alsa.long_card_name = "00 Pro Capture HDMI"
                alsa.driver_name = "ProCapture"
                device.bus_path = "pci-0000:06:00.0"
                sysfs.path = "/devices/pci0000:00/0000:00:02.1/0000:02:00.2/0000:03:08.0/0000:06:00.0/sound/card3"
                device.bus = "pci"
                device.vendor.id = "1cd7"
                device.vendor.name = "Nanjing Magewell Electronics Co., Ltd."
                device.product.id = "0004"
                device.string = "3"
                device.description = "00 Pro Capture HDMI"
                module-udev-detect.discovered = "1"
                device.icon_name = "audio-card-pci"
        프로파일:
                input:stereo-fallback: 스테레오 입력 (sinks: 0, sources: 1, priority: 51, available: 예)
                input:multichannel-input: 멀티채널 입력 (sinks: 0, sources: 1, priority: 1, available: 예)
                off: 끄기 (sinks: 0, sources: 0, priority: 0, available: 예)
        활성 프로파일: input:stereo-fallback
        포트:
                analog-input: 아날로그 입력 (priority: 10000, latency offset: 0 usec)
                        프로파일 부분: input:stereo-fallback
                multichannel-input: 다채널 입력 (priority: 0, latency offset: 0 usec)
                        프로파일 부분: input:multichannel-input

카드 #2
        이름: alsa_card.pci-0000_08_00.1
        드라이버: module-alsa-card.c
        소유자 모듈: 6
        속성:
                alsa.card = "0"
                alsa.card_name = "HD-Audio Generic"
                alsa.long_card_name = "HD-Audio Generic at 0xfcb88000 irq 69"
                alsa.driver_name = "snd_hda_intel"
                device.bus_path = "pci-0000:08:00.1"
                sysfs.path = "/devices/pci0000:00/0000:00:08.1/0000:08:00.1/sound/card0"
                device.bus = "pci"
                device.vendor.id = "1002"
                device.vendor.name = "Advanced Micro Devices, Inc. [AMD/ATI]"
                device.product.id = "1637"
                device.string = "0"
                device.description = "HD-Audio Generic"
                module-udev-detect.discovered = "1"
                device.icon_name = "audio-card-pci"
        프로파일:
                output:hdmi-stereo: Digital Stereo (HDMI) 출력 (sinks: 1, sources: 0, priority: 38668, available: 예)
                output:hdmi-stereo-extra1: Digital Stereo (HDMI 2) 출력 (sinks: 1, sources: 0, priority: 5700, available: 아니요)
                output:hdmi-surround-extra1: Digital Surround 5.1 (HDMI 2) 출력 (sinks: 1, sources: 0, priority: 600, available: 아니요)
                output:hdmi-surround71-extra1: Digital Surround 7.1 (HDMI 2) 출력 (sinks: 1, sources: 0, priority: 600, available: 아니요)
                output:hdmi-stereo-extra2: Digital Stereo (HDMI 3) 출력 (sinks: 1, sources: 0, priority: 5700, available: 아니요)
                output:hdmi-surround-extra2: Digital Surround 5.1 (HDMI 3) 출력 (sinks: 1, sources: 0, priority: 600, available: 아니요)
                output:hdmi-surround71-extra2: Digital Surround 7.1 (HDMI 3) 출력 (sinks: 1, sources: 0, priority: 600, available: 아니요)
                output:hdmi-stereo-extra3: Digital Stereo (HDMI 4) 출력 (sinks: 1, sources: 0, priority: 5700, available: 아니요)
                output:hdmi-surround-extra3: Digital Surround 5.1 (HDMI 4) 출력 (sinks: 1, sources: 0, priority: 600, available: 아니요)
                output:hdmi-surround71-extra3: Digital Surround 7.1 (HDMI 4) 출력 (sinks: 1, sources: 0, priority: 600, available: 아니요)
                off: 끄기 (sinks: 0, sources: 0, priority: 0, available: 예)
        활성 프로파일: output:hdmi-stereo
        포트:
                hdmi-output-0: HDMI / DisplayPort (priority: 5900, latency offset: 0 usec, available)
                        속성:
                                device.icon_name = "video-display"
                                device.product.name = "SyncMaster"
                        프로파일 부분: output:hdmi-stereo
                hdmi-output-1: HDMI / DisplayPort 2 (priority: 5800, latency offset: 0 usec, not available)
                        속성:
                                device.icon_name = "video-display"
                        프로파일 부분: output:hdmi-stereo-extra1, output:hdmi-surround-extra1, output:hdmi-surround71-extra1
                hdmi-output-2: HDMI / DisplayPort 3 (priority: 5700, latency offset: 0 usec, not available)
                        속성:
                                device.icon_name = "video-display"
                        프로파일 부분: output:hdmi-stereo-extra2, output:hdmi-surround-extra2, output:hdmi-surround71-extra2
                hdmi-output-3: HDMI / DisplayPort 4 (priority: 5600, latency offset: 0 usec, not available)
                        속성:
                                device.icon_name = "video-display"
                        프로파일 부분: output:hdmi-stereo-extra3, output:hdmi-surround-extra3, output:hdmi-surround71-extra3

카드 #3
        이름: alsa_card.pci-0000_08_00.6
        드라이버: module-alsa-card.c
        소유자 모듈: 7
        속성:
                alsa.card = "1"
                alsa.card_name = "HD-Audio Generic"
                alsa.long_card_name = "HD-Audio Generic at 0xfcb80000 irq 70"
                alsa.driver_name = "snd_hda_intel"
                device.bus_path = "pci-0000:08:00.6"
                sysfs.path = "/devices/pci0000:00/0000:00:08.1/0000:08:00.6/sound/card1"
                device.bus = "pci"
                device.vendor.id = "1022"
                device.vendor.name = "Advanced Micro Devices, Inc. [AMD]"
                device.product.id = "15e3"
                device.product.name = "Family 17h (Models 10h-1fh) HD Audio Controller"
                device.string = "1"
                device.description = "Family 17h (Models 10h-1fh) HD Audio Controller"
                module-udev-detect.discovered = "1"
                device.icon_name = "audio-card-pci"
        프로파일:
                input:analog-stereo: 아날로그 스테레오 입력 (sinks: 0, sources: 1, priority: 32833, available: 예)
                output:analog-stereo: 아날로그 스테레오 출력 (sinks: 1, sources: 0, priority: 39268, available: 예)
                output:analog-stereo+input:analog-stereo: 아날로그 양방향 스테레오 (sinks: 1, sources: 1, priority: 39333, available: 예)
                output:analog-surround-21: 아날로그 서라운드 2.1 출력 (sinks: 1, sources: 0, priority: 34068, available: 예)
                output:analog-surround-21+input:analog-stereo: 아날로그 서라운드 2.1 출력 + 아날로그 스테레오 입력 (sinks: 1, sources: 1, priority: 34133, available: 예)
                output:analog-surround-40: 아날로그 서라운드 4.0 출력 (sinks: 1, sources: 0, priority: 33968, available: 예)
                output:analog-surround-40+input:analog-stereo: 아날로그 서라운드 4.0 출력 + 아날로그 스테레오 입력 (sinks: 1, sources: 1, priority: 34033, available: 예)
                output:analog-surround-41: 아날로그 서라운드 4.1 출력 (sinks: 1, sources: 0, priority: 34068, available: 예)
                output:analog-surround-41+input:analog-stereo: 아날로그 서라운드 4.1 출력 + 아날로그 스테레오 입력 (sinks: 1, sources: 1, priority: 34133, available: 예)
                output:analog-surround-50: 아날로그 서라운드 5.0 출력 (sinks: 1, sources: 0, priority: 33968, available: 예)
                output:analog-surround-50+input:analog-stereo: 아날로그 서라운드 5.0 출력 + 아날로그 스테레오 입력 (sinks: 1, sources: 1, priority: 34033, available: 예)
                output:analog-surround-51: 아날로그 서라운드 5.1 출력 (sinks: 1, sources: 0, priority: 34068, available: 예)
                output:analog-surround-51+input:analog-stereo: 아날로그 서라운드 5.1 출력 + 아날로그 스테레오 입력 (sinks: 1, sources: 1, priority: 34133, available: 예)
                output:iec958-stereo: 디지털 스테레오 (IEC958) 출력 (sinks: 1, sources: 0, priority: 38268, available: 예)
                output:iec958-stereo+input:analog-stereo: 디지털 스테레오 (IEC958) 출력 + 아날로그 스테레오 입력 (sinks: 1, sources: 1, priority: 38333, available: 예)
                off: 끄기 (sinks: 0, sources: 0, priority: 0, available: 예)
        활성 프로파일: output:analog-stereo+input:analog-stereo
        포트:
                analog-input-front-mic: 전면 마이크 (priority: 8500, latency offset: 0 usec, not available)
                        속성:
                                device.icon_name = "audio-input-microphone"
                        프로파일 부분: input:analog-stereo, output:analog-stereo+input:analog-stereo, output:analog-surround-21+input:analog-stereo, output:analog-surround-40+input:analog-stereo, output:analog-surround-41+input:analog-stereo, output:analog-surround-50+input:analog-stereo, output:analog-surround-51+input:analog-stereo, output:iec958-stereo+input:analog-stereo
                analog-input-rear-mic: 후면 마이크 (priority: 8200, latency offset: 0 usec, available)
                        속성:
                                device.icon_name = "audio-input-microphone"
                        프로파일 부분: input:analog-stereo, output:analog-stereo+input:analog-stereo, output:analog-surround-21+input:analog-stereo, output:analog-surround-40+input:analog-stereo, output:analog-surround-41+input:analog-stereo, output:analog-surround-50+input:analog-stereo, output:analog-surround-51+input:analog-stereo, output:iec958-stereo+input:analog-stereo
                analog-input-linein: 라인 입력 (priority: 8100, latency offset: 0 usec, not available)
                        프로파일 부분: input:analog-stereo, output:analog-stereo+input:analog-stereo, output:analog-surround-21+input:analog-stereo, output:analog-surround-40+input:analog-stereo, output:analog-surround-41+input:analog-stereo, output:analog-surround-50+input:analog-stereo, output:analog-surround-51+input:analog-stereo, output:iec958-stereo+input:analog-stereo
                analog-output-lineout: 라인 출력 (priority: 9000, latency offset: 0 usec, available)
                        프로파일 부분: output:analog-stereo, output:analog-stereo+input:analog-stereo, output:analog-surround-21, output:analog-surround-21+input:analog-stereo, output:analog-surround-40, output:analog-surround-40+input:analog-stereo, output:analog-surround-41, output:analog-surround-41+input:analog-stereo, output:analog-surround-50, output:analog-surround-50+input:analog-stereo, output:analog-surround-51, output:analog-surround-51+input:analog-stereo
                analog-output-headphones: 헤드폰 (priority: 9900, latency offset: 0 usec, not available)
                        속성:
                                device.icon_name = "audio-headphones"
                        프로파일 부분: output:analog-stereo, output:analog-stereo+input:analog-stereo
                iec958-stereo-output: 디지털 출력 (S/PDIF) (priority: 0, latency offset: 0 usec)
                        프로파일 부분: output:iec958-stereo, output:iec958-stereo+input:analog-stereo
```