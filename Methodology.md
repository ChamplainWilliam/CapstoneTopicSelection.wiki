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


## Attacks

We hope to duplicate three common attacks

- Card Cloning
- Eavesdropping
- Replay Attack

### Attack #1: Card Cloning


The objective with card cloning is to demonstrate how easily RFID credentials can be copied. The idea is to copy all the data from one RFID card to another blank card so that the new one is just like the original.

When you tap a card to a reader this is what happens:
```
1. Reader sends out electromagnetic field
2. When a card enters the field the card's chip powers on and the card responds
3. The card broadcasts back its data and the reader receives and processes it
```

### What's stored on a card

RFID cards have:
- UID (unique identifier)
- Memory Blocks
- Security Features (sometimes)

There are also different types of cards and not all can be cloned easily

Starting with low-frequency cards (125 kHz), these are the easiest to clone. They typically do not have encryption and no authentication. They are cheap and if you are able to copy the data on them, you have a clone

Then there are high-frequency cards (13.56 MHz). They are much harder to clone because they usually have encryption keys to encrypt their data (except many systems use default keys like FFFFFFFFFFFF or 000000000000)

We are unsure exactly which one of these the Champlain student IDs fall under, but we do know cloning these are possible because one of the professor's here has already done it to their ID. 

During our own testing, we should expect to see low frequency cards to be easily clonable, but maybe see more obstacles with high-frequency cards.

#### How cloning might look

```
lf search

lf hid clone 2004263f88

lf search
```

### Attack #2: Eavesdropping

Eavesdropping is when you intercept and record the communication between an RFID tag and reader. So its similar to cloning except you do not need to be close to a card to read it. You just have to be nearby when the card is tapped.

The Proxmark3 has a sniffing command where it just goes into a passive listening mode and its antennas listen for nearby RFID communications. 

As an example, an office building could use HID Prox cards for their door access. Then it would be possible to just be standing around with the Proxmark3 in your backpack with the antennas pointed at the reader and capture all communication that happened between the reader and the cards

#### How Eavesdropping might look 

```
hf snoop

hf list
```

### Attack #3: Replay Attack

Replay attacks involve capturing the entire authentication sequence between a card and a reader. Then the sequence is retransmitted to gain unauthorized access. It's kind of similar to cloning, but captures the entire communication protocol including any authentication response as opposed to just copying the card's identifier.

These types of attacks are most successful on systems with static authentication or systems without any challenge-response protocols implemented. Modern systems as an example, employ nonces (number used once) to ensure authentication sequence is unique.  This prevents replayed data from working.

#### How Replay Attack might look

```
hf snoop
hf list
hf sim
```

