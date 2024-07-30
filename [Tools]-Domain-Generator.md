# Overview
![generator](https://github.com/user-attachments/assets/7ccd5b0a-3866-4003-b820-4433a330bba3)

1. Field where you input your deckmaster's name or [[ [Util] Card's Password ]].
2. Domain information: This should contain all available attributes, types, archetypes, specific attack and defense, and named cards within your deckmaster's domain.
3. Domain export options: Configure how the tool will export the domain (more information on next section).
4. Generate domain button.
5. Tool log: Prints text whenever the domain is successfully exported,

![dropdown](https://github.com/user-attachments/assets/dc0949b3-adf2-4434-9379-b341f95732d2)

6. The name dropdown will appear as you start typing on the input field. On it, you can use your mouse, scrolling up/down and double clicking the option, or use the keyboard's up/down arrows with right or enter to select an entry. 

# Step by Step
1. Input your [[ [Util] Card's Password ]] in the text field.
2. The text "Waiting for a valid monster ID..." should change to display your DM's domain information.

(if you want to export all cards that belong to the domain)

3.  Select if you want to include the spells and traps in the cards list or not in the first dropdown box.
    1. Since spells and traps are not restricted to a particular domain, this is useful if you want a shorter list of cards, specially for YGOProDeck.
4. Select if you want to export either the YGOProDeck collection CSV, EDOPro/YGOmega banlist, or both.
    1. More info on their usage below.
5. Press the "Generate Domain" button.
6. A message should appear in the tool log informing you that the list was sucessfully exported.
7. All files can be found in the same folder as the executable.

![image](https://github.com/DarknessCatt/YGODomainGenerator/assets/29317539/54736122-f304-4a1a-bbc4-bd6ec20ebf1c)

# Using Domain Generator's exported files
## YGOPRODeck's Collection CSV
CSV is a file containing information about the cards in the domain in a list.
When exporting to this format, it's recomnend to only export the monsters (don't include spell / traps), since it might get a little heavy for YGOPRODeck to load.

This file can be imported into your collection inside [YGOProDeck](https://ygoprodeck.com/):

1. Enter the collection:

![image](https://github.com/DarknessCatt/YGODomainGenerator/assets/29317539/d4f60ce1-6819-478c-ad04-b5a6ad8fca52)

2. Click "Tools":

![image](https://github.com/DarknessCatt/YGODomainGenerator/assets/29317539/c9ec477e-19b6-4606-94bb-a0f53cb40f4a)

3. If you already have a collection saved, you will need either to move them to a box or delete your collection. If you want to make a backup, you can select "Download .CSV". You can delete your entire collection (INCLUDING YOUR BOXES) by selecting "Delete Collection".

![image](https://github.com/DarknessCatt/YGODomainGenerator/assets/29317539/c119570c-f73f-4dbb-b410-814f304dbc4f)

4. Click "Uploud .CSV/.YDK"

![image](https://github.com/DarknessCatt/YGODomainGenerator/assets/29317539/670fd988-5cbb-4818-bc2e-fb6e4de9cf1f)

5. In the new window, first click "Choose file", then select the file inside your pc. Afterwards, click "Uploud".

![image](https://github.com/DarknessCatt/YGODomainGenerator/assets/29317539/07731dde-df51-4201-898b-bf2a8f71cdb5)

6. There will be most liked skipped imports. It's fine, just scroll down to the button and click "Reload Page":
    * More info about the skipped imports can be found on [[ [Util] Frequently Asked Questions (FAQ) ]]

![image](https://github.com/DarknessCatt/YGODomainGenerator/assets/29317539/90ae9cd4-cfd3-43b4-a2bc-a0bc6051e375)

7. The cards should now appear in your collection. You can use the sidebar to filter and search through it.

![image](https://github.com/DarknessCatt/YGODomainGenerator/assets/29317539/13bc82dc-a73b-4910-8a62-c65cd08848d0)

## Simulator Banlist
A banlist, or Limited and Forbidden list (lflist), details which cards can be used in the game. The lflist generated will limit all cards for one copy and forbid all cards outside the domain from the card pool.

This file can be used in either [EDOPro](https://projectignis.github.io/index.html) or [YGO Omega](https://omega.duelistsunite.org/):

### EDOPro

1. Navigate to the same directory where your EDOPro.exe is located (normally "C:\ProjectIgnis"). There, enter the "lflist" folder:

![image](https://github.com/DarknessCatt/YGODomainGenerator/assets/29317539/fb4f76b7-519d-4359-9ed6-5d19fd2ab95c)

2. Paste your lflist there:

![image](https://github.com/DarknessCatt/YGODomainGenerator/assets/29317539/88bfb966-4a22-4e82-a980-9d17366795fc)

3. Open EDOPro and open the deck editor (Decks):

4. On the top, you should see a dropdown called "Ban list". Click on it and select the lfist you desire:

![image](https://github.com/DarknessCatt/YGODomainGenerator/assets/29317539/b1c73ad8-cb34-4f1d-8f8a-35d8cd51ebe8)

### YGO Omega

1. Navigate to the same directory where your YGO Omega.exe is located (normally "C:\Program Files (x86)\YGO Omega").

![image](https://github.com/DarknessCatt/YGODomainGenerator/assets/29317539/e3735fcd-d3ea-4588-867a-28c4864605f1)

2. Then navigate through the following folders: YGO Omega_Data -> Files -> Banlists. Paste your file there:

![image](https://github.com/DarknessCatt/YGODomainGenerator/assets/29317539/3a2a431f-a5e7-4af0-885d-64de3a879076)

3. Open YGO Omega and go to the deck editor (Deck Manager). When editing a deck, there should be an option under Deck name with the banlist. Scroll down until you find your domain:

![image](https://github.com/DarknessCatt/YGODomainGenerator/assets/29317539/2be5acbc-b229-4a34-bb35-34e4880a5319)

