# Svelte store

Svelte store is een onderdeel van Svelte. Met Svelte store kan je, net zoals met Redux bij React, een global state gebruiken voor je gehele app.

Svelte store heeft drie soorten state:

- Readable state: Onveranderlijke state die altijd dezelfde waarde teruggeeft.
- Writable state: Veranderlijke state waarvan je de waarde kan herdefiniëren.
- Derived state: State dat is afgeleidt van andere state, of waardes.

## Store aanmaken

Svelte store biedt voor elke soort state een functie die je kan aanroepen en toewijzen aan een variabele.

```javascript
import { readable, writable, derived } from 'svelte/store'

export const rdwData = readable(data)
export const hotspotData = readable(hotspots)
export const chosenHotspot = writable('Melkweg')
export const currentHotspot = derived(
  [hotspotData, chosenHotspot],
  ([$hotspotData, $chosenHotspot]) =>
    $hotspotData.find(item => item.name === $chosenHotspot)
)
```

In dit voorbeeld hebben we vier state variables: rdwData, hotspotData, chosenHotspot en currentHotspot. De eerste twee zijn readable, de derde writable, en de laatste is een derived state van hotspotData en chosenHotspot. Dat wil zeggen; als een van die twee states veranderd van waarde, krijgt currentHotspot een nieuwe state waarde op basis van de functie die ik meegeef.

## Store state verkrijgen

Store variabelen importeer je gewoon in je Svelte components. Het zijn in feite variabelen die verwijzen naar een store state. Je kan op verschillende manieren de waarde van de state ophalen:

1. Door middel van een subscription.

```html
<script>
  import { chosenHotspot } from './data.js'

  let text

  chosenHotspot.subscribe(value => {
    text = value
  })
</script>

<p>{text}</p>
```

2. Door middel van de `get` functie die je kan importeren van svelte/store. Met deze optie update je component alleen niet wanneer de store state verandert. De get functie wordt maar 1 keer gecallt.

```html
<script>
  import { chosenHotspot } from './data.js'

  let textThatDoesntChange = get(chosenHotspot)
  $: textThatAlsoDoesntChange = get(chosenHotspot)
</script>

<p>{textThatDoesntChange}</p>
<p>{textThatAlsoDoesntChange}</p>
```

3. Door middel van een impliciete subscription

```html
<script>
  import { chosenHotspot } from './data.js'

  $: implicitlySubscribed = $chosenHotspot
</script>

<p>{implicitlySubscribed}</p>
<p>{$chosenHotspot}</p>
```

Beide paragraphs zullen worden geüpdate wanneer de chosenHotspot store van waarde veranderd.

## Svelte store toepassen

Ik heb voor mijn eigen app twee store bestanden aangemaakt: data en clock. Deze twee bestanden hebben hun eigen store variabelen die horen bij de naam van het bestand. In de data store heb ik state voor de data en het aantal keer dat de pagina is geladen (zodat de data tijdig refetcht kan worden), en voor de clock heb ik wat basis state voor de klokvisualisatie.

```javascript
// Data store
import { readable } from 'svelte/store'
import { parseRDWData } from '../modules/data'
import hotspots from '../modules/hotspots.json'
import { retrieveLocalData, storeData } from '../utilities/data'

export const hotspotData = readable(hotspots)

const pageLoadedAmount = () => {
  const storedAmount = localStorage.getItem('loadAmt')
  if (+storedAmount > 9) {
    localStorage.setItem('loadAmt', 0)
    return 0
  }
  localStorage.setItem('loadAmt', +storedAmount + 1)
  return +storedAmount + 1
}

export const rdwData = readable(new Promise(() => {}), set => {
  if (pageLoadedAmount() === 0) {
    parseRDWData()
      .then(data => {
        storeData(data)
        set(data)
      })
      .catch(console.trace)
  } else {
  const storedData = retrieveLocalData()
  if (!storedData)
    parseRDWData()
      .then(data => {
        storeData(data)
        set(data)
      })
      .catch(console.trace)
  else set(storedData)
  // }
})
```

```javascript
// Clock store
import { derived, readable } from 'svelte/store'

export const dimension = readable(960)
export const radius = derived(dimension, $dimension => $dimension / 2 - 6)
export const distanceRadius = derived(
  dimension,
  $dimension => $dimension / 2 - 76
)
```

