<p align="center"><img src="screenshots/logo.png" alt="BurnAware 2026 logo" width="96"></p>
<h1 align="center">BurnAware 2026</h1>
<p align="center">Optical disc burning suite for Windows that writes CD, DVD, Blu-ray, M-Disc and BDXL media and builds ISO images</p>
<p align="center">
  <img alt="License" src="https://img.shields.io/badge/license-GPL-3.0-blue">
  <img alt="Windows" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6">
  <img alt="Version" src="https://img.shields.io/badge/version-19.7-informational">
</p>

<p align="center"><a href="#screenshots">Screenshots</a> · <a href="#features">Features</a> · <a href="#how-to-install">How to install</a> · <a href="#requirements">Requirements</a> · <a href="#faq">FAQ</a></p>

<p align="center">
  <a href="https://software-expert.cc/download_burnaware-2026"><img src="screenshots/btn_download.png" alt="Install on Windows" width="420"></a>
</p>

BurnAware 2026 is the current Windows release of the Burnaware disc burning suite, version 19.7, published on 3 December 2026. It covers the everyday optical jobs in one window: data, audio and video discs, ISO images, bootable media, multisession discs, disc spanning, and copying or verifying a disc that is already burned. Media support reaches CD, DVD, Blu-ray, double layer, M-Disc and BDXL at 100 GB.

Version 19.7 adds a DVD-Video menu generator, refreshes the burning SDK and improves CD-Text handling and logging. The app ships in three editions, Free, Premium and Professional, and the paid tiers unlock the 64-bit build, the built-in video converter for DVD-Video, disc spanning, data recovery and audio grabbing, plus the console burner for batch jobs. This repository covers the Windows builds: requirements, features, install steps and a short FAQ.

## Screenshots

![BurnAware Professional with an Audio CD project open, showing the track list, lengths and the source files](screenshots/burnaware-2026-1.png)

![BurnAware task menu listing Data Disc, Boot Disc, Span Disc and Copy Disc entries](screenshots/burnaware-2026-2.png)

<p align="center">
  <a href="https://software-expert.cc/download_burnaware-2026"><img src="screenshots/btn_download.png" alt="Install on Windows" width="420"></a>
</p>

## Features


- **Data, audio and video discs:** One task per disc type: data discs with multisession support, Audio CDs with CD-Text, and Video DVD or Blu-ray video projects.
- **ISO images:** Build an image from files and folders, burn an existing ISO or BIN file back to disc, or extract the contents of an image to disk without burning anything.
- **Bootable media:** The Boot Disc task writes a bootable CD or DVD from an image or from the current disc, with the emulation type selectable.
- **Disc spanning:** Large backup sets are split across several discs automatically, with the volume set continued on the next disc when the first fills up.
- **Disc copying and verification:** Copy data or audio discs directly between drives, or save a disc to an ISO image first and burn copies from it. Verification reads the written sectors back afterwards.
- **Data recovery and audio grabbing:** Professional builds read files from damaged or partly unreadable discs, retrying bad sectors, and rip audio tracks from CDs to WAV, MP3, FLAC or OGG.
- **Video converter and DVD menus:** The bundled converter transcodes files to DVD-Video compliant MPEG-2 before authoring, and version 19.7 adds a menu generator for the disc's main screen.
- **M-Disc, BDXL and archival media:** Writers and media that support M-Disc, BDXL (up to 100 GB) and archival discs are detected and driven directly.
- **Console burner and Multiburn:** Professional builds add a command line burner for scheduled jobs and Multiburn, which writes the same image to several recorders at once.
- **High-DPI interface:** The interface scales on high-DPI monitors, ships in multiple languages, and works with Unicode file names.

## What's new in 19.7

- **Data, audio and video discs**
- **ISO images**
- **Bootable media**
- **Disc spanning**

## How to install

