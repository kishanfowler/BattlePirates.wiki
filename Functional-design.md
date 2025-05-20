## game vereisten

- Digitale versie van zeeslag.
- Eigen twist.

## Aanvallen
Je kan aanvallen door op een punt in de grid te klikken. Dit grid item veranderd van sprite. OnHit rood kruis. OnMiss een gat door de kaart.

### Special attack
Wanneer de speler op start heeft gedrukt op het beginscherm, gaat de speler naar de preparation fase, waar als eerste de speler een kapitein mag kiezen. 
Deze kapitein heeft dan een speciale aanval of techniek die gebruikt kan worden tijdens de speel fase van het spel, om zo een voorsprong of bescherming te krijgen tijdens het spelen.
De kapiteins hebben elk hun eigen speciale aanval of techniek die eens per spel gebruikt kan worden.
De speciale aanvallen/technieken zijn onder andere:
- Een aanval in de vorm van een + waarbij 5 tegels tegelijkertijd worden geraakt.
- Een techniek waarbij de speler mist kan plaatsen op zijn eigen speelbord, om zo een 3 bij 3 vlak te verstoppen voor de tegenstander. De tegenstander kan hier nog wel in aanvallen, maar kan niet zien of hij raak schiet.
- Een techniek waarbij de speler de vliegende hollander als 6de ship bij zijn vloot krijgt. De vliegende hollander telt niet mee met het aantal schepen dat vernietigd moet worden.
- Een techniek waarbij de speler een munt op gooit. Als de munt op kop land, word een schip van de tegenstander geraakt en bij munt word een schip van de speler geraakt.

## Win-Lose
Wanneer je alle schepen van de tegenstande zinkt, win je. Als je eigen schepen worden gezonken, dan verlies je. Hierna kan je terug naar main menu om een nieuw potje te starten.

## Grid System
De grid word tijdens een loading screen ingeladen. Deze grid is in te stellen met een x en y waarde. De boten worden geplaatst op deze grid. De grid checkt of de schepen er op staan en of deze geraakt kunnen worden.

## AI
De AI in dit spel neemt de rol van de tegenstander en kan net als de speler een kapitein kiezen, schepen plaatsen, schieten wanneer het zijn beurt is en de power-up gebruiken. De AI tegenstander zijn veld staan aan de rechter kant, waar jij als speler ook aanvalt.

## UI
De ui bestaat uit het main menu, waar je kan kiezen om de game af te sluiten en de game starten. Hierna ga je naar het preparatie scherm. In het preparatie scherm krijg je een popup voor welke kapitein je wilt kiezen. Daarna ga je door naar het speelveld om je schepen te plaatsen. De schepen plaats je met een click and drag systeem. Nadat je de schepen geplaatst hebt druk je "confirm" nu kom je bij het spel. In het spel is er een timer, een hint knop, een aanvalsknop, een settings knop, de scheepsklasse van de tegenstander en een plaatje van de kapitein wat dient als uitleg over de special ability en ook als knom om deze te gebruiken. Na afloop is er een victory of defeat scherm en een play again knop.

![image](https://github.com/user-attachments/assets/9219cec4-a033-47f6-b62a-017e63742244)

## Timer
Om ervoor te zorgen dat de potjes niet te lang duren hebben we een timer van 60 seconden per beurt. Ook is er een timer in het preparation scherm zodat de game sneller start. Deze is 120 seconden.

## beurt systeem
Na 60 seconde is de beurt automatisch voorbij en krijgt de AI de beurt. Als je binnen deze 60 seconde hebt aangevallen dan eindigt de beurt meteen, tenzij je een hit hebt want dan reset de timer.