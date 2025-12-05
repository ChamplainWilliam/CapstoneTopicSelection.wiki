## Funding requests

We will have to buy some hardware for our project. One thing we really are looking into is the Proxmark3 RDV4. We spoke with the Leahy Center and they've mentioned how they've always wanted a Proxmark as well. They should be able to cover the fees for it and we'll be able to use it for our research then return it. It's possible they can also pay for some other items like the cards or reader. We also spoke with Adam Goldstein about funding and he has also said he could possibly help us with that.

## Other Research

Looking specifically at Champlain's systems, we found the student ID's are from Higgins Office Products in Portlane, ME. Webcard is the software that all student IDs get pritned from, but there's also another software, OnGuard ID Credential Center that's used to change each card's access levels.


# Attacks

Lastly we did some more research on attacks, specifically on replay attacks.

### Replay Attack

Replay attacks involve capturing the entire authentication sequence between a card and a reader. Then the sequence is retransmitted to gain unauthorized access. It's kind of similar to cloning, but captures the entire communication protocol including any authentication response as opposed to just copying the card's identifier.

These types of attacks are most successful on systems with static authentication or systems without any challenge-response protocols implemented. Modern systems as an example, employ nonces (number used once) to ensure authentication sequence is unique.  This prevents replayed data from working.