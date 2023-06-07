<p>Level30Wizards wilt een E-Commerce stack om gemakkelijk en snel een webshop op te kunnen zetten voor toekomstige klanten. Deze stack moet plug and play zijn en moet kunnen worden gekoppeld aan het desbetreffende E-commerce systeem.</p>
<p>Ik ga daarom een onderzoek doen naar de beste opties voor bepaalde onderdelen van de stack en key points waar rekening mee gehouden moet worden tijdens het bouwen.</p>
<p>Ik ga onderzoek doen naar de volgende punten:</p>
<ul>
<li>JavaScript Framework
<ul>
<li>Page speed</li>
<li>Developer experience</li>
</ul>
</li>
<li>Content Management System (CMS)
<ul>
<li>UX</li>
<li>Shopify Intergratie</li>
<li>Localization</li>
<li>Aantal users</li>
<li>Content Delivery API</li>
</ul>
</li>
<li>E-Commerce Backend
<ul>
<li>UX</li>
<li>Aantal languages</li>
<li>Aantal currencies</li>
</ul>
</li>
<li>CSS Framework / Strategy
<ul>
<li>Speed</li>
<li>Critical CSS</li>
<li>Nesting</li>
<li>Developer Experience</li>
<li>Variables en theming</li>
</ul>
</li>
</ul>
<h1>JavaScript Framework</h1>
<p>Het framework is de kern van de stack. Op basis hiervan wordt een groot deel van de rest van de stack ook gedefinieerd. Als we gaan kijken naar populariteit zijn er 3 frameworks waarmee vergeleken kan worden. Next.js (React), SvelteKit (Svelte) &amp; Hydrogen (Remix → React)</p>
<p>Ik ga voor het framework onderzoek daarom ook kijken naar de features van deze 3 frameworks</p>
<ul>
<li>SvelteKit</li>
<li>Next.js</li>
<li>Hydrogen</li>
</ul>
<p>Zowel next als sveltekit bezitten over de belangrijkste key features die een webshop moet hebben, bijvboorbeeld: SSG, SSR, API endpoints, data loading, etc.</p>
<h2>Page speed</h2>
<p>Om page speed te testen heb ik van beide frameworks een lege nieuwe app gemaakt zonder extra packages. Vervolgens heb ik beide frameworks getest met behulp van lighthouse en kwam hier tot de conclusie dat <strong>SvelteKit</strong> de winnaar is wat betreft page speed.</p>
<p>Om de page speed te testen heb ik van alle frameworks een nieuwe app gemaakt zonder extra packages. Vervolgens heb ik de frameworks getest met behulp van Google Lighthouse. Hier kwam uit dat de performance over het algemeen goed was voor alle 3 de opties.</p>
<h3>Next</h3>
<p><img src="https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f2b8e460-46ac-4954-8114-731eee27bfe5/Untitled.png" alt="Untitled"></p>
<h3>SvelteKit</h3>
<p><img src="https://s3-us-west-2.amazonaws.com/secure.notion-static.com/2c14db3f-291d-4e7e-b0ba-2934f74c6d39/Untitled.png" alt="Untitled"></p>
<h3><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong>Hydrogen</strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></h3>
<p><img src="https://s3-us-west-2.amazonaws.com/secure.notion-static.com/6ad8c20a-2c27-42f2-abe1-f0f416258b3b/Untitled.png" alt="Untitled"></p>
<h2>Developer Experience</h2>
<p>Als we gaan kijken naar de Developer Experience van frameworks hebben beide frameworks mooie features.</p>
<h3>Next.js</h3>
<ul>
<li>JSX/TSX Syntax, sterke templating.</li>
<li>Groot ecosysteem wat betreft packages</li>
<li>Ingebouwde ISR (Incremental Site Regenartion)</li>
<li>Wizards zijn bekened met Next → makkelijk op te pakken</li>
</ul>
<h3>SvelteKit</h3>
<ul>
<li>Minimalist code. Minder code met hetzelfde resultaat als react</li>
<li>Ingebouwde state management</li>
<li>Ingebouwde transitions voor animaties</li>
<li>Super snel</li>
<li>Makkelijke learning curve</li>
</ul>
<h3>Hydrogen</h3>
<ul>
<li>Gebouwd op Remix, houd zich bezig met de web standards!</li>
<li>Geoptimaliseerd voor Shopify</li>
<li>Veel utilities voor het bouwen een webshop</li>
<li>Groot ecosysteem van pacakges (React)</li>
</ul>
<p>Ik heb in de eerste instantatie gekeken naar Svelte en React, later kwam hier ook nog Hydrogen bij na een gesprek gehad te hebben met Mees Rutten. Hierin kwam naar voren dat Hydrogen een hele goeie optie kon zijn omdat het speciaal gemaakt was voor het maken van E-commerce websites als je gebruik gaat maken van Shopify.</p>
<p><em>Een code example vergelijking van Svelte en React</em></p>
<p><img src="https://s3-us-west-2.amazonaws.com/secure.notion-static.com/584b43ac-5803-4b6d-9f93-9ba29977f9b4/Untitled.png" alt="Untitled"></p>
<h2>Conclusie</h2>
<p>Voor de E-commerce stack is het belangrijk dat het snel en makkelijk te gebruiken is. Vergeleken met Next is SvelteKit een stuk meer minimalistisch en veel overzichtelijker (als je dat zelf zo inricht). Maar omdat Hydrogen al beschikt over super veel belangrijke features, hooks en components, is het voor het bouwen van een E-commerce website de beste optie. Daarnaast heeft het ook goeie performance wat erg belangrijk is voor een commerce site.</p>
<h1>Content Management System (CMS)</h1>
<p>Voor het content management systeem heb ik gekeken naar veel verschillende services maar heb er uiteindelijk 3 gekozen om verder naar te kijken.</p>
<ul>
<li>HygraphCMS</li>
<li>DatoCMS</li>
<li>Contentful</li>
</ul>
<p>Bij deze CMS’en is het belangrijk dat het makkelijk te gebruiken is voor zowel de developer als de klant. Daarnaast is het ook een must dat het de mogelijkheid heeft voor een e-commerce intergratie.</p>
<h2>UX</h2>
<p>Level30Wizards heeft tot nu toe vaak Contentful gebruikt als CMS. De DX van dit CMS is erg goed maar de UX wat minder. Ze hebben in het verleden al een keer een gids moeten schrijven over het gebruik van Contentful en zelfs een online course gegeven aan een klant om te laten zien hoe alles in elkaar zit. Het liefst wil je dit voorkomen en daarom is Contentful wat betreft UX geen goeie optie. HygraphCMS ziet er al een stuk beter uit maar er wordt nog wel veel gebruik gemaakt van technische termen die misschien lastig te begrijpen zijn voor klanten. Als je gaat kijken naar DatoCMS valt het op dat het een beetje op wordpress lijkt. Dato oogt een stuk rustiger waardoor het wat makkelijker te gebruiken is vergeleken met de rest. Daarom denk ik DatoCMS de beste optie is wat betreft UX.</p>
<h3>Tests</h3>
<p>Onddanks dat ik kan vinden dat iets gebruikersvriendelijk is betekent het niet gelijk dat dat zo is. Ik ben uit mezelf redelijk tech savvy en weet hoe meeste CM Systemen in elkaar zitten. Daarom heb ik een paar user test gedaan met personen die geen verstand hebben van een CMS.</p>
<p>Ik heb ze de opdracht gegeven om een nieuwe BlogPost aan te maken binnen ieder CMS. Dit heb ik opgedeeld in een paar taken.</p>
<ol>
<li>Ga naar de blog post content pagina</li>
<li>Vul al velden in</li>
<li>Upload een plaatje</li>
<li>Publiceer de blogpost</li>
</ol>
<p>Al deze acties heb ik getimed. Wanneer een gebruiker te lang vast zat, heb ik een hint gegeven. Dit zijn de testresultaten</p>
<h3>Contenful</h3>


