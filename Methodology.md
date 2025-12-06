# Overview

This project will be on developing a controlled RFID security testing environment that demonstrates vulnerabilities in access control systems by implementing common attacks. The system will be comprised of hardware components for reading and emulating RFID tags and software that executes attacks. The aim is to provide educational value regarding RFID security for institutional access control systems, including the ones on our campus.

## Background and Research

Champlain College, like many other institutions, used RFID access control for their buildings' security. Our initial attemps to conduct security tests on existing campus systems were denied when we asked Physical Plant. They said it was for security purposes. So this led to us adopting a parallel system approach where we recreate the technology equivalent to campus systems.

Through observation and research, we identified the following systems in use on campus:

### Card Readers:

- HID 5365EGP00 Miniprox Reader (125kHz low-frequency)
- BEST IDH Max Series readers

### Student ID Cards:

- Supplier: Higgins Office Products (Portland, ME)
- Management Software: Webcard (printing), OnGuard ID Credential Center (access management)
- Technology: HID Prox cards (?)

## System Architecture

### Primary RFID Testing Equipment

#### Proxmark3 RDV4 kit

This will be purchased from Hacker Warehouse and funded by the Leahy Center

#### Card Reader (Campus equivalent)

HID 5365EGP00

#### Access Control Simulation Hardware

Raspberry Pi

## Software

- Python 3.x
- GitHub 
- VSCode
- [Proxmark3 Software](https://github.com/RfidResearchGroup/proxmark3)

## Campus System Analysis

### Primary Reader: HID 5365EGP00 Miniprox

#### Specifications (from public datasheet)
- Technology: HID Prox (proximity)
- Operating Frequency: 125 kHz (low-frequency)
- Read Range: 2-4 inches (5-10 cm)

- 

## Attacks

We hope to duplicate three common attacks

- Card Cloning
- Eavesdropping
- Replay Attack

