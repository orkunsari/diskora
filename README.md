# Diskora

Disk health, imaging and data recovery for **Windows and Linux**: desktop app plus the `ds` command-line tool.

This repository holds the installers and release notes only. Diskora is closed-source software under the [license](LICENSE.txt) in this repository.

**[Download the latest release](https://github.com/orkunsari/diskora/releases/latest)** · **[Diskora Pro: $29, one-time](https://orkunsari.github.io/diskora/pro/)** · **[Website](https://orkunsari.github.io/diskora/)**

## Free and Pro

Everything that only reads is free:

- disk list, SMART / NVMe health and history, surface test, BLAKE3 hash, partition table
- every scan (deleted files, signature carving, lost partitions) with preview

Pro (one-time purchase, one key for 2 computers) unlocks the actions that save or change data:

- saving recovered files: FAT, exFAT, NTFS, ext2/3/4, HFS+, APFS, Btrfs, XFS
- imaging a failing disk (resumable, bad areas last) and disk-to-disk clone
- writing an image to a disk
- partition create / delete / resize / move / copy, format, secure wipe, system migration

`--dry-run`, undoing a change from its `.dsbak` backup (`ds part restore`) and finishing an interrupted move (`ds part resume-move`) are always free. A running job is never stopped by the license check.

## Install

**Linux (Debian, Ubuntu and derivatives, glibc 2.35 or newer):**

```
sudo apt install ./Diskora_<version>_amd64.deb
```

This also installs the `ds` command (`/usr/bin/ds`). Linux packages do not update themselves: install the new `.deb` from this page.

**Windows 10 / 11:** run `Diskora_<version>_x64-setup.exe`. The installer is not code-signed yet, so SmartScreen shows "Windows protected your PC": choose **More info → Run anyway**. Check the file against `SHA256SUMS` first. The Windows app offers new versions itself.

## Activate Pro

Your license key (`DSKR-...`) arrives by email right after purchase. Paste it into the app (the **Pro** button), or run:

```
ds license activate <KEY>
ds license status
ds license deactivate      # to move the key to another computer
```

Activation needs the internet once; after that Pro works offline. You can also free a seat from the Polar customer portal.

## Safety

- On a failing disk, image first and recover from the image. Every read wears a failing disk further.
- Every partition change shows the plan, asks you to type the target's name, and backs up the bytes it overwrites to a `.dsbak` file.
- Formatting cannot be undone from a backup. Image important data first.
- Early release (0.x). Keep backups of anything that matters.

## Privacy

No telemetry. Diskora makes network requests in two places only:

1. **Pro license (Polar, polar.sh, USA):** activation sends the license key, a random ID made for this installation and the app version. After that the key is re-checked at most once every 30 days when a Pro job starts or the app opens. No computer name, user name, disk model, serial number or file information is sent. Without a license there are no license requests.
2. **Update check (desktop app):** reads `latest.json` from GitHub. GitHub sees your IP address and the usual request headers. Turn it off with "Check for new version" in the left menu.

Your disks, files and recovered data never leave your computer.

## Support

<diskora.support@gmail.com>. Please include the output of `ds --version` and, for a problem with a disk, `ds list`.

---

## Türkçe

Diskora; Windows ve Linux için disk sağlığı, imaj alma ve veri kurtarma uygulamasıdır. Okuyan her şey (SMART, yüzey testi, tüm taramalar ve önizleme) ücretsizdir. Tek seferlik Pro lisansı; kurtarılan dosyaları kaydetmeyi, imaj almayı, kopyalamayı, bölüm işlemlerini, biçimlendirmeyi ve güvenli silmeyi açar. Bir anahtar 2 bilgisayarda çalışır.

- Pro (29 $, tek seferlik): https://orkunsari.github.io/diskora/pro/#tr · Site: https://orkunsari.github.io/diskora/tr/
- Kurulum: Linux'ta `sudo apt install ./Diskora_<sürüm>_amd64.deb`. Windows'ta kurulum dosyası henüz imzalı değil; SmartScreen uyarısında **Ek bilgi → Yine de çalıştır**.
- Etkinleştirme: e-postayla gelen `DSKR-...` anahtarını uygulamadaki **Pro** düğmesine yapıştırın ya da `ds license activate <ANAHTAR>` çalıştırın.
- Gizlilik: Telemetri yok. Yalnız lisans doğrulaması (Polar, ABD) ve masaüstü uygulamasının sürüm denetimi (GitHub) ağa çıkar. Disk ve dosya verisi bilgisayarınızdan çıkmaz.
- Destek: diskora.support@gmail.com
