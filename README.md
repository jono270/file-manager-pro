# File Manager Pro for Flipper Zero

File Manager Pro is a standalone file manager for **Flipper Zero running Momentum firmware**. Browse and organize files on your SD card, inspect storage, find duplicates, and receive files from a phone over Bluetooth LE.

![File Manager Pro screen overview](overview.png)

## Download

- [Download the Flipper app](file_manager_pro.fap)
- [Download the phone sender](fmp_receive.html)
- [Download the full source, documentation, and screenshots](File_Manager_Pro_Flipper_Zero.zip)

## Features

- Browse, search, copy, move, rename, and organize files and folders.
- Select multiple items for batch operations, with conflict prompts and a recycle bin.
- Analyze storage and find duplicate files.
- View text and hexadecimal data, edit supported text files, and manage favorites and shortcuts.
- Receive files from a phone into the folder open on the Flipper using the included Bluetooth LE sender page.

## Install

1. Download `file_manager_pro.fap` and copy it to `SD Card/apps/Tools/` using qFlipper or an SD card reader.
2. On the Flipper, open **Apps → Tools → File Manager Pro**.
3. Use compatible Momentum firmware. This build targets Flipper Zero API 87.1; other firmware versions may require a compatible build.

## Receive files from a phone

1. Copy `fmp_receive.html` to your phone and open it in a browser that supports Web Bluetooth, such as Chrome or Edge on Android. Safari and Firefox do not support the required Web Bluetooth feature.
2. Open the destination folder in File Manager Pro. Hold **OK**, choose **More… → Receive from Phone**, and follow the on-screen pairing instructions.
3. Connect on the phone page, choose files, and send them. Existing filenames are kept by adding a number to the new filename.

![Phone sender, connected and sending](phone_page_busy.png)

![Phone sender, idle](phone_page_idle.png)

The sender and Bluetooth transfer have been tested with host simulations; **the project documentation says they have not yet been tested on a physical Flipper**. Bluetooth support and transfer capability can vary by phone and browser. Test with nonessential files first.

## Source and testing

The ZIP contains the source code, build manifest, tests, technical documentation, and 65 rendered app screenshots. The project's recorded host test run reports 6,286 checks passing, and the FAP was built against the Momentum SDK. Screenshots are rendered previews, not photos of a physical Flipper.

This app runs independently and does not replace the stock file browser.

## License

This project is licensed under the [GNU General Public License v3.0](LICENSE).