Gebruiker | Aantal Hints | Totaal tijd | Errors | Feedback
-- | -- | -- | -- | --
K. Vink (22) | 2 | 01m 25s | 1 | Onoverzichtelijk
E. Korver (54) | 4 | 02m 15s | 3 | Te moeilijk
M. Korver (58) | 3 | 01m 46s | 2 | Onduidelijk met knoppen
R. Bruijn (32) | 2 | 01m 37s | 2 | Te veel op het scherm tergelijkertijd
Y. Sluis (65) | 5 | 2m 50s | 5 | Niet voor oudjes


<p>Het is lastig om een keuze te maken voor het CMS. Ik zou mijn keuze van CMS baseren op de klant.</p>
<p>Contenful valt al snel af om dat het niet gebruikervriendelijk is en wat features mist binnen bijv. de Content Delivery API.</p>
<p>Als de klant een beetje technische kennis heeft en het niet nodig is om meer dan 2 talen te supporten, dan zou ik kiezen voor <strong>HygraphCMS</strong>.</p>
<p>Als de klant minder technisch is en UX/UI dus erg belangrijk is en/of de klant heeft meer dan 2+ talen nodig, dan kan er gekozen worden voor <strong>DatoCMS</strong>.</p>
<h1>E-Commerce Backend</h1>
<p>Als je kijkt naar mogelijkheden voor de E-commerce backend mogelijkheden zijn er 2 opties die het meest populair zijn. Dat zijn Shopify en BigCommerce. De API van BigCommerce is totaal niet fijn om mee te werken en aangezien Hydrogen werkt met Shopify is dit al snel een betere optie voor de backend.</p>
<p>Shopify wordt over het algemeen erkend als een van de beste e-commerceplatforms en biedt verschillende voordelen voor ondernemers die een succesvolle webshop willen opzetten.  Shopify heeft hun eigen framework, Hydrogen. Hydrogen is speciaal gemaakt voor het bouwen van Shopify stores.</p>
<p>Shopify beschikt over een uitgebreide functionaliteit en beschikt over veel tools om het beheren van een webshop makkelijker te maken. Denk hierbij aan voorraad, betalingen en campagnes. Daarnaast heeft shopify een eenvoudige intergratie, vooral als je met een framework zoals Hydrogen gaat werken.</p>
<h2>Aantal languages &amp; languages</h2>
<p>Voor deze stack een afweging doen wat betreft localization. Na het lezen van een post van AskPhill kwam het volgende naar voren:</p>
<blockquote>
<p>“If building on Hydrogen, merchants would be forced into building multiple instances of their store, subsequently multiplying their workload and reversing
one of the key reasons to go headless in the first place”</p>
</blockquote>
<h1>CSS Framework / Strategy</h1>
<p>Voor de CSS strategy ga ik kijk naar 2 opties.</p>
<ul>
<li>TailwindCSS</li>
<li>CSS modules met SASS</li>
</ul>
<h2>Speed</h2>
<p>Zowel Tailwind als CSS modules zijn tegenwoordig super snel omdat het allebei native CSS solutions zijn i.p.v. CSS doormiddel van JavaScript.</p>
<p>CSS met JS is misschien heel fijn voor de Developer Experience maar niet voor de ervaring van de eindgebruiker, vooral niet op low-end devices met slechte internet verbinding.</p>
<h2>Critical CSS</h2>
<p>Tailwind is heel erg geoptimaliseerd wat CSS betreft. Het laad alleen de benodige CSS in per page en is daarom ook erg efficient. Met CSS modules kan je hetzelfde bereiken door de critical CSS als eerst in te laden en daarna pas de rest. Wat betreft critical CSS zijn beide opties hiervoor geschikt.</p>
<p>Het is wel handig om te kijken naar een plugin zoals bijvoorbeeld <a href="https://www.npmjs.com/package/critical">critical</a> om een critical.css file te genereren.</p>
<h2>Nesting</h2>
<p>Zowel Tailwind als CSS hebben support voor CSS nesting.</p>
<h2>Developer Experience</h2>
<p>Tailwind helpt met super snel creeeren van UI’s, doordat ze gebruik maken van utility classes hoef je alleen de juiste class toe te passen voor de gewilde styles. Het grote nadeel hiervan is dat je HTML er niet mooi uit komt te zien omdat je zo veel classes gebruikt.</p>
<h2>Variables en theming</h2>
<p>Met CSS modules kan je doormiddel van CSS variables makkelijk alle CSS property values aanpassen. Hiermee kan je een eigen theming strategy bedenken. Tailwind daarintegen heeft ingebouwde theming door middel van een tailwind config file. In deze config file kan je alle styles aanpassen voor CSS properties, breakpoints en kleuren. Dit kan je doen voor meerdere thema’s. Zo kan je gemakkelijk van thema wisselen zonder al te veel CSS te hoeven te veranderen. Daarnaast kan je met tailwind ook gemakelijk component classes of eigen utility classes maken om development nog sneller te maken.</p>
<h3>Conclusie</h3>
<p>Bij de CSS strategie komt het vooral neer op personal preference. Ik zou in dit geval CSS modules aanraden omdat ik weet dat Level30Wizards hier eerder mee heeft gewerkt en dit prima te gebruiken is. Tailwind zou ook een mooie optie zijn maar hier zit wel weer een learning curve aan en het nadeel dat je HTML structuur er niet mooi uit komt te zien met zo veel classes.</p>
<h1>Conclusie en aanraders</h1>
<p>Mijn conclusie en advies aan Level30Wizards is het volgende.</p>
<h3><strong><strong>JavaScript framework</strong></strong></h3>
<p>Hydrogen is voor het bouwen van E-commerce sites erg handig, het bezit over ingebouwde functies die het bouwen van een webshop makkelijker en sneller maken. (Data fetching, analytics, SEO, caching). Daarnaast is het ook nog eens geoptimalisserd voor performance. Het enige minpunt is localization. Localization met headless shopify is niet standaard ingebouwd en hiervoor moet je meerdere shops aanmaken. Een mogelijke workaround hiervoor is het gebruiken van Shopify voor de SKU’s en de pricing en een headless CMS gebruiken voor alle content.</p>
<p><img src="https://s3-us-west-2.amazonaws.com/secure.notion-static.com/8fb980b7-e920-487d-bf55-e1aefcb11ada/Untitled.png" alt="Untitled"></p>
<h3><strong><strong><strong><strong><strong><strong><strong>E-commerce backend</strong></strong></strong></strong></strong></strong></strong></h3>
<p>Shopify is de beste optie aangezien het integreert met Hydrogen en dat de perfercte combinatie is.</p>
<h3><strong><strong><strong>CMS</strong></strong></strong></h3>
<p>Voor het CMS is het belangrijk dat er content pagina’s gemaakt kunnen worden. Omdat Shopify het mogelijk maakt om pagina’s en ook menu items te maken voor het gebruik in de frontend, is shopify zelf het makkelijkst te gebruiken als CMS. Stel dat de klant behoefte heeft aan meer mogelijkheden en of vormen van content dan raad ik aan om hiervoor Sanity te gebruiken omdat deze de beste Shopify intergratie heeft voor het maken en aanpassen van content.</p>
<h3><strong><strong><strong><strong><strong>CSS Strategy</strong></strong></strong></strong></strong></h3>
<p>Voor de CSS strategy raad ik CSS modules aan met PostCSS. Hierdoor kunnen er plugins gebruikt worden waarmee je de features van CSS kan uitbreiden. Tailwind was natuurlijk ook nog een optie maar dit kan zorgen voor cluttered HTML en valt niet in de smaak bij de wizards.</p>
<h2>Bronnen</h2>
<ul>
<li><a href="https://hydrogen.shopify.dev/">Shopify Hydrogen</a></li>
<li><a href="https://kit.svelte.dev/">SvelteKit</a></li>
<li><a href="https://nextjs.org/">Next.js</a></li>
<li><a href="https://www.askphill.com/shopify-hydrogen-patta-tommy/">AskPhill</a></li>
<li><a href="https://vercel.com/">Vercel</a></li>
</ul>
Level30Wizards wilt een E-Commerce stack om gemakkelijk en snel een webshop op te kunnen zetten voor toekomstige klanten. Deze stack moet plug and play zijn en moet kunnen worden gekoppeld aan het desbetreffende E-commerce systeem. 

