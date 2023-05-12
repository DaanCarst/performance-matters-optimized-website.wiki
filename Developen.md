## Data uit API

Tijdens de develop fase ben ik begonnen door data uit een api op te halen om die content vervolgens te kunnen tonen op de website. Dit heb ik gedaan met EJS. Hiermee heb ik een pagina gemaakt waar alle partners van vervoerregio op komen te staan, daarbinnen zit ook weer een pagina waar alle links binnen die partner te zien zijn.

![](https://cdn.discordapp.com/attachments/793090681010257933/1106481010079715449/Screenshot_2023-05-12_091940.jpg)

``` html
<% partnerData.urls.forEach(url=> { %>
            <div class="partner-cube">
                <div class="partner-content">
                    <h2><%= url.website.titel %></h2>
                    <a class="partners__link" target="_blank" href="<%= url.url %>"><%= url.url %></a>
                </div>
                <section class="check-button">
                    <a href="/toolboard?id=<%= url.id %>"><img src="/assets/globe-outline.svg" class="globe" alt="check button"></a>
                </section>
            </div>
<%})%>
```

## Styleguide

Ook heb ik gewerkt aan de styleguide. Hier heb ik pagina's gemaakt waar je info kan zien wat betreft hoe de website in elkaar zit betreffend styling.

[Link styleguide](https://wesleyschorel.github.io/styleguide-vervoerregio-sprint10/)

## Performance

Om een goede performance te hebben ben ik bezig geweest om onder andere lazy loading toetevoegen op bepaalde images zodat die pas inladen wanneer het mogelijk is. Ook ben ik bezig geweest met responsive images zodat de laadt tijd van die image beter word aan de hand van het groote van het scherm.

## Feedback

Wij hebben als groep elkaar ook vaak feedback gegeven op de pagina's die wij hebben gemaakt. Een voorbeeld dat ik feedback heb gegeven hier is op de home pagina die Rick heeft gemaakt. Hij was hier bezig om een image goed responsive te maken, ik heb hier de tip gegeven om een cropped image te gebruiken voor kleinere schermen aangezien die erg breed was.
```html
<picture id="uitleg-container-wide-img"> 
                <source media="(min-width: 69em)" 
                    srcset="/assets/wettelijk-small.avif 320w, 
                    /assets/wettelijk-medium.avif 640w, 
                    /assets/wettelijk.avif 1024w"/>
                <source srcset="/assets/wettelijk-small-crop.avif 2x,
                /assets/wettelijk-small-crop.avif 1x" />
                <img loading="lazy" id="wide-img" src="/assets/wettelijk.avif" 
                alt="Beeldje van wettelijkheid"/>
</picture>
```
