# WCAG Audit – Projectenleer

## Inleiding

Voor deze WCAG-audit onderzoek ik de toegankelijkheid van de homepage van Projectenleer, de website van het bedrijf van mijn moeder.

Met behulp van Lighthouse en handmatige tests onderzoek ik hoe toegankelijk de website is voor mensen met verschillende beperkingen. Ik documenteer de resultaten, benoem verbeterpunten en beschrijf hoe eventuele problemen opgelost kunnen worden.

De audit richt zich alleen op de homepage.


## Lighthouse Accessibility-test

Ik heb de homepage van Projectenleer getest met Lighthouse. De website behaalde een Accessibility-score van 92/100.

<img width="507" height="236" alt="Scherm­afbeelding 2026-10-29 om 16 32 08" src="https://github.com/user-attachments/assets/8d0eeb81-9964-4c78-a0e9-7d4af49f39e6" />

### Gevonden problemen

**1. Elements use prohibited ARIA attributes**

<img width="710" height="449" alt="Scherm­afbeelding 2026-10-29 om 16 32 56" src="https://github.com/user-attachments/assets/6f5dba6f-4404-40f2-958d-da0ba8d0eb33" />

Lighthouse heeft twee elementen gevonden waarbij ARIA-attributen worden gebruikt die niet zijn toegestaan voor de betreffende rol.

**Waarom is dit een probleem?**

Hierdoor kan hulpsoftware, zoals een screenreader, belangrijke informatie mogelijk niet goed begrijpen of doorgeven aan de gebruiker.

**Mogelijke oplossing:**

Controleer de ARIA-attributen van de betreffende elementen en verwijder of vervang attributen die niet zijn toegestaan. Gebruik waar mogelijk de juiste semantische HTML-elementen.

**2. Links do not have a discernible name**

<img width="721" height="369" alt="Scherm­afbeelding 2026-10-29 om 16 33 36" src="https://github.com/user-attachments/assets/2657b613-ee79-4eb5-a234-c773b7e7ee50" />

Lighthouse heeft een link gevonden zonder herkenbare naam. Op de screenshot is te zien dat het om een link met de HTML-tag <a> gaat, waarin geen duidelijke linktekst beschikbaar is.

**Waarom is dit een probleem?**

Een screenreader kan hierdoor niet duidelijk vertellen wat het doel van de link is. Dit maakt de website minder toegankelijk voor mensen die een screenreader gebruiken.

**Mogelijke oplossing:**

Geef de link een duidelijke tekst of, als het een link met alleen een afbeelding is, een passende alternatieve tekst via het alt-attribuut van de afbeelding.

### Handmatige controles vanuit Lighthouse

Naast de automatische controles geeft Lighthouse tien aandachtspunten die handmatig gecontroleerd moeten worden. Deze gaan onder andere over toetsenbordnavigatie, de volgorde van de focus, interactieve elementen en het gebruik van HTML-landmarks.

Deze punten zijn niet automatisch goed- of afgekeurd. Daarom controleer ik ze zelf tijdens de handmatige tests.

<img width="729" height="520" alt="Scherm­afbeelding 2026-10-29 om 16 36 03" src="https://github.com/user-attachments/assets/bd03930c-6a25-4113-b4ff-1bf018383b55" />

### Geslaagde controles (Passed audits)

Lighthouse heeft 24 controles goedgekeurd. Een aantal opvallende resultaten zijn:

* Buttons have an accessible name: knoppen hebben een herkenbare naam, zodat screenreaders kunnen vertellen waarvoor ze dienen.
* Image elements have [alt] attributes: afbeeldingen hebben een alt-attribuut, waarmee hun inhoud beschreven kan worden voor mensen die de afbeelding niet kunnen zien.
* Background and foreground colors have a sufficient contrast ratio: de tekst en achtergrond hebben voldoende contrast om de tekst goed leesbaar te maken.
* Document has a <title> element: de pagina heeft een titel die in het browsertabblad wordt weergegeven.
* <html> element has a lang attribute: de taal van de pagina is aangegeven, zodat een screenreader de juiste uitspraak kan gebruiken.
* Heading elements appear in a sequentially-descending order: de koppen volgen een logische volgorde, wat helpt bij het navigeren door de inhoud.
* Document has a main landmark: de pagina heeft een herkenbaar hoofdgedeelte, waardoor gebruikers van hulpsoftware de belangrijkste inhoud makkelijker kunnen vinden.