Ik ga daarom een onderzoek doen naar de beste opties voor bepaalde onderdelen van de stack en key points waar rekening mee gehouden moet worden tijdens het bouwen.

Ik ga onderzoek doen naar de volgende punten:

- JavaScript Framework
    - Page speed
    - Developer experience
- Content Management System (CMS)
    - UX
    - Shopify Intergratie
    - Localization
    - Aantal users
    - Content Delivery API
- E-Commerce Backend
    - UX
    - Aantal languages
    - Aantal currencies
- CSS Framework / Strategy
    - Speed
    - Critical CSS
    - Nesting
    - Developer Experience
    - Variables en theming

# JavaScript Framework

Het framework is de kern van de stack. Op basis hiervan wordt een groot deel van de rest van de stack ook gedefinieerd. Als we gaan kijken naar populariteit zijn er 3 frameworks waarmee vergeleken kan worden. Next.js (React), SvelteKit (Svelte) & Hydrogen (Remix → React) 

Ik ga voor het framework onderzoek daarom ook kijken naar de features van deze 3 frameworks

- SvelteKit
- Next.js
- Hydrogen

Zowel next als sveltekit bezitten over de belangrijkste key features die een webshop moet hebben, bijvboorbeeld: SSG, SSR, API endpoints, data loading, etc.

