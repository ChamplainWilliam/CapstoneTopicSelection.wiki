# Progress Report 3

In this past cycle we looked at different commands with the proxmark, mostly focusing on cloning and brute forcing. We also briefly looked into car key frequencies.

## Card Cloning

Card cloning is where the contents of one card get cloned onto a separate card. With a cloned card, someone can get access to somewhere without the original copy of the card.

So the first step in cloning one of our ID's is to use the lf search command. This is just identifying the card.  We just put one of our student ID's by the Proxmark's antennas and then run the command.

<img width="624" height="331" alt="image" src="https://github.com/user-attachments/assets/01b482c2-92b4-4966-bb13-c95498440089" />

When we ran an lf search on our ID, it identified our student ID as an HID H120301 card with a facility code (FC) of 163 and a card number (CN) of 38485. The raw tag data read as 0000000000002005472cab. The search also returned matching data under the Indala 26-bit format (FC: 2617, CN:1621), but we mostly just looked at the raw tag data.

Now with the raw data obtained from the original card, the cloning process is done using the lf hid clone command. We use it with the -r flag followed by the raw hex value from above. Technically now that you've read our progress report you can make a clone of our IDs with the raw values.

<img width="622" height="269" alt="image" src="https://github.com/user-attachments/assets/fe2d062a-62c8-4018-8ccb-14831e5d81a1" />

For cloning, we just take the target card and place it the same way we did when running lf search. The Proxmark lets us know the cloning is done because it says "Done!". We then double checked the clone by using the lf hid reader command against the new cloned card. The reader output confirmed that the cloned card matched the original because it returned the same HID H10301 26-bit format with the same facility code (FC) and card number (CN). The Indala interpretations were also consistent with the original read, which all confirms a successful clone. Of course we tested it and everything works the same way the original would. We got in to all the places the original could get in to, with the clone.

What's interesting is that everything is identical. We were curious about if lf search returns identical data on both cards, how could we tell them apart? We're guessing we would need more sophisticated readers to really detect differences or maybe Champlain's system can tell the difference and have separate layers beyond just the card data. 

However, from our research last semester, we know that having more layers beyond just card data is something that only exists for high-frequency technologies. So we're pretty sure there's no way with the readers here to tell the difference between the clone and the original. 

## Wiping Card

After we did our testing we wiped our card so it was clean again. To do this we used the lf t55xx wipe command. This targets the T55x7 tag and zeroes out a lot values on the card. 

<img width="622" height="338" alt="image" src="https://github.com/user-attachments/assets/5c86b8f0-bb89-44e4-a1b0-6fa7b37a51c2" />

This is what the command looks like. You can see that blocks 1 through 7 get zeroed out with 0x00000000. 

After we wiped the card, we ran the lf hid reader command again to confirm that the card was cleared and no longer contained any HID data.

<img width="622" height="370" alt="image" src="https://github.com/user-attachments/assets/54338537-3a5e-4436-9820-4a5445c99f4b" />

It came back blank so it has been successfully wiped.

## Brute Forcing

Brute forcing was the other thing we looked into this week. A brute force attack is where an attacker attempts every possible combination of values until the correct one is found. So it doesn't rely on any prior knowledge of the credentials, but exploits the fact that there are a finite number of inputs. In the context of our project, our brute force attack involves the replay attack from last week. We simulate sequential card values against a reader to determine a valid credential. If the simulated value matches a card in the system, the reader will grant access. 