1. Download the installer behind the button above and run it. Pick the Free, Premium or Professional edition; the Free edition needs no key.
2. Start BurnAware. The task screen lists the jobs: Data Disc, Audio CD, Video DVD, ISO Image, Boot Disc, Copy Disc, Span Disc and the utility tasks.
3. Choose the task, press Add Files or Add Folder, and stack the files in the project pane. Multisession and boot options live in the same dialog.
4. Insert a blank disc or select an image file as the target, set the writing speed, and press Burn. Verification can be switched on before the burn starts.
5. For projects larger than the media, enable disc spanning and the app prompts for the next disc when the current one finishes.
6. Use Tools -> Utilities for disc reading, data recovery, audio grabbing and drive erasing. The console burner in Professional builds takes the same settings as command line arguments for scripted runs.

## Requirements

| Component | Supported | Preferred |
|---|---|---|
| Operating System | Windows 7, 8, 8.1, 10 or 11 (32-bit and 64-bit installers) | Windows 10/11 x64 with the 64-bit build |
| Processor | Any x86 or x64 CPU | Dual-core or better for HD video authoring |
| Memory (RAM) | 512 MB minimum | 2 GB or more when authoring DVD-Video |
| Graphics | No special hardware needed | Any display above 1024x768 |
| Disk Space | About 100 MB for the install, plus temporary space for images | Free space at least twice the size of the disc image being built |
| Optical Drive | CD, DVD or Blu-ray writer for physical burns | SATA writer with current firmware for BDXL and M-Disc media |

## Compatibility

- Windows 7 through Windows 11; 64-bit builds are in the Premium and Professional editions
- CD-R/RW, DVD-R/RW, DVD+R/RW, DVD-RAM, DVD+R DL, BD-R/RE, BDXL and M-Disc media with a matching writer
- ISO and BIN/CUE images; UDF, ISO9660 and Joliet file systems with advanced boot settings
- Command line burner and Multiburn for several recorders in Professional
- Multiple interface languages and full Unicode file name support
- Video converter feeding DVD-Video authoring from AVI, MP4, MKV and similar inputs

## FAQ

<details>
<summary>Is BurnAware free?</summary>

There is a free edition that burns data, audio and video discs and handles ISO images without a time limit. Premium and Professional are paid and add the 64-bit build, video converter, disc spanning, data recovery, the console burner and Multiburn. This repository documents the release and links to our own page rather than hosting installers.

</details>

<details>
<summary>Will it burn M-Disc and BDXL?</summary>

Yes, when the writer and the media both support them. Detection is automatic; if the drive does not report the media type the burn dialog will not offer the combination.

</details>

<details>
<summary>How do I make a bootable disc?</summary>

Use the Boot Disc task and point it at the ISO image or the disc you want to copy. The emulation type (floppy, hard disk, no emulation) is set in the advanced options of that dialog.

</details>

<details>
<summary>The burn fails at the end or verification fails. Why?</summary>

Usually media quality or write speed. Drop the speed to 8x or lower, try a different brand of disc, update the drive firmware and check the log from the last burn. Failing verification on the final sector points at the disc rather than the files.

</details>

<details>
<summary>Can I burn the same image to several drives?</summary>

In Professional editions, Multiburn writes one image to several recorders at once. The Free and Premium editions burn one target per job.

</details>

<details>
<summary>Does it need the internet?</summary>

No. Burning, image creation, copying and verification all work offline; the network is only used for licence activation and updates.

</details>

## Notes

Independent build. This Windows package was assembled by independent maintainers and is not an official release from the vendor named above. Product names and logos belong to their owners, and nothing here implies endorsement. The build is provided as is, without warranty of any kind.

<p align="center">
  <a href="https://software-expert.cc/download_burnaware-2026"><img src="screenshots/btn_download.png" alt="Install on Windows" width="420"></a>
</p>


*Search tags: burnaware 2026 · burnaware 2026 free download · burnaware 2026 full version · burnaware 2026 offline installer · burnaware 2026 windows 11 · burnaware 2026 windows 10 · burnaware 2026 setup · burnaware 2026 x64*

## Credits

This guide and its screenshots were prepared by independent maintainers. Windows is a trademark of Microsoft Corporation. All product names, logos, and brands are property of their respective owners.

## License

Released under the GPL-3.0 License. Copyright (c) 2026 Owen Hargreaves.