## Page speed

Om page speed te testen heb ik van beide frameworks een lege nieuwe app gemaakt zonder extra packages. Vervolgens heb ik beide frameworks getest met behulp van lighthouse en kwam hier tot de conclusie dat **SvelteKit** de winnaar is wat betreft page speed.

Om de page speed te testen heb ik van alle frameworks een nieuwe app gemaakt zonder extra packages. Vervolgens heb ik de frameworks getest met behulp van Google Lighthouse. Hier kwam uit dat de performance over het algemeen goed was voor alle 3 de opties.

### Next

![image](https://github.com/DaanKorver/level30wizards-commerce/assets/30351629/69dd2d5f-d0ef-4673-9511-360356a22f93)

### SvelteKit

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/2c14db3f-291d-4e7e-b0ba-2934f74c6d39/Untitled.png)

### **************************Hydrogen**************************

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/6ad8c20a-2c27-42f2-abe1-f0f416258b3b/Untitled.png)

## Developer Experience

Als we gaan kijken naar de Developer Experience van frameworks hebben beide frameworks mooie features.

### Next.js

- JSX/TSX Syntax, sterke templating.
- Groot ecosysteem wat betreft packages
- Ingebouwde ISR (Incremental Site Regenartion)
- Wizards zijn bekened met Next → makkelijk op te pakken

