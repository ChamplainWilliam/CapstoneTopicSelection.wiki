# Setup

### Install Kali VM
1. Install Kali ISO off [Web](https://www.kali.org/get-kali/#kali-platforms)
2. Configure hardware
    - 2 vCPU
    - 10 GB Memory
    - 50 GB Hard drive
    - **Thin Provision**
    - Add on network
    - Add USB 2.0 controller (You will need to add a USB controller because you will be plugging in the Proxmark device through your computer into the VM.)
3. Start up VM + setup basic configuration
    - Time/Clock
    - Keyboard
    - Storage
    - Boot drive
    - Username + password (don't forget)

4. Install/Update dependencies

This is to retrieve the dependencies for compiling and flashing the firmware and to run the Proxmark3 client
```
sudo apt update 

sudo apt install -y git build-essential libreadline-dev gcc-arm-none-eabi libnewlib-dev \
libusb-1.0-0-dev libqt5serialport5-dev qtbase5-dev pkg-config
```

5. Clone the Iceman fork

```
git clone https://github.com/RfidResearchGroup/proxmark3.git
cd proxmark3
```
