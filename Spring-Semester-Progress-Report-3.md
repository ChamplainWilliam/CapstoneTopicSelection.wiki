# Progress Report 3

In this past cycle we looked at different commands with the proxmark, mostly focusing on cloning and brute forcing. We also briefly looked into car key frequencies.

## Card Cloning

Card cloning is where the contents of one card get cloned onto a separate card. With a cloned card, someone can get access to somewhere without the original copy of the card.

So the first step in cloning one of our ID's is to use the lf search command. This is just identifying the card.  We just put one of our student ID's by the Proxmark's antennas and then run the command.

<img width="624" height="331" alt="image" src="https://github.com/user-attachments/assets/01b482c2-92b4-4966-bb13-c95498440089" />

When we ran an lf search on our ID, it identified our student ID as an HID H120301 card with a facility code (FC) of 163 and a card number (CN) of 38485. The raw tag data read as 0000000000002005472cab. The search also returned matching data under the Indala 26-bit format (FC: 2617, CN:1621), but we mostly just looked at the raw tag data.

Now with the raw data obtained from the original card, the cloning process is done using the lf hid clone command. We use it with the -r flag followed by the raw hex value from above. Technically now that you've read our progress report you can make a clone of our IDs with the raw values.

<img width="622" height="269" alt="image" src="https://github.com/user-attachments/assets/fe2d062a-62c8-4018-8ccb-14831e5d81a1" />

For cloning, we just take the target card and place it the same way we did when running lf search. The Proxmark lets us know the cloning is done because it says "Done!". We then double checked the clone by using the lf hid reader command against the new cloned card.