### SvelteKit

- Minimalist code. Minder code met hetzelfde resultaat als react
- Ingebouwde state management
- Ingebouwde transitions voor animaties
- Super snel
- Makkelijke learning curve

### Hydrogen

- Gebouwd op Remix, houd zich bezig met de web standards!
- Geoptimaliseerd voor Shopify
- Veel utilities voor het bouwen een webshop
- Groot ecosysteem van pacakges (React)

Ik heb in de eerste instantatie gekeken naar Svelte en React, later kwam hier ook nog Hydrogen bij na een gesprek gehad te hebben met Mees Rutten. Hierin kwam naar voren dat Hydrogen een hele goeie optie kon zijn omdat het speciaal gemaakt was voor het maken van E-commerce websites als je gebruik gaat maken van Shopify.

*Een code example vergelijking van Svelte en React*

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/584b43ac-5803-4b6d-9f93-9ba29977f9b4/Untitled.png)

## Conclusie

Voor de E-commerce stack is het belangrijk dat het snel en makkelijk te gebruiken is. Vergeleken met Next is SvelteKit een stuk meer minimalistisch en veel overzichtelijker (als je dat zelf zo inricht). Maar omdat Hydrogen al beschikt over super veel belangrijke features, hooks en components, is het voor het bouwen van een E-commerce website de beste optie. Daarnaast heeft het ook goeie performance wat erg belangrijk is voor een commerce site.

# Content Management System (CMS)

Voor het content management systeem heb ik gekeken naar veel verschillende services maar heb er uiteindelijk 3 gekozen om verder naar te kijken.

- HygraphCMS
- DatoCMS
- Contentful

Bij deze CMS’en is het belangrijk dat het makkelijk te gebruiken is voor zowel de developer als de klant. Daarnaast is het ook een must dat het de mogelijkheid heeft voor een e-commerce intergratie.

## UX

Level30Wizards heeft tot nu toe vaak Contentful gebruikt als CMS. De DX van dit CMS is erg goed maar de UX wat minder. Ze hebben in het verleden al een keer een gids moeten schrijven over het gebruik van Contentful en zelfs een online course gegeven aan een klant om te laten zien hoe alles in elkaar zit. Het liefst wil je dit voorkomen en daarom is Contentful wat betreft UX geen goeie optie. HygraphCMS ziet er al een stuk beter uit maar er wordt nog wel veel gebruik gemaakt van technische termen die misschien lastig te begrijpen zijn voor klanten. Als je gaat kijken naar DatoCMS valt het op dat het een beetje op wordpress lijkt. Dato oogt een stuk rustiger waardoor het wat makkelijker te gebruiken is vergeleken met de rest. Daarom denk ik DatoCMS de beste optie is wat betreft UX.

### Tests

Onddanks dat ik kan vinden dat iets gebruikersvriendelijk is betekent het niet gelijk dat dat zo is. Ik ben uit mezelf redelijk tech savvy en weet hoe meeste CM Systemen in elkaar zitten. Daarom heb ik een paar user test gedaan met personen die geen verstand hebben van een CMS.

