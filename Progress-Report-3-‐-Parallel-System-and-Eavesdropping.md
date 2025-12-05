## Update on contacting physical plant
After more emails to different faculty and more waiting we finally got a response just to be told that Physical Plant is not willing to expose any information we are looking for due to security reasons.

However even though they won't tell us we just went and looked at the existing technology used at our campus' access control systems. 
There seemed to mostly be two kinds of card readers, the HID 5365EGP00 Miniprox Reader and BEST IDH Max series (WI-Q?).

Links to card readers

- HID 5365EGP00 Miniprox Reader [1](https://www.id-enhancements.com/hid-5365egp00-miniprox-reader-gray-color-with-pigtail-connection/?utm_campaign=shopping&utm_content=&utm_source=google&utm_medium=organic&utm_term=9428&gad_source=1&gad_campaignid=21124758474&gbraid=0AAAAAD_vCSltwnv2K8IT4XWfp2vIHrOh7&gclid=CjwKCAiA8vXIBhAtEiwAf3B-g8jxIddlLuy6eIs1oqXracRlT7TdWWhmqfdblP5ulqGiESr-ItY1EhoCYM4QAvD_BwE)
- BEST IDH Max Series [1](https://www.bestaccess.com/products/wi-q/) [2](https://www.bestaccess.com/wp-content/uploads/2023/02/BA-0310_BEST_Electronics-Brochure-03-23.pdf)

# New plan

Our new plan will be to just build our own parallel system. We will buy similar/the same make and model security systems and cards that we have here for our own testing. We will research and test those system's specific vulnerabilities to continue our work.

This new route may actually be better because:
- Complete control over testing
- No need to ask for permission
- Can break things without many consequences
- Same educational value
- Shows we can build AND possibly secure systems

# Attacks
We then also did more research on eavesdropping, which was another attack we wanted to test

## Eavesdropping 

Eavesdropping is when you intercept and record the communication between an RFID tag and reader. So its similar to cloning except you do not need to be close to a card to read it. You just have to be nearby when the card is tapped.

The Proxmark3 has a sniffing command where it just goes into a passive listening mode and its antennas listen for nearby RFID communications. 

As an example, an office building could use HID Prox cards for their door access. Then it would be possible to just be standing around with the Proxmark3 in your backpack with the antennas pointed at the reader and capture all communication that happened between the reader and the cards