Deze variabelen vormen de basis van mijn app, en worden voornamelijk gebruikt voor initialisatie. Daarna neemt namelijk de lokale state het over. Hierover vertel ik meer op de [Svelte datavisualisatie pagina](https://github.com/theonejonahgold/frontend-applications/wiki/Svelte-datavisualisatie).

Het is erg fijn om alles op een vaste plek te hebben, in plaats van verspreidt over de gehele app. Zo hoef je geen properties door te passen naar components, maar kan je ze gewoon importeren waar je ze nodig hebt. Je moet altijd wel oppassen dat je niet alles in je store zet, want je kan sommige dingen ook wel in 1 component laten. Daar kwam ik halverwege mijn project achter, waardoor ik mijn store heb gehalveerd van wat het eerst was:

```javascript
import { lineRadial, scaleLinear } from 'd3'
import { derived, readable, writable } from 'svelte/store'
import { chosenHotspot, distances, times, timeType } from './data'

export const dimension = readable(960)
export const radius = derived(dimension, $dimension => $dimension / 2 - 30)
export const distanceRadius = derived(
  dimension,
  $dimension => $dimension / 2 - 91.2
)
export const angleScale = derived(times, $times =>
  scaleLinear()
    .domain($times)
    .range([0, 2 * Math.PI])
)
export const radiusScale = derived(
  [distances, distanceRadius],
  ([$distances, $distanceRadius]) =>
    scaleLinear().domain($distances).range([100, $distanceRadius])
)
export const radialLine = derived(
  [radiusScale, chosenHotspot, angleScale, timeType],
  ([$radiusScale, $chosenHotspot, $angleScale, $timeType]) =>
    lineRadial()
      .radius(d => $radiusScale(d.distanceToHotspot[$chosenHotspot]))
      .angle(d =>
        $angleScale(
          $timeType === 'opening' ? d.openingHours[0] : d.openingHours[1]
        )
      )
)
export const currentParkingArea = writable({})
export const tooltipVisible = writable(false)
```

```javascript

import { always, filter, pipe, unless } from 'ramda'
import { derived, readable, writable } from 'svelte/store'
import { parseRDWData } from '../modules/data'
import hotspots from '../modules/hotspots.json'
import {
  filterDataWithValidHours,
  filterOnDistanceToHotspot,
  filterOnOpeningHours,
} from '../utilities/clock'
import { localStorageIsSupported } from '../utilities/data'

export const hotspotData = readable(hotspots)
export const chosenHotspot = writable('Melkweg')
export const currentHotspot = derived(
  [hotspotData, chosenHotspot],
  ([$hotspotData, $chosenHotspot]) =>
    $hotspotData.find(item => item.name === $chosenHotspot)
)

export const times = writable([0, 12])
export const distances = writable([0, 5])
export const timeType = writable('opening')
export const showInvalidOpeningHours = writable(true)

export const rdwData = readable([], set => {
  const storedData = JSON.parse(localStorage.getItem('data'))
  if (!storedData) parseRDWData().then(set).catch(console.trace)
  else set(storedData)
  return () => {}
})

export const filteredData = derived(
  [distances, chosenHotspot, times, timeType, showInvalidOpeningHours, rdwData],
  ([
    $distances,
    $chosenHotspot,
    $times,
    $timeType,
    $showInvalidOpeningHours,
    $rdwData,
  ]) =>
    pipe(
      filter(filterOnDistanceToHotspot($distances, $chosenHotspot)),
      filter(filterOnOpeningHours($times, $timeType)),
      unless(always($showInvalidOpeningHours), filter(filterDataWithValidHours))
    )($rdwData),
  []
)

rdwData.subscribe(val => {
  if (localStorageIsSupported())
    localStorage.setItem('data', JSON.stringify(val))
})
```

Zo zie je maar weer dat je veel toch wel erg specifiek is voor 1 component, of meerdere keren inzetbaar moet zijn en dus niet afgeleid kan zijn van 1 state. Mijn app gebruikt natuurlijk meerdere diagrammen, en die gebruiken allemaal hun eigen state nu, i.p.v. de verouderde store.

Hoe ik die state gebruik om een datavisualisatie te maken, kan je verder zien op mijn [Svelte datavisualisatie pagina](https://github.com/theonejonahgold/frontend-applications/wiki/Svelte-datavisualisatie) 