## game vereisten

- Digitale versie van zeeslag.
- Eigen twist.

## Aanvallen
Je kan aanvallen door op een punt in de grid te klikken. Dit grid item veranderd van sprite. OnHit rood kruis. OnMiss een gat door de kaart.

### Special attack
Aan het begin van de game word er een scherm laten zien aan de speler waar deze uit 1 van 3 kapiteinen kan kiezen en deze hebben allemaal een special ability. Deze abilities zijn (insert here). De ability kan maar 1 keer per game gebruikt worden.

## Win-Lose
Wanneer je alle schepen van de tegenstande zinkt, win je. Als je eigen schepen worden gezonken, dan verlies je. Hierna kan je terug naar main menu om een nieuw potje te starten.

## Grid System
De grid word tijdens een loading screen ingeladen. Deze grid is in te stellen met een x en y waarde. De boten worden geplaatst op deze grid. De grid checkt of de schepen er op staan en of deze geraakt kunnen worden.

## AI

## UI
De ui bestaat uit het main menu, waar je kan kiezen om de game af te sluiten en de game starten. Hierna ga je naar het preparatie scherm. In het preparatie scherm krijg je een popup voor welke kapitein je wilt kiezen. Daarna ga je door naar het speelveld om je schepen te plaatsen. De schepen plaats je met een click and drag systeem. Nadat je de schepen geplaatst hebt druk je "confirm" nu kom je bij het spel. In het spel is er een timer, een hint knop, een aanvalsknop, een settings knop, de scheepsklasse van de tegenstander en een plaatje van de kapitein wat dient als uitleg over de special ability en ook als knom om deze te gebruiken. Na afloop is er een victory of defeat scherm en een play again knop.

![image](https://github.com/user-attachments/assets/9219cec4-a033-47f6-b62a-017e63742244)

## Timer
Om ervoor te zorgen dat de potjes niet te lang duren hebben we een timer van 60 seconden per beurt. Ook is er een timer in het preparation scherm zodat de game sneller start. Deze is 120 seconden.

## beurt systeem
Na 60 seconde is de beurt automatisch voorbij en krijgt de AI de beurt. Als je binnen deze 60 seconde hebt aangevallen dan eindigt de beurt meteen, tenzij je een hit hebt want dan reset de timer.