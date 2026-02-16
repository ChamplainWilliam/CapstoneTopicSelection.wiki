# Progress Report 2

This progress report goes over what we did this past cycle. It mostly covers the setup for getting our Proxmark3 RDV4 working on macOS using Homebrew. 

# Proxmark3 RDV4 Setup Guide for macOS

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

## Step 5: Launch the Proxmark3 Client

Start the Proxmark3 client by running:
```bash
pm3
```
<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/2a73dd82-4501-49ab-8d43-fdfe6a4a1a07" />

## Step 6: Verify Connection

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

## Step 7: Update Firmware (Optional but Recommended)

To ensure you have the latest firmware:

1. Check your current firmware version with `hw version`
2. If an update is available, flash the latest firmware:
```bash
pm3-flash-all
```

**Note: Keep the Proxmark3 connected during the entire flashing process. Do not disconnect until complete.**

Originally, our firmware was not up to date.

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/5cfef4bb-3eea-4d53-805c-0718b6ca622f" />

Since our firmware was outdated, we just followed along with the steps it told us to update our firmware.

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

### Client Won't Connect
- Ensure no other terminal windows are connected to the device
- Restart the Proxmark3 by disconnecting and reconnecting USB


# Using the Proxmark Client

## Quick Reference Card
```
Hardware
--------
hw status          Check device health
hw tune            Find optimal card position
hw version         Show firmware version

Auto Detection
--------------
hf search          Find any HF card
lf search          Find any LF card

Cloning
-------
lf hid clone -r RAW       Clone HID Prox

Help
----
help               All commands
hf help            HF commands
lf help            LF commands
[cmd] help         Specific command help
```

---
To begin a simple replay attack, you begin with `lf search` and and hold the card you want to simulate near the Proxmark. The Proxmark then reads the signal and gathers the information on the RFID. As seen in the screenshot below, we took our school ID card to gather the raw, which is the main ingredient in a replay attack.
<img width="596" height="327" alt="Screenshot 2026-02-16 at 12 49 19 AM" src="https://github.com/user-attachments/assets/f3dc5b4b-78c9-4bef-bc2f-ae6eb5f91257" />

Then you take the raw from the lf search and put it in an lf hid sim command
```
lf hid sim -r <raw>
```

This way the Proxmark can be used in place of a card to scan into somewhere. It will keep giving outputting that same signal until you press the button on the Proxmark to stop it. So technically if a student were living at 194, you could get into the building through the first scanner with the Proxmark, then through the second set of doors, then go up the stairs to their suite and get in there too. 

We were able to test this command and got access. Alternatively, the same raw can be taken from the lf search and be cloned onto a T5577 LF card. 