# Code/design -Presentatie
## Minicursussen
> Badr

Tijdens ons gesprek met opdrachtgever Charley heb ik de tijd genomen om het nieuwe ontwerp van de [minicursussenpagina](https://visual-thinking-three.vercel.app/minicursussen/basisvormen) te presenteren. Ik legde duidelijk uit waarom ik het oude ontwerp had gewijzigd: de oude versie gebruikte JavaScript, waardoor de pagina onbruikbaar was wanneer JavaScript was uitgeschakeld, wat nadelig was voor de eindgebruiker.

Het nieuwe ontwerp dat ik heb gemaakt, is veel gebruiksvriendelijker. Charley vond dit nieuwe ontwerp goed en gaf toestemming om het te gebruiken in plaats van het oude.

## Pull request review 
> Danique

Op woensdag 24 april heb ik samen met Joost gezeten om te kijken naar een pull request die ik had ingediend. Deze pull request ontbrak nog aan een aantal dingen, waaronder het benoemen van querys en arrays in een html file.

Eerst:
```
  const methods = data.method[0];
```

Nu:
```
  const method = data.method;
```

Tot slot hebben we ook de file namen aangepast, zoals de files in het queries mapje. Deze heetten namelijk: url.js & url2.js
Dit is natuurlijk niet best.
Zo ziet de nieuwe naam eruit.

<img src='https://github.com/Daniquedejong/visual-thinking/assets/112856683/94d112a5-2b30-4c29-95d5-e58e2bf25697' width=40%>

##  Filter 
> Badr

Deze week 16 heb ik mijn studiegenoot Danique eindelijk mijn filter gepresenteerd. Ze was blij omdat het goed werkt. Ik heb haar mijn code laten zien zodat ze deze mogelijk kan gebruiken voor haar eigen project. Daarnaast heb ik uitgelegd waarom de server-side filter beter is dan de client-side versie die ik eerst had gemaakt: de server-side filter is efficiënter, vermindert de belasting op de client, en kan beter omgaan met grote datasets.




