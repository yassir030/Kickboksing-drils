# KICK PAD — Shadow Trainer

Een simpele, responsive kickboks-trainer voor telefoon en laptop. De app is gemaakt als één zelfstandige HTML-pagina en gebruikt geen framework, npm-pakketten, account, database of externe API.

## Wat zit erin?

- **Boxing basics:** jab, cross, hook, uppercut en combinaties als visuele cues.
- **Kickboxing mix:** dezelfde stoot-cues plus eenvoudige kick-cues.
- **Instelbare training:** 30, 45, 60 of 90 seconden per ronde; 1–4 rondes; 10, 20 of 30 seconden rust.
- **Virtuele pads:** de oefening en positie wisselen automatisch.
- **Camera-overlay:** optioneel live camerabeeld met de pads erbovenop.
- **Geluid en volledig scherm:** korte geluidssignalen en een fullscreen-weergave.
- **Responsive:** ontworpen voor mobiele schermen en laptops.

## Starten

Open index.html in een moderne browser. De trainer werkt ook zonder camera.

### Camera gebruiken

Cameratoegang werkt alleen in een veilige browsercontext, bijvoorbeeld via HTTPS (GitHub Pages) of localhost. Open de pagina op je iPhone in Safari, druk op **Camera aan** en geef toestemming. Plaats je telefoon stevig en buiten je bewegingsruimte.

De camera wordt alleen als live voorbeeld in de browser getoond. De app neemt niets op en uploadt geen beelden.

## Publiceren met GitHub Pages

In deze repository staat een GitHub Actions-workflow in .github/workflows/deploy.yml.

1. Open **Settings → Pages** in de repository.
2. Stel bij **Build and deployment** de **Source** in op **GitHub Actions**.
3. Open **Actions** en controleer de workflow **Deploy KICK PAD to GitHub Pages**.
4. Na een geslaagde deployment staat de website op:

   https://yassir030.github.io/Kickboksing-drils/

De workflow publiceert de bestanden uit de repository automatisch bij iedere push naar main.

## Eerlijke beperking van deze eerste versie

De virtuele pads geven visuele aanwijzingen en wisselen van plek. De app herkent nog **niet automatisch** of een echte stoot of trap is uitgevoerd. Er is dus geen automatische hit-score of bewegingsanalyse. De camera is op dit moment alleen een live achtergrond voor de overlay.

## Veilig gebruik

Dit is bedoeld voor rustig shadowboxing-/fitness-oefenen in de lucht, niet voor contact met personen of voorwerpen. Doe eerst een warming-up, houd voldoende ruimte vrij, zet je telefoon of laptop stabiel buiten bereik en stop wanneer je pijn, duizeligheid of ongemak voelt. Gebruik voor contacttraining begeleiding van een gekwalificeerde trainer.

## Techniek

- index.html — HTML, CSS en JavaScript in één bestand.
- .github/workflows/deploy.yml — automatische GitHub Pages-deployment.
- Geen externe fonts, scripts, afbeeldingen of runtime-dependencies.
