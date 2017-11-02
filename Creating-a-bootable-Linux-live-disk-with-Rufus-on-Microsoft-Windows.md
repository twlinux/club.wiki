## Background

A Linux Live installation media is any external disk that can be booted into to run a user session or install the operating system.

## Preparation

Before following this guide, download your Linux ISO image. Most USB flash drives with more than 2 GB capacity should work. If the flash drive is not empty, back up the files to a safe location as **all content on the flash drive will be overwritten.** You probably don't care about these [warnings](#usually-unimportant-warnings-you-can-most-likely-ignore).

<details><summary><strong>Usually unimportant warnings you can most likely ignore</strong></summary>

Most other online guides will urge you to verify download integrity with a checksum, though this is most largely unnecessary if you have a stable and secure internet connection. Rufus 2.17 method only works with images that have a bootloader; most popular distros are fine. 

You can use any kind of disk, like a CD, though it's not recommended. Once you burn a CD you can't reuse it. 

After flashing your USB with a live image, you must recreate the partition table and make a FAT32 partition to restore its original function as a storage device.

</details>

## Procedure

#### 1. Download the latest version of Rufus
![download Rufus screenshot](https://github.com/jennydaman/twlinux/blob/master/wiki_assets/create_usb_w_rufus/0-rufus-download-page.png)
Link: https://rufus.akeo.ie/

#### 2. Launch Rufus from Windows File Explorer.
![Rufus in Explorer](https://github.com/jennydaman/twlinux/blob/master/wiki_assets/create_usb_w_rufus/1-explorer.png)

#### 3. Click on this icon to select your ISO image file. 

![Select ISO icon](https://github.com/jennydaman/twlinux/blob/master/wiki_assets/create_usb_w_rufus/2-select-image-icon.png)

#### 4. Select your ISO image file.

![Choose image from Windows Explorer](https://github.com/jennydaman/twlinux/blob/master/wiki_assets/create_usb_w_rufus/3-choose-image.png)

#### 5. Change the mode to DD.

![Change mode](https://github.com/jennydaman/twlinux/blob/master/wiki_assets/create_usb_w_rufus/4-select-dd-mode.png)

The final settings should look something like this: 

![Final settings](https://github.com/jennydaman/twlinux/blob/master/wiki_assets/create_usb_w_rufus/4.5-final-settings.png)

Verify these settings. If you have multiple flash drives plugged in, writing to the wrong disk will cause permanent data loss. 

#### 6. Click `Start` and `Confirm`

![Confirm Rufus](https://github.com/jennydaman/twlinux/blob/master/wiki_assets/create_usb_w_rufus/5-confirm.png)
![Rufus writing](https://github.com/jennydaman/twlinux/blob/master/wiki_assets/create_usb_w_rufus/6-writing.png)

#### 7. Depending on your specs, this could take a long time. For me, burning the Ubuntu 17.04 ISO (1.6 GB) took less than three minutes. 

![Rufus done](https://github.com/jennydaman/twlinux/blob/master/wiki_assets/create_usb_w_rufus/7-done.png)

#### 8. Eject the USB flash drive. 

![Eject USB](https://github.com/jennydaman/twlinux/blob/master/wiki_assets/create_usb_w_rufus/8-eject.png)

