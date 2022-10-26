# Lighthouse

Ik heb de website als eerst getest met Lighthouse en dit is de score van de website. 

<img width="700" alt="Screenshot 2022-10-24 at 11 53 23 AM" src="https://user-images.githubusercontent.com/106411511/197499940-598500f7-ecca-4283-9fd5-8706a0240838.png">

## WAVE: Web Accessibility Evaluation Tools

Voor meer duidelijkheid van wat er allemaal mis was had ik ook een andere tool gevonden via [Web Developer](https://chrome.google.com/webstore/detail/web-developer/bfbameneiokkgbdmiekhjnmfkcnldhhm/related). Ik heb daar een test gevonden van [WAVE](https://wave.webaim.org/report#/workjam.com) waar je ook een uitleg krijgt van waarom heb belangrijk is dat het wel goed gedaan moet worden. 

Je kan ook specifiek zien of de headers goed zijn gebruikt.

<img width="1761" alt="Screenshot 2022-10-26 at 8 19 43 PM" src="https://user-images.githubusercontent.com/106411511/198105286-198c19cf-c053-4e91-819b-f880e3ce110a.png">

## Errors

### Background and foreground colors do not have a sufficient contrast ratio.

Het kleurcontrast van de buttons is niet goed, dit is niet fijn voor mensen die niet goed kunnen zien en/of kleurenblind zijn. Dit zou je makkelijk kunnen oplossen door de roze kleur wat donkerder te maken. 

<img width="455" alt="Screenshot 2022-10-26 at 8 10 52 PM" src="https://user-images.githubusercontent.com/106411511/198103591-8169d13e-4895-420f-80ae-d1acb9f257e4.png">


### Heading elements are not in a sequentially-descending order

De headers zijn niet goed gebruikt, dit heeft Lighthouse aangegeven en met de tool van WAVE kon ik ook zien waar het precies mis is gegaan, dus dat is wel een fijne tool om ook nog ernaast te gebruiken.  

<img width="455" alt="Screenshot 2022-10-26 at 8 23 01 PM" src="https://user-images.githubusercontent.com/106411511/198105905-a6908bb2-7283-47b7-85fb-5b34e0337e85.png">
<img width="1598" alt="Screenshot 2022-10-26 at 8 26 13 PM" src="https://user-images.githubusercontent.com/106411511/198106518-83f8d9e6-f5db-4e9b-9a44-957b6aed79f3.png">


### Links do not have a discernible name

Niet alle linkjes hebben een naam gekregen die het goed beschrijft. Dit is wel belangrijk om te hebben voor bijvoorbeeld, screenreaders. Dit zou je heel makkelijk kunnen aanpassen door een goeie beschrijving toe te voegen 

<img width="457" alt="Screenshot 2022-10-26 at 8 29 07 PM" src="https://user-images.githubusercontent.com/106411511/198107036-a8a43728-d349-4d20-9eda-b42feea47abe.png">

## Passed Audits

Er zijn ook wel dingen goed gegaan op de site van WorkJam.

### Image elements have [alt] attributes.

De afbeeldingen hebben een alt gekregen in de code. Dit zorgt ervoor dat screen# readers een beschrijving kunnen geven van wat er te zien in op de afbeelding. 

### < html > element has a [lang] attribute & <html> element has a valid value for its [lang] attribute.

De [lang] attribute zorgt ervoor dat een screenreader de juiste taal gebruikt.

### < video > elements contain a < track > element with [kind="captions"]

Dit is handig voor slechthorende en dover mensen. 

### [aria-*] attributes have valid values

Hierdoor kunnen screenreaders  hun werk doen.