Deze resultaten laten zien dat de homepage op verschillende onderdelen aan toegankelijkheidsrichtlijnen voldoet. De geslaagde automatische controles betekenen niet dat de website volledig toegankelijk is; daarvoor zijn ook handmatige tests nodig.

## Handmatige tests

### 1. Toetsenbordnavigatie

Ik heb de homepage van Projectenleer getest met alleen mijn toetsenbord. Hiervoor heb ik de Tab- en Shift + Tab-toetsen gebruikt.

**Bevindingen**

<img width="360" height="101" alt="Scherm­afbeelding 2026-10-29 om 16 43 08" src="https://github.com/user-attachments/assets/1452ab63-79ef-4d2c-bf6c-c6d7c598d652" />

<img width="309" height="78" alt="Scherm­afbeelding 2026-10-29 om 16 43 32" src="https://github.com/user-attachments/assets/9c888469-3a90-4708-9901-d0a5b46a4262" />

* Alle menu-links, knoppen en andere links zijn bereikbaar met het toetsenbord.
* De focus is duidelijk zichtbaar.
* De volgorde waarin de elementen geselecteerd worden is logisch.
* Ik kwam tijdens het navigeren niet vast te zitten.
* Er is een ‘Spring naar content’-link waarmee je direct naar de hoofdinhoud kunt gaan.

**Conclusie**

De toetsenbordnavigatie werkt goed op de onderdelen die ik heb getest. De zichtbare focus en de link om naar de hoofdinhoud te springen maken de website prettiger toegankelijk voor toetsenbordgebruikers.


### 2. Screenreadertest (VoiceOver)

Ik heb de homepage van Projectenleer getest met VoiceOver op mijn Mac.

**Bevindingen**

* VoiceOver las de onderdelen van de navigatiebalk voor.
* Het logo, dat ook een link naar de homepage is, had geen herkenbare naam.
* De titel en ondertitel werden goed voorgelezen.
* Links en knoppen werden duidelijk benoemd.
* De koppen waren herkenbaar.
* De afbeeldingen werden goed voorgelezen.
* De inhoud werd in een logische volgorde voorgelezen.

**Conclusie**

De homepage is op de meeste geteste onderdelen goed te gebruiken met een screenreader. Een verbeterpunt is het logo: dit moet een herkenbare naam krijgen, zodat gebruikers weten dat de link naar de homepage leidt.

### 3. Interactieve elementen

Ik heb de interactieve elementen op de homepage van Projectenleer getest.

**Bevindingen**

*De links in het navigatiemenu werken zoals verwacht.
*De link ‘Spring naar content’ brengt je naar de hoofdinhoud.
*De namen en functies van de links en knoppen zijn duidelijk.
*Ik heb tijdens deze test geen andere problemen gevonden.

**Conclusie**

De geteste interactieve elementen werken goed en zijn duidelijk te gebruiken. Wel heeft VoiceOver eerder aangegeven dat het logo, dat naar de homepage linkt, geen herkenbare naam heeft.

### 4. Headings en landmarks

Ik heb de HTML-structuur van de homepage van Projectenleer gecontroleerd. De website is gebouwd met WordPress, waardoor er veel geneste div-elementen in de code staan.

**Bevindingen**

* De koppen (h1, h2 en h3) volgen een logische structuur.
* De website bevat semantische elementen zoals header, nav, main en footer.
* De HTML bevat veel geneste div-elementen, dit zorgt ervoor dat alles voor mij lastig te vinden was.

**Conclusie**

De koppenstructuur en landmarks lijken op basis van mijn controle goed opgebouwd. Hierdoor kunnen bezoekers en screenreaders de verschillende onderdelen van de pagina beter herkennen en navigeren.