Ik heb ze de opdracht gegeven om een nieuwe BlogPost aan te maken binnen ieder CMS. Dit heb ik opgedeeld in een paar taken.

1. Ga naar de blog post content pagina
2. Vul al velden in
3. Upload een plaatje
4. Publiceer de blogpost

Al deze acties heb ik getimed. Wanneer een gebruiker te lang vast zat, heb ik een hint gegeven. Dit zijn de testresultaten

### Contenful

| Gebruiker | Aantal Hints | Totaal tijd | Errors | Feedback |
| --- | --- | --- | --- | --- |
| K. Vink (22) | 2 | 01m 25s | 1 | Onoverzichtelijk |
| E. Korver (54) | 4 | 02m 15s | 3 | Te moeilijk |
| M. Korver (58) | 3 | 01m 46s | 2 | Onduidelijk met knoppen |
| R. Bruijn (32) | 2 | 01m 37s | 2 | Te veel op het scherm tergelijkertijd |
| Y. Sluis (65) | 5 | 2m 50s | 5 | Niet voor oudjes |

### Hygraph

| Gebruiker | Aantal Hints | Totaal tijd | Errors | Feedback |
| --- | --- | --- | --- | --- |
| K. Vink (22) | 1 | 01m 04s | 0 | Simpel maar lastige termen voor iemand zonder kennis over “entries” |
| E. Korver (54) | 4 | 01m 36s | 1 | Nederlandse vertaling zou fijn zijn |
| M. Korver (58) | 3 | 01m 12s | 0 | Lekker overzichtelijk |
| R. Bruijn (32) | 2 | 01m 11s | 0 | Makkelijker dan de vorige |
| Y. Sluis (65) | 5 | 1m 26s | 2 | Mis nederlandse opties (vertaling) |

### DatoCMS

| Gebruiker | Aantal Hints | Totaal tijd | Errors | Feedback |
| --- | --- | --- | --- | --- |
| K. Vink (22) | 0 | 45s | 0 | “Clean” |
| E. Korver (54) | 4 | 01m 02s | 0 | Plaatjes uploaden zag er wat onnodig uitgebreid uit |
| M. Korver (58) | 3 | 58s | 0 | Straight to the point |
| R. Bruijn (32) | 2 | 54s | 1 | “Gewoon prima toch” |
| Y. Sluis (65) | 5 | 1m 08s | 1 | Oogt fijn |
1. *DatoCMS*
2. *Contentful*
3. *******HygraphCMS*******

![Screenshot from 2023-04-20 14-45-50.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/d71d555d-316c-459d-bb8e-7cc5d1b5014b/Screenshot_from_2023-04-20_14-45-50.png)

![Screenshot from 2023-04-20 14-45-16.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/64f61946-1fe1-49f3-b7bb-3b2e5b9044e9/Screenshot_from_2023-04-20_14-45-16.png)

![Screenshot from 2023-04-20 14-44-35.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/470d3c83-74de-4670-ad8e-beac26bd5605/Screenshot_from_2023-04-20_14-44-35.png)

### Test uitslag

Uit alle tests is gebleken dat Dato toch het meest in de smaak viel bij meeste mensen. Nu is het al snel met een CMS dat het redelijk technisch kan zijn wat betreft de termen maar Dato heeft wel volgens de test de makkelijkste ervaring voor de gebruiker.

### Sanity

Na het CMS onderzoek heb ik nog een gesprek gehad met Mees van Level30Wizards over localization en CMS content. Hierbij kwam naar voren dat het misschien handig was om iemand bij AskPhill te vragen hoe de developers daar het op zouden lossen. Ik heb gesproken met Oliver Claxton via LinkedIn over dit probleem. Meeste Hydrogen builds bij AskPhill zijn 1 taal en 1 currency. Oliver was niet bekend met de “beste” optie maar raadde wel Sanity aan aangezien dit CMS de beste Shopify intergratie heeft. Hierin kan je namelijk de custom metadata fields ook aanpassen. Helaas, net zoals de andere systemen, kun je producten niet direct aanpassen, dit kan alleen via Shopify zelf.

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f767c720-34a1-479d-8bc0-1fd1abdc755d/Untitled.png)

## Shopify Intergratie

Alle 3 de systemen beschikken over een shopify intergratie. Met deze intergratie kan je de JSON ophalen die je normaal uit de Shopify API. Het is in dit geval dus niet mogelijk om de content van de producten aan te passen binnen het desbetreffende CMS. Voor een E-commerce backend zoals BigCommerce is dit hetzelfde.

