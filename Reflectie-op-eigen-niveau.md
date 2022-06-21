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

## Human Centered Design

## Browser technologies

## Progressive web-apps

## Web-app from Scratch

## Conclusie