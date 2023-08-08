## Analyseren🦋

Ik heb eerst om te beginnen de uitleg gelezen in de INSTRUCTIONS. 

***

Daarna heb ik een website uitgekozen om te testen in Pagespeed Insights.

De website die ik heb uitgekozen is Wikipedia. [Wikipedia](https://nl.wikipedia.org/wiki/Hoofdpagina)

## Testen🦋

Nadat ik de website Wikipedia heb getest op [PageSpeed Insights](https://pagespeed.web.dev/analysis/https-nl-wikipedia-org-wiki-Hoofdpagina/hk9bkid1ps?form_factor=mobile)

De uitkomst hiervan is te zien op deze pagina. 

[Uitslag PageSpeed Insights Mobiel](https://pagespeed.web.dev/analysis/https-nl-wikipedia-org-wiki-Hoofdpagina/hk9bkid1ps?form_factor=mobile)

[Uitslag Pagespeed Insights Desktop](https://pagespeed.web.dev/analysis/https-nl-wikipedia-org-wiki-Hoofdpagina/hk9bkid1ps?form_factor=desktop)

<img width="700" alt="Scherm­afbeelding 2023-08-08 om 12 52 25" src="https://github.com/anoukbruinn/performance-matters-performance-audit/assets/112856687/d5891e4e-c23a-4696-a0f0-0c8b6a1ac63a">


<img width="700" alt="Scherm­afbeelding 2023-08-08 om 12 53 58" src="https://github.com/anoukbruinn/performance-matters-performance-audit/assets/112856687/4bd4a662-199e-43f0-b43e-e7e42459f007">


## Metrics

### LCP 

LCP staat voor The Largest Contentful Paint. LCP betekent als het ware de laadsnelheid van een webpagina, maar dan vooral naar het grootste zichtbare element tot de hele pagina volledig is geladen. 

De LCP van deze pagina is 1,2. Dit is goed, omdat dit 2,5 of lager moet zijn. Hier zou dus niet echt een verbetering in hoeven komen. 

Als dit wel had gemoeten dan zou dit kunnen door de grootte van de stylesheet aan te passen. Of door de stylesheet in de html toe te voegen. Dit omdat je dan extra netwerkverzoeken vermijd. 

### CLS 

CLS staat voor Cumulative Layout Shift. CLS is een indicator die meet/berekent hoeveel visuele stabiliteit er is op een webpagina tijdens het laden. Het meet de stabiliteit, deze moet tussen de 0 en de 0,1 zitten. Met stabiliteit wordt er bedoeld dat er geen beweging in de layout moet komen. 

De CLS voor deze pagina is 0,1. Deze is dus goed. Als deze niet goed zou zijn, dan zijn er wel oplossingen. Je moet altijd eerst een aantal dingen checken. Bijvoorbeeld Afbeeldingen zonder afmetingen, Advertenties, insluitingen en iframes zonder dimensies, Dynamisch geïnjecteerde inhoud en nog veel meer dingen. Als deze opgelost worden dan zou het al kunnen verbeteren.

### FCP

FCP staat voor First Contentful Paint. Makkelijker gezegd betekent dit de meetsnelheid van het komen op de website en wanneer er iets te zien is. 

De uitslag van deze pagina is 1,2. Een goede score is tussen de 0 en 1,8. Deze score is dus goed. Er hoeft niks verbeterd te worden. Als dit wel zo zou zijn dan zou dat op deze manier kunnen. Je zou je de prestatie audit Lighthouse uit kunnen voeren. Hierin staat duidelijk alles waar je dan aandacht moet besteden.

### SI

SI staat voor Speed Index, een meetinstrument voor een website. Het bepaalt de laadtijd van zichtbare delen op de pagina. Deze kan je bijvoorbeeld ook zien in Lighthouse. Speed index is belangrijk bij de SEO samen met de TTI en FCP. Hiermee kan je de website optimaliseren.

De SI van deze website is 1,0. Deze is dus goed, als het niet goed zou zijn dan zou je deze kunnen verbeteren door bijvoorbeeld: 
* Afbeeldingen optimaliseren
* Serverreactietijd verlagen (TTFB)
* CDN gebruiken ( CDN staat voor Content Delivery Network) dit verdeeld de content over verschillende servers. 

### TBT

TBT staat voor Total Blocking Time. De TBT van deze website is 10 ms. Dit is goed. Dit is een meetmethode voor het laden van een pagina. Het meet hoelang het duurt voordat er voorbij een blokkade is. 

Als deze verbeterd moet worden zijn er een aantal punten waar je aan kunt denken.   
* Zo min mogelijk JavaScript.
* Verwijder niet gebruikte Google Fonts.
* Gebruik zo min mogelijk externe scripts. 
* etc.

## Uitslag test 

<img width="600" alt="Scherm­afbeelding 2023-04-18 om 14 49 24" src="https://user-images.githubusercontent.com/112856687/232857952-1dade2cc-cb27-402e-9a41-8896ed0ed004.png">