### Alternatief

Hygraph heeft een mooi voorbeeld waarbij ze stripe gebruiken als checkout. Hierbij hebben ze de producten staan binnen het CMS en wordt de checkout en betaling allemaal via Stripe geregeld. Dit is een mooi alternatief aangezien je nu niet meer hoeft te wisselen tussen 2 soorten systemen. De template is abstract genoeg om hem ook via Dato of Contentful toe te kunnen passen.

[**[Template van Hygraph](https://github.com/hygraph/hygraph-commerce-starter)**](https://github.com/hygraph/hygraph-commerce-starter)

## Localization

HygraphCMS en Contentful hebben in 2 locales in de gratis plan. DatoCMS heeft in vergelijking tot deze systemen 5x zoveel locales. Dato heeft de mogelijkheid om 10 locales toe te voegen in het gratis plan. Daarom is het overduidelijk dat Dato wint op gebied van locales.

## Aantal users

Wat aantal users betreft wint Contenful. DatoCMS kan maar 1 persoon per project op de free plan, Hygraph kan er 3 en Contenful kunnen er wel 5 personen worden toegevoegd. 

## Content Delivery API

Alle 3 de systemen beschikken over een Content Delivery API. De API van Contentful is nogal mager dus deze valt al snel af. Hygraph en DatoCMS beschikken beide over een uitgebreide API voor Content Delivery, maar DatoCMS heeft nog een extra feature die niet binnen Hygraph valt en dat is namelijk de mogelijkheid om ook video’s via deze API te kunnen leveren. Daarom is op dit gebied DatoCMS de winnaar.

## Vergelijking van features

| Feature | DatoCMS | HygraphCMS | Contentful |
| --- | --- | --- | --- |
| Shopify Intergratie | ✅ | ✅ | ✅ |
| Aantal locales | 10 | 2 | 2 |
| Aantal users (collaberators) | 1 | 3 | 5 |
| Bandbreedte per maand | 10GB | 100GB | 100GB |
| Opslag | 200MB | ? | ? |
| Aantal Rollen | 3 | 2 | 4 |
| Aantal Projects | 3 | ? | ? |
| API Calls per maand | 100k | 1M | 1M |

Het is lastig om een keuze te maken voor het CMS. Ik zou mijn keuze van CMS baseren op de klant.

Contenful valt al snel af om dat het niet gebruikervriendelijk is en wat features mist binnen bijv. de Content Delivery API.

Als de klant een beetje technische kennis heeft en het niet nodig is om meer dan 2 talen te supporten, dan zou ik kiezen voor **HygraphCMS**.

Als de klant minder technisch is en UX/UI dus erg belangrijk is en/of de klant heeft meer dan 2+ talen nodig, dan kan er gekozen worden voor **DatoCMS**.

# E-Commerce Backend

Als je kijkt naar mogelijkheden voor de E-commerce backend mogelijkheden zijn er 2 opties die het meest populair zijn. Dat zijn Shopify en BigCommerce. De API van BigCommerce is totaal niet fijn om mee te werken en aangezien Hydrogen werkt met Shopify is dit al snel een betere optie voor de backend.

Shopify wordt over het algemeen erkend als een van de beste e-commerceplatforms en biedt verschillende voordelen voor ondernemers die een succesvolle webshop willen opzetten.  Shopify heeft hun eigen framework, Hydrogen. Hydrogen is speciaal gemaakt voor het bouwen van Shopify stores. 

Shopify beschikt over een uitgebreide functionaliteit en beschikt over veel tools om het beheren van een webshop makkelijker te maken. Denk hierbij aan voorraad, betalingen en campagnes. Daarnaast heeft shopify een eenvoudige intergratie, vooral als je met een framework zoals Hydrogen gaat werken.

## Aantal languages & languages

Voor deze stack een afweging doen wat betreft localization. Na het lezen van een post van AskPhill kwam het volgende naar voren:

> “If building on Hydrogen, merchants would be forced into building multiple instances of their store, subsequently multiplying their workload and reversing 
one of the key reasons to go headless in the first place”
> 

# CSS Framework / Strategy

Voor de CSS strategy ga ik kijk naar 2 opties.

- TailwindCSS
- CSS modules met SASS

## Speed

Zowel Tailwind als CSS modules zijn tegenwoordig super snel omdat het allebei native CSS solutions zijn i.p.v. CSS doormiddel van JavaScript. 

CSS met JS is misschien heel fijn voor de Developer Experience maar niet voor de ervaring van de eindgebruiker, vooral niet op low-end devices met slechte internet verbinding.

## Critical CSS

Tailwind is heel erg geoptimaliseerd wat CSS betreft. Het laad alleen de benodige CSS in per page en is daarom ook erg efficient. Met CSS modules kan je hetzelfde bereiken door de critical CSS als eerst in te laden en daarna pas de rest. Wat betreft critical CSS zijn beide opties hiervoor geschikt. 

Het is wel handig om te kijken naar een plugin zoals bijvoorbeeld [[critical](https://www.npmjs.com/package/critical)](https://www.npmjs.com/package/critical) om een critical.css file te genereren.

## Nesting

Zowel Tailwind als CSS hebben support voor CSS nesting.

## Developer Experience

Tailwind helpt met super snel creeeren van UI’s, doordat ze gebruik maken van utility classes hoef je alleen de juiste class toe te passen voor de gewilde styles. Het grote nadeel hiervan is dat je HTML er niet mooi uit komt te zien omdat je zo veel classes gebruikt.

## Variables en theming

Met CSS modules kan je doormiddel van CSS variables makkelijk alle CSS property values aanpassen. Hiermee kan je een eigen theming strategy bedenken. Tailwind daarintegen heeft ingebouwde theming door middel van een tailwind config file. In deze config file kan je alle styles aanpassen voor CSS properties, breakpoints en kleuren. Dit kan je doen voor meerdere thema’s. Zo kan je gemakkelijk van thema wisselen zonder al te veel CSS te hoeven te veranderen. Daarnaast kan je met tailwind ook gemakelijk component classes of eigen utility classes maken om development nog sneller te maken. 

### Conclusie

Bij de CSS strategie komt het vooral neer op personal preference. Ik zou in dit geval CSS modules aanraden omdat ik weet dat Level30Wizards hier eerder mee heeft gewerkt en dit prima te gebruiken is. Tailwind zou ook een mooie optie zijn maar hier zit wel weer een learning curve aan en het nadeel dat je HTML structuur er niet mooi uit komt te zien met zo veel classes.

# Conclusie en aanraders

Mijn conclusie en advies aan Level30Wizards is het volgende.

### ****JavaScript framework****

Hydrogen is voor het bouwen van E-commerce sites erg handig, het bezit over ingebouwde functies die het bouwen van een webshop makkelijker en sneller maken. (Data fetching, analytics, SEO, caching). Daarnaast is het ook nog eens geoptimalisserd voor performance. Het enige minpunt is localization. Localization met headless shopify is niet standaard ingebouwd en hiervoor moet je meerdere shops aanmaken. Een mogelijke workaround hiervoor is het gebruiken van Shopify voor de SKU’s en de pricing en een headless CMS gebruiken voor alle content.

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/8fb980b7-e920-487d-bf55-e1aefcb11ada/Untitled.png)

### **************E-commerce backend**************

Shopify is de beste optie aangezien het integreert met Hydrogen en dat de perfercte combinatie is.

### ******CMS******

Voor het CMS is het belangrijk dat er content pagina’s gemaakt kunnen worden. Omdat Shopify het mogelijk maakt om pagina’s en ook menu items te maken voor het gebruik in de frontend, is shopify zelf het makkelijkst te gebruiken als CMS. Stel dat de klant behoefte heeft aan meer mogelijkheden en of vormen van content dan raad ik aan om hiervoor Sanity te gebruiken omdat deze de beste Shopify intergratie heeft voor het maken en aanpassen van content.

### **********CSS Strategy**********

Voor de CSS strategy raad ik CSS modules aan met PostCSS. Hierdoor kunnen er plugins gebruikt worden waarmee je de features van CSS kan uitbreiden. Tailwind was natuurlijk ook nog een optie maar dit kan zorgen voor cluttered HTML en valt niet in de smaak bij de wizards.

## Bronnen

- [[Shopify Hydrogen](https://hydrogen.shopify.dev/)](https://hydrogen.shopify.dev/)
- [[SvelteKit](https://kit.svelte.dev/)](https://kit.svelte.dev/)
- [[Next.js](https://nextjs.org/)](https://nextjs.org/)
- [[AskPhill](https://www.askphill.com/shopify-hydrogen-patta-tommy/)](https://www.askphill.com/shopify-hydrogen-patta-tommy/)
- [[Vercel](https://vercel.com/)](https://vercel.com/)