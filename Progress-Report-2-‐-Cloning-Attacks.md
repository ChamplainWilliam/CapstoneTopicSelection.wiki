## Update from last week
We waited a week since we sent an email to the physical plant director about direction for our project and asked around for a different contact. We were told to try emailing the assistant director, so we did that and waited a week, but again no response after 7 days.

# Attacks

While we were still waiting we did some more research into the one of the attacks we wanted to test, card cloning.

## Card Cloning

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

## How cloning might look

```
lf search

lf hid clone 2004263f88

lf search
```