## Analyseren:

Ik ben samen met het groepje naar de opdrachtgever gegaan voor de briefing, daar heb ik aantekening gemaakt van wat zij willen en ik heb vragen gesteld wanneer dingen onduidelijk waren.
Na afloop heb ik een debriefing geschreven en hebben we de debriefings binnen het groepje vergeleken en samengevoegd en die opgestuurd naar de opdrachtgever.

## Ontwerpen:

De styling was bij dit project niet belangrijk dus ik heb alleen geschetst om te kijken wat er in de tabel moest komen en om aan de opdrachtgever het plan te kunnen laten zien. Ook heb ik een schets gemaakt over de zero state.

## Bouwen:

Bij het opzetten van de data bleek data door hoe de API gestructueerd is er problemen waren met de data ophalen en laten zien in de html.
Omdat de kamers er meerdere keren in staan voor zowel het aantal man dat in de kamer kan zitten als voor elke datum die bezichbaar is. Dus dat moest gefixed worden met een reduce.

```js
const data = data1.reduce((acc, item) => {
  const existingItem = acc.find((el) => el.variantName === item.variantName);

  if (existingItem) {
    // Voeg de huidige datum alleen toe als deze nog niet in de bestaande item is opgenomen
    if (!existingItem.departureDates.includes(item.departureDate)) {
      existingItem.departureDates.push(item.departureDate);
    }
  } else {
    // Voeg een nieuw item toe met de huidige variantName en datum
    acc.push({
      accomodationId: item.accomodationId,
      dorp: dorpen[item.accomodationId],
      skigebied: skigebieden[item.accomodationId],
      variantName: item.variantName,
      complex_name: item.complex_name,
      numberOfBeds: item.numberOfBeds,
      bedrooms: item.bedrooms,
      duration: item.duration,
      number: item.number,
      departurePricePersons: item.departurePricePersons,
      departureDates: [item.departureDate]
    })
  }
  return acc
}, [])
```

Ik heb een tabel gemaakt waar alle data in word gezet


## Intergreren:

Ik heb mijn website live gezet door middel van cyclic. Ik had wat errors omdat ik een verkeerde link in mijn variables had gezet.

## Testen:
