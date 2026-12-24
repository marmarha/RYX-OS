# Running RYX OS

## VirtualBox (recommended for evaluation)

1. Download the ISO or all numbered ISO parts from Releases.
2. If split, follow the supplied merge instructions. Verify SHA-256 against the release checksum. On Windows use `Get-FileHash .\RYX-OS-V2.0-amd64.iso -Algorithm SHA256`.
3. Create a new Linux 64-bit VM. Enable hardware virtualization in firmware if required.
4. Start with 2 vCPUs, 4 GB RAM and a 25 GB disposable virtual disk.
5. Attach the ISO under Storage. Use NAT networking and VMSVGA graphics as starting settings.
6. Boot and select the live option. Allow time for graphical startup.
7. If graphics fail, try the recovery or safe graphics option if present.

## VMware / QEMU

Create an isolated x86-64 Linux VM, attach the ISO and boot from it. QEMU BIOS and UEFI boots were reported successful for V2.0. VMware compatibility is unverified.

## USB (experimental)

Use a reputable ISO imaging utility to write the image to an empty USB drive. This erases the selected USB drive. Double-check the target. Boot from USB using the firmware boot menu. Physical hardware compatibility is not verified.

## Safety

Use live mode in an isolated VM. Full disk installation is not validated. Do not use the preview for sensitive data or overwrite a real disk. Do not assume internet connectivity works.
