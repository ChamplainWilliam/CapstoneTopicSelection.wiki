# Proxmark3 RDV4 Setup Guide for macOS

This guide covers the setup for getting your Proxmark3 RDV4 working on macOS using Homebrew.

## Prerequisites

Before beginning the installation, ensure you have:
- macOS operating system
- Proxmark3 RDV4 hardware
- USB cable to connect the Proxmark3 to your Mac
- Administrator access to your Mac

## Step 1: Install Homebrew

If you don't already have Homebrew installed, open Terminal and run:
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

## Step 2: Install Proxmark3 Repository

Add the Proxmark3 tap to Homebrew:
```bash
brew tap rfidresearchgroup/proxmark3
```

This adds the RRG (RFID Research Group) repository to your Homebrew sources.

## Step 3: Install Proxmark3 Software

Install the Proxmark3 client and dependencies:
```bash
brew install proxmark3
```

This command will automatically:
- Download all required dependencies
- Compile the Proxmark3 software
- Install the client tools
- Set up necessary drivers

## Step 4: Connect Your Proxmark3

1. Connect your Proxmark3 RDV4 to your Mac using the USB cable
2. Wait for macOS to recognize the device
3. The Proxmark3's LEDs should illuminate, indicating power

## Step 5: Identify the Device Port

Find the device path for your Proxmark3:
```bash
ls /dev/cu.*
```

Look for an entry similar to `/dev/cu.usbmodemiceman1` or `/dev/cu.usbmodem[NUMBER]`. This is your Proxmark3's device path.

## Step 6: Launch the Proxmark3 Client

Start the Proxmark3 client by running:
```bash
pm3
```

Or, if you need to specify the port manually:
```bash
pm3 -p /dev/cu.usbmodemiceman1
```

Replace `/dev/cu.usbmodemiceman1` with your actual device path from Step 5.

## Step 7: Verify Connection
<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/2a73dd82-4501-49ab-8d43-fdfe6a4a1a07" />

Once the client launches, you should see:
- Connection confirmation messages
- Proxmark3 version information
- Device firmware details
- A command prompt: `[usb] pm3 -->`

Test the connection by running:
```bash
hw version
```

This command displays hardware and firmware version information, confirming successful communication.

## Step 8: Update Firmware (Optional but Recommended)

To ensure you have the latest firmware:

1. Check your current firmware version with `hw version`
2. If an update is available, flash the latest firmware:
```bash
pm3-flash-all
```

**Note: Keep the Proxmark3 connected during the entire flashing process. Do not disconnect until complete.**

Originally, our firmware was not up to date.

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/5cfef4bb-3eea-4d53-805c-0718b6ca622f" />
<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/bbe34fa3-125c-4ab1-88a0-b9c78eaa1fe7" />

With your Proxmark3 unplugged from your machine, press and hold the button on your Proxmark3 as you plug it into a USB port. You can release the button, two of the four LEDs should stay on. You are now in bootloader mode.

Our smart card module version was outdated, by running `hw status` you can find out your Proxmark hardware and software.

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/943a1f52-8db4-444f-bcdf-f8d9bb79cabe" />

In order to upgrade the firmware, you have to find the file from the repo you tapped earlier. In this case we had to navigate to the repo and find the file manually.
`/opt/homebrew/share/proxmark3/firmware/sim014.bin`  
Afterwards we ran `smart upgrade -f` to upgrade the firmware.

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/c0da02e3-a1d9-4167-8229-31238bce5fef" />

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/3dd67782-2779-4437-a9e9-3ef188d7219d" />

## Troubleshooting

### Device Not Found
- Verify the USB cable is properly connected
- Try a different USB port
- Check cable quality (some cables are power-only)
- Run `ls /dev/cu.*` again to confirm device path

### Permission Denied
- macOS may require additional permissions for USB devices
- Try running with sudo (not recommended long-term)
- Check System Preferences > Security & Privacy for any blocks

### Client Won't Connect
- Ensure no other terminal windows are connected to the device
- Restart the Proxmark3 by disconnecting and reconnecting USB
- Verify you're using the correct device path



# Using the Proxmark Client
