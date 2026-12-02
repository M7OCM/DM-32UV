# DM-32UV
Archive of Baofeng CPS, firmware and software for the Baofeng DM-32UV DMR radio.

It should be noted that the CPS is extremely buggy, even the latest, and the various firmware revisions are too, some features do not work.

Latest firmware for original hardware ends in 049 the digital record function is back and standard 50K CSV contacts. The previous Baofeng 'test' firmware 048 has no record function, however CSV contacts increased from 50K to 150K. The record function was removed to facilitate additional CSV memory in this version.

There are many firmware versions I have not discovered and I am interested in hearing from anyone that can share early test firmware or CPS not listed herein.

Boards used (list not complete):

HR Vocoder DM-32UV and early non HRV DM-32UV PCB
- DM32_UV_V1.2 2024-08-05

Common DM-32UV PCB revision only
- DM32_UV_V1.4 2024-12-20

Note: later boards (2025 onwards) may well differ.

Update: a new hardware version is in circulation which differs from the original (FD6818 RF chip replaced by FD6818B). Seek advice (before modding custom firmware) if your DM-32 serial number starts with 26 - late summer (year 2026) models it would seem. Radio Foundrys Facebook (Private Group) has more info on that. I have two DM-32s that start with 26 but their confirmed old hardware (go figure). The stickers A6/DM and 96/ZXY indicate old hardware), if different (or it is DM-B/ZXY-G) it's likely new hardware running DM32.....50 firmware designed especially for it. See Firmware files for the back up.

Recent (well, they were at the time!) case revisions: new display screen which has a small bezel border; earlier models had a wider bezel which blocked the edges of the display - good improvement Baofeng!

- [CPS](https://github.com/M7OCM/DM-32UV/tree/CPS)
- [DM-32UV Firmware and Flash Dump Tool](https://github.com/M7OCM/DM-32UV/tree/DM-32UV-Firmware-(most-common))
- [DM-32UV HR Vocoder Firmware](https://github.com/M7OCM/DM-32UV/tree/HR-Vocoder-DM-32UV-Firmware)
- [Software](https://github.com/M7OCM/DM-32UV/tree/DM-32UV-Software-(Record-%26-PoP))
- [Firmware Mods](https://github.com/M7OCM/DM-32UV/tree/Mods)
- [Official Baofeng Downloads](https://github.com/M7OCM/DM-32UV/tree/Official-Baofeng-downloads)

Many thanks to RA4FHE for his research, experimentation and [OpenDM32](http://infotex58.ru/)

In the footsteps of RA4FHE, additional developers have been busily creating custom firmware for the DM-32UV - in addition to FM and DMR, new digital modes have been added, these include: M17, P25, NXDN, Fusion and D-Star. Their all in beta development so not all features are available at the time of writing, suffice to say they add additional capabilities over stock, such as FM and DMR APRS and satellite tracking with Doppler compensation, so well worth a look. Just backup before trying anything. 

The main protagonists as of November 2026:

[OpenGD77](https://radio.xreflector.es/index.php/2026/07/06/opengd77-ya-incorpora-soporte-para-el-baofeng-dm-32/?fbclid=IwY2xjawS6_zFleHRuA2FlbQIxMABicmlkETFOWEJHaEdKZDFtSWQycGRIc3J0YwZhcHBfaWQQMjIyMDM5MTc4ODIwMDg5MgABHrguIhiQ-fHn_tswpKupBWT0pcD5_ufM5lB455ppj7whfVFvAsaMGEBQL2mv_aem_77rf-F2dDzfDY3ec4J8ajQ)

[OpenDMR](https://github.com/va3bpf/OpenDMR/releases)

[Radio Foundry](https://radiofoundry.org/)

... plus a plethora of repo forks! 2027 is looking rather exciting!

[Join the discussion](https://github.com/M7OCM/DM-32UV/discussions)

73

M7OCM
