Unlike many other faction plugins, chunks cannot be claimed using a command. Instead, CatFac uses flag poles which can be claimed to generate an SoI. There's multiple ways to create and extend SoIs, but the flag pole is the only one that can be used by the player directly, wherever they want.

# Appearance
Flag poles have several optical indicators that can tell you on how or if they currently work. Most notably, the flag itself which will display the flag of the clowder that owns it (if it's a fresh flag, it'll be white).

The flag's height also plays an important role. If the flag is hoisted, it'll stay locked in place and remain ready for operation. If the flag is not fully hoisted, it will slowly slide down unless a player of the owning faction is nearby, which will slowly lift the flag back up, locking it when it reaches the top.

Another indicator of it's exterior is the base which will emit particles when active. If a flag is hoisted and claimed, but there's no particles, it usually means it is either out of money (see more below) or has no SoI mode set.

# Interface
The interface contains four important components:
## Capture Button
The capture button lets other players capture (i.e. unlock hoisted) flags, where the flag will then slide down, be replaced by the current capturer's flag and lifted back up. The button can be pushed by anyone, but it will only properly unlock the flag if the player is currently in a clowder and if that clowder does not yet own this flag.
## Indicator
Below the capture button, there's an indicator that tells the user about the flag:
* **Red Flag:** The flag is not yet (fully) hoisted.
* **Crossed Dollar Sign:** The flag is hoisted, but not operational. This is either due to a lack of money, or no mode being selected.
* **Blue Flag:** The flag is hoisted and operational, generating a SoI.
## Slots
These nine slots can accept money in the form of province points which are needed to keep the flag functional.
## Mode Buttons
These buttons determine the current mode the flag will operate under:
* **A:** SoI with 10 chunk radius, consumes money every 10 seconds
* **B:** SoI with 5 chunk radius, consumes money every 25 seconds
* **C:** SoI with 3 chunk radius, consumes money every 50 seconds
# Raiding
Unlike other inferior factions plugins, CatFac encourages proper raiding of territories. The interface of the flag pole allows foreign players to take over an area. If a player presses the capture button of a flag pole, it will automatically send an alert message to all online players of the owning clowder, including the exact coordinates of the flag. For more about raiding, see here //TODO: add raiding article

If a flag is activated on already claimed ground, and the claim does not match the flag's owner, it will detonate.

# TL;DR Flag Usage Tutorial
1. Make sure you're in a clowder
2. Place flag
3. Open flag GUI
4. Press yellow button
5. Wait until flag goes "ding"
6. Insert bitcoin
7. Press alphabet buttons (A->big, C->small)