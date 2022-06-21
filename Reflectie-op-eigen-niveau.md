![](https://github.com/TristanVarewijck/oba-junior-chatbot/blob/main/public/assets/readme/Reflectie.png)
Op deze pagina ga ik vertellen welke vakken ik heb toegepast bij het maken van De meesterproef. Ik ga uitleggen wat het is wat ik in deze vakken heb geleerd en waarom ik bepaalde stof wel en niet heb toegepast.  

## Het project
Het project van De meesterproef is het maken van een app als doelgroep kinderen van 6/7 jaar. Op de app moeten deze gebruikers op een gebruiksvriendelijke manier boeken kunnen zoeken. Het project is aangeboden door de OBA en functioneert als update of andere versie van de huidige OBA-junior website.

## CSS to the resque
Los van dat ik CSS to the resque zelf nog niet gehaald heb, heb ik wel nieuwe css technieken toegepast ik heb namelijk Sass (scss) gebruikt voor de css. Ik ben er achter gekomen dat dit super handig is, omdat je met scss gebruik kan maken nesting waardoor je niet veel code meer hoeft te kopiëren. Ook heb ik custom-properties gebruikt wat ik geleerd ehb bij css to the resque en daarnaast heb ik nog gekeken naar mix-ins en include wat handige functies zijn binnen Sass (scss). Je kan hierdoor namelijk partials maken binnen je css bijvoorbeeld van het maken van een vaste list values die je vaker gebruikt over je pagina zoals hieronder; 

```
@mixin reset-list {
  margin: 0; 
list-style-type: none; 
padding: 0;
}

@mixin vertical-list{
@include reset-list; 
display: flex; 
justify-content: space-between; 

li{
 display: inline-block;
    margin: 2em;
}
}

nav ul {
@include vertical-list; 
}

```

## Real-time web
Het vak real-time web is bijna niet toegepast, maar dat komt puur omdat dit vak niet goed terug kwam in onze case we hebben namelijk geen multi-user experience en handelen ook geen data real-time dit doen we niet omdat dit niet nodig was om dit project succesvol te laten slagen. Daarnaast hebben we wel een goeie data management doordat we de data apart schoonmaken in modules en weer terug sturen als de data opgeschoont is. Hiermee bedoel ik dat lege tabellen zijn opgevuld en dat de data die we niet nodig hebben eruit wordt gefiltered. 

Hieronder zie je dat we eerst de keys pakken die we gaan gebruiken en dat de functie ervoor zorgt dat als een key niet bestaat in een data tabel dat hij vervangen wordt door een ander teken dit doen we zodat er geen errors onstaan bij het ophalen, eigenlijk is de API een beetje slordig in elkaar gezet waardoor we dit moeten doen. 

Als laatst returnen we een nieuw data object die nu opgeschoonde waardes vasthoudt. 

```
const dataParser = (data) => {
  const cleanedData = data.map((result) => {
    const myKeys = [
      "summaries",
      "year",
      "titles",
      "authors",
      "id",
      "coverimages",
      "genres",
      "detailLink",
    ];

    // check if a key is absent or not
    myKeys.forEach((key) => {
      key in result ? result[key] : (result[key] = ["-"]);
    });

    return {
      title: result.titles[0],
      summary: result.summaries[0],
      year: result.year,
      img: result.coverimages[1],
      id: result.id,
      authors: addSpaces(result.authors.toString()),
      genres: addSpaces(result.genres.toString()),
      link: result.detailLink,
    };
  });
};

function addSpaces(authors) {
  const fixedSpacing = authors.replaceAll(",", ", ");
  return fixedSpacing;
}
```

## Human Centered Design
Het vak Human Centered Design hebben we veel toegepast niet in de zin dat het specifiek voor 1 persoon was, maar wel voor een hele specifieke doelgroep, namelijk kinderen van 6/7 jaar. We hebben daarom ook voordat we zijn begonnen met het concept bedenken flink onderzoek gedaan naar het gedrag van kinderen en hoe zij deze tijd met digitale technieken omgaan, ook hebben we op de markt gekeken naar wat er op dit moment voor kinderen is en hoe deze producten eruit zien en het belangrijkste waarom ze er zo uit zien. Na dit onderzoek zijn we pas echt begonnen met het onderwerpen van een concept. 

Daarbij hebben we ook meerdere keren gestest met in totaal 6 kinderen dit was handig, omdat we bij de eerste test erachter kwamen dat het nog niet helemaal lekker werkte met de mascotte de kinderen kregen niet echt een band ermee maar bij de tweede test ging het eigenlijk al heel goed. Als we niet getest hadden dan zaten we nog steeds met een product dat misschien niet helemaal aansloot. 

Als verbeterpunt zou ik zeggen dat we misschien meerdere user-scenarios hadden moeten uitschrijven maar door de drukte hebben we dit helaas over ons hoofd gezien. 

## Browser technologies
Het vak browser technologies is niet echt veel terugkomen bij de meesterproef we zijn er namelijk achtergekomen dat OBA gewoon Safari of Chrome gebruikt wat goed gesupporte browsers zijn ook weten we dat als oba een kinder platform maken zoals die van ons dat ze er waarschijnlijk een vaste desktop app van maken (net zoals de tablet bij de Macdonald). Naast dat browser technologies niet echt terug kwam in de meesterproef hebben we wel ervoor gezorgd dat er meerdere @supports zijn voor verschillende CSS properties die niet cross-browser zijn. Ook hebben we een library gebruikt voor het maken van Carroussels wanneer deze library uitvalt dan schakelt het over naar een flex-box slider waardoor je dus geen JS nodig hebt om nog steeds een caroussel gevoel te geven. 

Ook hebben we (bijna) alle animaties met CSS @keyframes gemaakt dit met de gedachte dat we alles zoveel mogelijk met CSS wilde doen zodat wanneer Javascript mocht uitvallen het er nog steeds aantrekkelijk uitziet voor de kids. 

Hieronder zie je een klein voorbeeld van hoe we browser technologies hebben gebruikt. 

```
@supports not (display: grid) {
  .grid-layout {
    float: right;
  }
}

@supports not (box-shadow: 0px 4px 18px rgba(169, 169, 169, 0.15)) {
  .grid-layout section {
    box-shadow: none;
    border: solid 1px lightGray; 
  }
}

// _noScript_ wanneer er geen javascript is verander de section dan in een flex-box slider. 

<noscript>
.caroussel{
display: flex; 
flex-wrap: no-wrap; 
justify-content: space-evenly; 
}
</noscript>
```

## Progressive web-apps

## Web-app from Scratch

## Conclusie