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
  //   cleanedData.length <= 0 ? displayEmptyState() : hideEmptyState();
  return cleanedData;
};

// CLEANING
function addSpaces(authors) {
  const fixedSpacing = authors.replaceAll(",", ", ");
  return fixedSpacing;
}

module.exports = dataParser;

```

## Human Centered Design

## Browser technologies

## Progressive web-apps

## Web-app from Scratch

## Conclusie