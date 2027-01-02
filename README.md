# Biljart Trainer

Een mobiele webapp om biljartpatronen te tekenen, op te slaan en te beheren.

## Publiceren via GitHub Pages

1. Open de repository-instellingen: https://github.com/ecknest-jpg/biljart-trainer/settings/pages
2. Kies bij **Build and deployment** voor **Deploy from a branch**.
3. Selecteer branch **main** en map **/(root)**.
4. Klik op **Save**.
5. Wacht tot GitHub Pages de website heeft gepubliceerd.

De app is daarna bereikbaar via:

https://ecknest-jpg.github.io/biljart-trainer/

## Versie

De huidige versie is **1.0.20** (zie `version.json`). Houd het versienummer in `index.html` en `version.json` altijd gelijk; de app controleert dat bij het opstarten.

## Let op

Patronen worden voorlopig lokaal in de browser opgeslagen. Gebruik **Export back-up** om een reservekopie te bewaren. De gegevens synchroniseren nog niet automatisch tussen apparaten.

De tafel is een verticale matchtafel met een vaste coördinatenruimte van 400 × 800. Inzoomen verandert alleen het zichtbare deel, niet de opgeslagen posities.

De twee voorbeeldpatronen (Effect/English) worden één keer toegevoegd. Eigen wijzigingen eraan blijven daarna behouden. Het zijn nog benaderingen van de boekfoto's, geen exacte reconstructies.

Baldikte en effect staan per patroon als `thickness` (0 = vol, 100 = net gemist), `objectSide` (Links of Rechts) en `effect` (`x` en `y` in balstralen vanaf het midden van de speelbal, `y` naar beneden).

## Patronen uit het boek

Een boekpatroon wordt opgemeten op de foto: eerst het perspectief corrigeren op de diamonds en rasterlijnen, daarna ballen en lijnen meten. Zulke patronen hebben `bookTable: true` (kleuren van de boektekening) en lijnen met `mode: 'book'` (alle punten verbonden, `arrows` geeft de pijlpunten). `kind: 'priority'` is een groen voorrangsstreepje bij een klospassage en `kind: 'cue'` de keu; daar is bewust geen knop voor. Wat niet in het boek staat, blijft leeg: `thickness: null` en `effect: null` betekenen "niet ingevuld".
