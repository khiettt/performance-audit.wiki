# Performance Audit - Klein&Co 

## Lighthouse Performance test:

Ik heb een lighthouse performance test uitgevoerd op de website van Klein&Co. 

<hr>

### Mobile

Dit zijn de test resultaten. Zoals je ziet is de resultaat best laag. Bij [diagnostics](#diagnostics) Zie je hoe ik alles ga ontleden en uitzoeken wat er fout is. 

<img width="500" height="563" alt="Scherm­afbeelding 2026-04-16 om 14 39 44" src="https://github.com/user-attachments/assets/d0eff0f5-3e0b-4dc9-8079-cf9ba6c93d65" />

<hr>

#### Diagnostics

1. De _**back/forward cache feature**_ wordt geblokeert

 Klein&Co gebruikt een video van Vimeo (een externe player), Vimeo heeft zijn eigen JavaScript en gebruikt waarschijnlijk een `unload` event dat blokkeert de _**back/forward cache feature**_

2. Er is **_ongebruikte CSS_** gevonden

Ongebruikte CSS kan de pagina vertragen. Er kan 12.1 KiB bespaart worden als de onnodige CSS verwijderd wordt. 

3. Ongebruikte JavaScript

Het berekenen van de scripts wordt door twee gedeeld. Als je de script van Google reCAPTCHA verwijderd bespaar je 157.4 KiB en de overige script is 25.9 KiB. Dus je kan wel tot 183 KiB besparen als de onnodige Javascript verwijderd wordt.

4. Grote netwerkpayloads

Door enorme netwerkpayloads kan het de gebruiker ook echt geld kosten. Het is mogelijk dat het laden van de pagina's veel meer tijd kost en als de gebruiker zijn/haar mobiele data gebruikt kost dat ook meer data. Het verminder van de netwerkpayloads is dus goed voor de ervaring van de gebruiker. 

5. long main-thread tasks

Er zijn twee lange taken gevonden die veel tijd kosten om te laden. 100 ms en 71 ms worden als lang gezien. Dat kan er voor zorgen dat de pagina wat minder snel reageert. 


<img width="654" height="223" alt="Scherm­afbeelding 2026-04-16 om 14 47 23" src="https://github.com/user-attachments/assets/d4bd861b-1e01-4dcf-945d-7d68b851610f" />

<hr>

#### Passed audits

* De pagina laadt snel
* De website is niet te druk opgebouwd
* Er wordt geen dubbele code geladen
* De pagina blijft stabiel (springt niet raar heen en weer)
* De website reageert goed als je klikt
* De verbinding met de server is snel en modern
* De site werkt goed op mobiel
* De code is netjes “opgeschoond” en kleiner gemaakt
* Er wordt gemeten hoe snel de site is
* De code van de site werkt snel
* De browser heeft het niet te druk
* Animaties zijn soepel en niet zwaar
* Afbeeldingen verspringen niet tijdens het laden

<hr>

### Desktop

## De verschillen tussen mobile en desktop

**Wat is het zelfde gebleven?**

* Er is **_ongebruikte CSS_** gevonden
* Ongebruikte JavaScript
* Grote netwerkpayloads

<img width="554" height="562" alt="Scherm­afbeelding 2026-04-16 om 18 18 12" src="https://github.com/user-attachments/assets/17439218-e163-4919-b232-0ced04f0322c" />

<hr>

# PageSpeed Insights

De website van Klein&Co heb ik ook door de [PageSpeed Insights](https://pagespeed.web.dev/) test door gevoerd. Zoals je ziet zijn de resultaten veel lager dan bij de lighthouse test. Hieronder vertel ik meer over de verschillen. 

<img width="658" height="731" alt="Scherm­afbeelding 2026-04-19 om 19 17 25" src="https://github.com/user-attachments/assets/bc6837c1-51a1-44ee-bc52-3fcdb1742e1f" />

### Analyse
 
Hoewel de uitslag veel lager is dan bij de lighthouse test zijn de diagnostics het zelfde. Opnieuw komen de zelfde foutmeldingen voor:
* Ongebruikte Javascript 
* Ongebruikt CSS
* Grote netwerkpayloads
* Lange taken in thread

<hr>

## Desktop versie

Als ik kijk naar de desktop versie, komen de zelfde foutmeldingen voor.

<img width="658" height="699" alt="Scherm­afbeelding 2026-04-19 om 19 27 38" src="https://github.com/user-attachments/assets/c354afdb-1c82-4243-bfd6-6135bc806d19" />

### diagnostics:

* Ongebruikte CSS
* Ongebruikte JavaScript
* Grote netwerkpayloads
* long main-thread tasks


### De verschillen tussen Lighthouse en PageSpeed Insights

Hoewel PageSpeed Insight en Lighthouse de zelfde engine gebruiken, biedt Pagespeed Insight een realistischer beeld van hoe gebruikers een site daadwerkelijk ervaren. Dat komt omdat PageSpeed Insight echte gebruikers data gebruikt oftewel Chrome User Experience Report (CrUX) 


**Wat is het zelfde gebleven?**
* De foutmeldingen zijn het zelfde gebleven. 
* mobile blijft trager dan desktop 


**Wat zijn de verschillen?**

De performance geven een lagere uitkomst, dat komt door: 
* De uitkomst verschillen in de metrics 
* PadeSpeed Insight gebruikt echte gebruikers data 
* PadeSpeed Insight test op google server en niet local net als Lighthouse 

<hr>

## WebPageTest

De waterfall test ziet er redelijk goed uit. Vooral de LCP (1,69 seconden) en de CLS (0,001) scoren erg goed. Dit betekent dat de belangrijkste content snel zichtbaar wordt en dat de pagina tijdens het laden vrijwel niet verspringt.

Bij het bekijken van de waterfall viel op dat er veel **render-blocking requests** aanwezig zijn. Deze bestaan het meest uit CSS-bestanden. Render-blocking bestanden moeten eerst geladen worden voordat de browser de pagina volledig kan laten zien.

Verder maakt de website gebruik van externe bronnen zoals Google Fonts, Font Awesome en Google reCAPTCHA. Deze zorgen voor extra verzoeken naar externe servers, dit kan invloed hebben op de laadtijd.

<img width="614" height="610" alt="Scherm­afbeelding 2026-06-13 om 11 38 14" src="https://github.com/user-attachments/assets/9194e4fe-4d8d-4725-82dc-d0c2e363be4a" />

<img width="614" height="610" alt="Scherm­afbeelding 2026-06-13 om 12 35 51" src="https://github.com/user-attachments/assets/455cda4f-7eba-45a3-8043-3c10b2f30f9d" />


### Verbeterpunten 

Een mogelijk verbeterpunt is het verminderen van het aantal CSS-bestanden. Hierdoor zijn er minder render-blocking requests nodig voordat de pagina kan worden weergegeven. Daarnaast kan worden onderzocht of het mogelijk is om fonts lokaal te hosten in plaats van via Google Fonts. Dit kan het aantal externe verzoeken verminderen en mogelijk zorgen voor een snellere laadtijd.
















