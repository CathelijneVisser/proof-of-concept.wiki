## Analyseren:

Ik ben samen met het groepje naar de opdrachtgever gegaan voor de briefing, daar heb ik aantekening gemaakt van wat zij willen en ik heb vragen gesteld wanneer dingen onduidelijk waren.
Na afloop heb ik een debriefing geschreven en hebben we de debriefings binnen het groepje vergeleken en samengevoegd en die opgestuurd naar de opdrachtgever.

## Ontwerpen:

De styling was bij dit project niet belangrijk dus ik heb alleen geschetst om te kijken wat er in de tabel moest komen en om aan de opdrachtgever het plan te kunnen laten zien. Ook heb ik een schets gemaakt over de zero state.

![image](https://github.com/CathelijneVisser/proof-of-concept/assets/112855711/d15b6bf3-ad4b-4a16-b4d3-c9a2ab98f7ca)

Dit is de eerste schets die ik gemakt heb om voor mijzelf uit te tekenen hoe het er uit ging zien.

![image](https://github.com/CathelijneVisser/proof-of-concept/assets/112855711/b39a0507-1616-45bc-833c-38c8f260f5c0)
Ik heb hier geschetst voor de zero state. Ik heb gekeken naar waar ik de tabel en title het beste neer kan zetten.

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

Ik heb een tabel gemaakt waar alle data in word gezet en als de accommodatie niet beschikbaar is op een datum dan wordt het vakje rood en als het wel beschiktbaar is dan wordt het vakje groen.

```js 
<% 
                    const dates=    
                    ['25-11-2023', '02-12-2023' , '09-12-2023' , '16-12-2023' , '23-12-2023'
                    , '30-12-2023' , '06-01-2024' , '13-01-2024' , '20-01-2024' , '27-01-2024' , '03-02-2024',
                    '10-02-2024', '17-02-2024', '24-02-2024', '02-03-2024', '09-03-2024', '16-03-2024', 
                    '23-03-2024', '30-03-2024', '06-04-2024', '13-04-2024', '20-04-2024', '27-04-2024' ];

                   
                        for(let i=0; i < dates.length; i++){
                           
                            if (info.departureDates.includes(dates[i])){
                                %><td class="date" style="--bg-color: green;"><%= info.number %></td><%
                            }
                            else{
                                %><td class="date" style="--bg-color: red;"><%= info.number %></td><%
                            }
                        }
                        
                   %>  
```


Ik heb een sorteer functie gemaakt die de data sorteert op alfabethische volgorde. 
```js
function sortData(sort_property){
  data.sort(function (a, b) {
    if (a[sort_property] < b[sort_property]) {
      return -1
    }
    if (a[sort_property] > b[sort_property]) {
      return 1 
    }
    return 0
  })
}
```

En ik heb een filterfunctie gemaakt waarin ik 

```js
  function filterData(filter, value){
    return data.filter(a => a[filter] == value)
  }
```

## Intergreren:

Ik heb mijn website live gezet door middel van cyclic. Ik had wat errors omdat ik een verkeerde link in mijn variables had gezet.

## Testen:
![image](https://github.com/CathelijneVisser/proof-of-concept/assets/112855711/6ae82921-3223-4380-877f-3055226961f5)


Ik heb een lighthouse test gedaan, waar een goede score uit kwam. 
Maar je kan niet in de dropdowns komen door middel van een focus alleen maar met de hover dus dit moet nog aangepast worden. Ik heb hier geen tijd voor gehad dus ik heb er een issue voor aangemaakt. Je kan ook niet horizontaal door de tabel scrollen met de pijltjes toetsen. Hier heb ik ook een issue voor aangemaakt.

Ik heb een html validator gedaan. In mijn linkjes wordt in de url spaties gebruikt omdat ik er data uit de API in zet. Ik weet niet hoe ik dit zou kunnen oplossen. En mijn section heeft geen title.


![image](https://github.com/CathelijneVisser/proof-of-concept/assets/112855711/4afad79f-789f-4476-92b5-3859f8d7d918)

Ik heb een performance test gedaan. Daaruit kwam een score van 99%. 

