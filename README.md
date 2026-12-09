# kerstman's wilde rit

We gaan een spel maken waarbij de kerstman vliegt en cadeaus moet vangen. Dit project is in stappen op te bouwen. Als je de achtergrond en kerstman klaar hebt kun je zelf kiezen welke volgende stap je wilt maken.

# 1. Voorbereiding (10 minuten)

1. Open [Scratch](https://scratch.mit.edu/).
2. Klik op **Maak**.
3. Verwijder de kat als je die niet wilt gebruiken.
4. Download de sprites (uit onderstaande tabel).
5. Voeg de volgende de 'kerstman' en 'cadeau 1' toe als sprites aan je project, kies `Upload sprite` om onze eigen sprite te gebruiken.


| Omschrijving | Bestand | Optioneel|
|---|---|---|
| Kerstman in zijn slee met cadeaus | [Kerstman.png](./sprites/Kerstman.png) | Nee
| Cadeau 1 met een rode verpakking en een gele strik | [pakje1.png](./sprites/pakje1.png) | Nee
| Sneeuwbal | [sneeuwbal.png](./sprites/sneeuwbal.png) |Ja
| Elfje met vlindervleugels | [elfje.png](./sprites/elfje.png) |Ja
| Elf met een rood-groene kerstoutfit | [kerstElf.png](./sprites/kerstElf.png) |Ja
| Cadeau 2 met een rode verpakking, gele sterren en een groene strik | [pakje2.png](./sprites/pakje2.png) |Ja
| Kerst Achtergrond (als alternatief voor het zelf tekenen) | [achtergrondKerst.png](./sprites/achtergrondKerst.png) |Ja

# 2. Achtergrond (30 minuten)
We gaan een achtergrond maken, die we laten bewegen. Het maken van de achtergrond is de eerste stap. De tweede stap is het daadwerkelijk laten bewegen van de achergrond.

## stap 2.1 achtergrond tekenen
Let op. We maken een achtergrond maar hiervoor gebruiken we een sprite. Dit doen we omdat een sprite kan bewegen, een standaard speelveld in scratch kan niet bewegen. 

### Uitlegvideo
[![Bekijk de uitlegvideo: achtergronden tekenen in Scratch](https://embed-ssl.wistia.com/deliveries/8f043d391e10ec55732a3ea95125b040.jpg?image_crop_resized=240x135)](https://scratch.wistia.com/medias/68u4qh2h7k)

<details>
<summary>Achtergrond tekenen</summary>
<img src="./achtergronden/SprintAchtergrondUiterlijk1.png" alt="Uiterlijk Achtergrond1">
</details>

## stap 2.2 achtergrond laten bewegen
Om de achtergrond te laten bewegen, gaan we de sprite steeds een beetje opschuiven. Dit doen we door een herhaalblok te gebruiken en de x-positie steeds een beetje te veranderen. 

Scratch kent de x-positie, zoals hieronder getekend. We willen de achtergrond van links naar rechts laten bewegen. Dus van x-480 naar x=-480. Dit doen we met stapjes van 5. Omdat we van een hoog getal naar een laag getaal gaan zetten we er een min teken voor. Stapjes van -5. De volgende stap is om een  doorlopende achtergrond te krijgen. Dit doe je door de achtergrond sprite te dupliceren en andere start coordinaten te geven.  

<details>
<summary>x-coordinaat bepaling, achtergrond</summary>
<img src="./toelichting/XYcoordinatie.png" alt="X- en y-coordinaten in Scratch" width="500" height="500">

voor de achtergrond geldt: x-positie start twee keer de breedte (240x2)=460, y-positie (is altijd 0)
</details>

### Uitlegvideo
[![Bekijk de uitlegvideo: bewegende achtergrond maken in Scratch](https://embed-ssl.wistia.com/deliveries/01ed233a8cd042fdf6fb1d00b32a2b81.jpg?image_crop_resized=240x135)](https://scratch.wistia.com/medias/71rfiy7brh)


<details>
<summary>Achtergrond bewegen</summary>

Code achtergrond 1   
<img src="./achtergronden/CodeAchtergrond.png" alt="Achtergrond laten bewegen">

Code achtergrond 2  
<img src="./achtergronden/CodeAchtergrond2.png" alt="Achtergrond2 laten bewegen">

</details>

## stap 2.4 (optioneel) Een achtergrond verschillende uiterlijken geven
Dit doe je door een bij een sprint rechts te klikken op het uiterlijk en voor dupliceren te kiezen. Vervolgens pas je deze dit tweede uiterlijk aan. 

<details>
<summary>Achtergrond wisselen van uiterlijk</summary>
<summary>Achtergrond tekenen</summary>
<img src="./achtergronden/SprintAchtergrondUiterlijk2.png" alt="Uiterlijk Achtergrond2">
</details>
</details>

# 3. Kerstman (10 minuten)
De kerstman mag door het hele scherm bewegen. We besturen de kerstman met de pijltjes toetsen. De kerstman kan alle kanten op bewegen met stapjes van 5.

> Om de kerstman te besturen gebruik 'Gebeurtenis' en 'Beweging' code-blokken. Verder houden we de score bij. Dit doen we met een 'variabele score' deze maak je bij de 'Variabelen' code-blokken.

<details>
<summary>Kerstman besturing</summary>
<img src="./toelichting/bewegingKerstMan.png" alt="laat de kerstman bewegen">
</details>

# 4. Cadeaus (20 minuten)
De cadeaus vliegen van rechts naar links. Dit doen ze steeds vanaf een ander positie. 
> We gebruiken een eigen gemaakt code-blok, om de positie van een nieuwe cadeau te bepalen. Dit code-blok kunnen we in onze eigen code hergebruiken. Dit code-blok vind je bij 'Mijn Blokken'. 

<details>
<summary>y-coordinaat bepaling, cadeautje</summary>
<img src="./toelichting/XYcoordinatie.png" alt="X- en y-coordinaten in Scratch" width="500" height="500">

voor het cadeautje geldt: x-positie is altijd 0, y-positie zit tussen de -165 en 165
</details>

<details>
<summary>cadeaus met score</summary>
<img src="./toelichting/codePakje.png" alt="De cadeaus vliegen door de lucht met levels een snelheid">
</details>

# 5. (optioneel) Sneeuw (10 minuten)
We gaan het laten sneeuwen. 
> Om te zorgen voor heel veel sneeuw gaan we van de programmeerfunctie kloon gebruik. Dit code-blok vind je bij 'Besturen'.

Zorg dat je de sprite sneeuwbal hebt toegevoegd aan je project.

<details>
<summary>Sneeuw</summary>
<img src="./toelichting/codeSneeuw.png" alt="laat de kerstman bewegen">
</details>

# 6. (optioneel) Levels, snelheid en gemiste cadeaus (10 minuten)
We houden een score bij. Bij meer dan tien gevangen cadeaus gaat het level (en de snelheid van de pakjes omhoog). Als je te veel cadeaus mist dan is het game over. 
> Het level, snelheid en aantalGemisteCadeaus houdt je bij in variabelen. Om de melding 'GAME OVER' op het scherm te krijgen gebruiken we een de code 'zend signaal'. Dit code-blok vind je 'Gebeurtenissen'

LET OP! Kijk goed bij welke sprits je de code toevoegt

<details>
<summary>Levels, snelheid en gemiste cadeaus</summary>
<img src="./toelichting/codePakjeMetLevelEnSnelheid.png" alt="De cadeaus vliegen door de lucht met levels een snelheid">
<img src="./toelichting/KerstmanGAMEOVER.png" alt="GAME OVER">
</details>

# 7. Wat ontbreekt er nog? 
Bedenk zelf een mooie uitbreiding. 
- [ ] Geluid kan de sfeer van je spel verbeteren. 
- [ ] Maak het spel extra moeilijk. Misschien komen de pakjes wel van meerdere kanten?
- [ ] Er zijn nog een paar sprits over die je kunt gebruiken. 
- [ ] Of ..


# 8 Credits
- sprites gemaakt met AI
- bewegende achtergrond met behulp van de videos van Wistia