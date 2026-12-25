# USB Blaster Driver for Parallels

Confirmed working on M1 Pro Max and M4 Pro, so far, using altera quartus prime

## Installation

Turn off Secure Boot in Parallels (from the Mac side)
- Shut down the VM
- Open the VM's configuration → Hardware → Boot Order → Advanced Settings
- Add the boot flag vm.efi.secureboot=0 
- Boot the VM

After rebooting, run the following in an admin terminal

```sh
bcdedit /set testsigning on
```

Reboot again

Now right click and install `usbblstr.cer`, and finally right click and install `usbblstr.inf`

Reboot ONCE MOAR (if you need to) and enjoy being able to use USB Blaster on Windows 11 ARM
