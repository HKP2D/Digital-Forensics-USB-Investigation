# Lab Reproduction Procedure

These steps create and investigate fictional evidence in a newly created image file. Do not substitute a physical disk or an existing evidence image in the preparation commands. Hashes and timestamps will differ on a newly generated image, and metadata addresses should be confirmed with fls before extraction.

## Prepare a new image

Run in Kali with Autopsy and The Sleuth Kit installed:

```bash
command -v autopsy
command -v fls
command -v icat
mkdir -p ~/forensics-lab
cd ~/forensics-lab
mkfs.fat -C -F 16 -n CYBERLAB evidence.img 32768
ls -lh evidence.img
mkdir -p usb-mount
sudo mount -o loop,uid=$(id -u),gid=$(id -g) evidence.img usb-mount
findmnt -M "$PWD/usb-mount"
```

Confirm the successful loop mount before writing the training files. The following creates only synthetic data in that mount:

```bash
echo "CYBERLAB TRAINING - Internal Project Report" > usb-mount/REPORT.TXT
sleep 2
echo "$(date -Is) SIMULATED EVENT: Internal report copied to USB" > usb-mount/ACCESS.LOG
sleep 2
echo "SIMULATED TRANSFER NOTE: Report copied without authorization." > usb-mount/TRANSFER.TXT
sha256sum usb-mount/TRANSFER.TXT | tee original-file.sha256
ls -l usb-mount/
```

Delete only the note that was deliberately created for the exercise, then unmount the fixture. Confirm unmount succeeds before proceeding to preservation.

```bash
rm usb-mount/TRANSFER.TXT
ls -l usb-mount/
sudo umount usb-mount
sha256sum evidence.img | tee evidence.sha256
cp evidence.img working.img
chmod a-w evidence.img working.img
sha256sum evidence.img working.img
```

## Examine and recover

```bash
fls -r working.img
fls -d working.img
```

The observed metadata address for the deleted file in this lab was 6 and the log was 5. Confirm these addresses in the current image before running commands that use them.

```bash
icat -r working.img 6 > recovered-transfer.txt
cat recovered-transfer.txt
cat original-file.sha256
sha256sum recovered-transfer.txt
awk '{print $1 "  recovered-transfer.txt"}' original-file.sha256 | sha256sum -c -
istat working.img 6
icat working.img 5
```

Select the timestamp interpretation appropriate to the fixture. For this lab, UTC was supported by the controlled creation sequence and the simulated log's explicit offset.

```bash
istat -z UTC working.img 6
fls -r -z UTC -m / working.img > timeline.body
mactime -b timeline.body -z UTC -d > timeline.csv
grep -E 'REPORT.TXT|ACCESS.LOG|RANSFER.TXT' timeline.csv
```

## Review with Autopsy

```bash
mkdir -p ~/forensics-lab/autopsy-cases
autopsy -d ~/forensics-lab/autopsy-cases
```

Open the local Autopsy interface at `http://localhost:9999/autopsy` in Kali and leave the server terminal running.

1. Create case CyberLab_USB_001 with investigator HKP.
2. Add host CyberLab_USB with the host timezone set to UTC and time skew 0.
3. Add the working image at /home/kali/forensics-lab/working.img. Select the volume/partition image type and copy it into the evidence locker.
4. Select the image hash calculation and verification options. Set the logical mount label to U: and leave the detected filesystem as FAT16.
5. Analyze the volume. Open File Analysis and select the deleted _RANSFER.TXT entry to view its recovered content.
6. Review the written/created times and metadata address.

Finally, open a second terminal and verify the source, working and imported images:

```bash
cd ~/forensics-lab
sha256sum -c evidence.sha256
sha256sum evidence.img working.img autopsy-cases/CyberLab_USB_001/CyberLab_USB/images/working.img
```

The expected outcome is a successful original checksum verification and matching image digests. Close the case and stop the local Autopsy server when finished.
