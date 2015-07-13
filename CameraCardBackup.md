# Camera Card Backup

**CURRENT VERSION: 0.2**

This script copies files from a camera card (e.g. Secure Digital, Compact Flash) to a directory in `~/Camera_Backup`.  For each file on the camera card is then checked against the copied version using an MD5SUM.

## Pre-requisites
* rsync
* md5sum

## Usage
`camera_card_backup.sh <camera_card_directory>`