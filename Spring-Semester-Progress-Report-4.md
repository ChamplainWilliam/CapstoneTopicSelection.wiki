Since our last update, our progress has been stunted. We had an incident involving CPS where our cloned card was taken because they said it was against code of conduct. We're still figuring out what exactly that means for the rest of the project, so we haven't done too much work. We did however take a look at the Proxmark's high frequency capabilities.

# High Frequency

As the name implies, high frequency RFID operates at a higher frequency. Low frequency is typically 125-134 kHz whereas high frequency is 13.56 MHz. High frequency also typically has higher security and encryption.

So our school IDs are low frequency so to take a look at high frequency, we did it on our own debit and credit cards

This is from running the `emv` command and putting one of our debit cards up to the Proxmark.
emv is a payment method based on technical standards for smart payment cards and for payment terminals and automated teller machines. it stands for europay mastercard visa

So running the command tells our Proxmark to act as a payment terminal. It selects payment method (credit or debit and type of card) and reads the cards data (card number, expiration).

<img width="627" height="222" alt="image" src="https://github.com/user-attachments/assets/10ec44b7-6dfa-45b8-910e-ac9715a27822" />\

We drew over the actual data because it's live card data 
