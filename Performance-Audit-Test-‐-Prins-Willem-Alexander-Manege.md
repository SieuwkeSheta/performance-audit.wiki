# Performance Audit Test | [Prins Willem Alexander Manege](https://www.pwamanege.nl/)

De tests zijn uitgevoerd in de browser ‘Chrome’ (versie 147.0.7727.56) en in de incognitomodus.

## Lighthouse Performance test
### Mobile test
<img width="500" alt="image" src="https://github.com/user-attachments/assets/25b69752-8fef-4575-8237-6aab5d3491d6" />


Problemen❌:
- Minimize main-thread work: 
- Reduce JavaScript execution time: Verkort de uitvoeringstijd van JavaScript
- Reduce unused JavaScript: Gebruik minder/ verwijder ongebruikte JavaScript
- Image elements do not have explicit width and height: `<img>`-elementen hebben geen duidelijke `width` of `height`
- Minify JavaScript: Gebruik minder Javascript
- Reduce unused CSS: Gebruik minder/ verwijder ongebruikte CSS
- Avoid enormous network payloads: 
- Avoid long main-thread tasks:
- Avoid non-composited animations:  

Goede uitkomsten (passed audits)✔️:
- Document request latency:
- Duplicated JavaScript: 
- INP breakdown:
- Legacy JavaScript: Er wordt geen onnodig gebruik gemaakt van polyfills en er wordt gekeken naar Baseline features
- Modern HTTP:
- Optimize viewport for mobile: De viewport is geoptimaliseerd voor de telefoon
- Minify CSS: Er is weinig tot geen onnodige CSS
- User Timing marks and measures:
- Page didn't prevent back/forward cache restoration: De website kan goed herstart worden vanaf de geschiedenis navigatie met de opgeslagen cache, dus de website kan snel herstart worden en hoeft niet opnieuw informatie in te laden vanuit de geschiedenis navigatie.

### Desktop test
<img width="500" alt="image" src="https://github.com/user-attachments/assets/08e80a9c-6d7b-4967-838d-16237e87989f" />

Verschillen:
- Op desktop wordt er weinig tot geen onnodige JavaScript gebruikt, daardoor is de uitvoerings tijd van JavaScript korter
- De 'main-thread work' is geminimaliseerd, daardoor wordt de website sneller geladen

## PageSpeed Insights
### Mobile test
<img width="500" alt="image" src="https://github.com/user-attachments/assets/85d74df9-c94a-490a-935b-dbec590354e5" />

Verschillen met de Lighthouse test:
- Volgens PageSpeed wordt er minder JavaScript gebruikt, waardoor de uitvoerings tijd van JavaScript korter is
- Volgens PageSpeed is de 'main-thread work' geminimaliseerd, daardoor wordt de website sneller geladen

### Desktop test
<img width="500" alt="image" src="https://github.com/user-attachments/assets/4bb7b62c-396d-4016-b6e0-6187252db3ad" />

Verschil met de Lighthouse test:
- Volgens PageSpeed wordt de eerste network request snel uitgevoerd, doordat er minder / geen redirects worden gemaakt. 

## WebPageTest
<img width="500" alt="image" src="https://github.com/user-attachments/assets/d6c722cc-cee1-4b1a-a20a-b5216cbb3f6f" />

<img width="500" alt="image" src="https://github.com/user-attachments/assets/613e0915-3e7a-4df4-97b2-42848895330b" />

Verklaring performance problemen:
- Op verschillende regels in de waterfall worden nieuwe 'network request' gedaan, bijvoorbeeld voor het opvragen van Fonts, daardoor duurt het opbouwen van de website langer. 
- Het inladen van fotos duurt lang.
- De uitvoerings tijd van JavaScript is gemiddeld lang.
