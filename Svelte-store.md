# Svelte store

Svelte store is een onderdeel van Svelte. Met Svelte store kan je, net zoals met Redux bij React, een global state gebruiken voor je gehele app.

Svelte store heeft drie soorten state:

- Readable state: Onveranderlijke state die altijd dezelfde waarde teruggeeft.
- Writable state: Veranderlijke state waarvan je de waarde kan herdefiniëren.
- Derived state: State dat is afgeleidt van andere state, of waardes.

## Store aanmaken

Svelte store biedt voor elke soort state een functie die je kan aanroepen en toewijzen aan een variabele.

```js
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

Ik heb voor mijn eigen app twee store bestanden aangemaakt: data en clock. Deze twee bestanden hebben hun eigen store variabelen die horen bij de naam van het bestand. In de data store heb ik state voor de data en de variabelen die de data filtert, en voor de clock heb ik state voor de klokvisualisatie.

```js
// Data store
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
  return () => {} // Een function returnen is verplicht, en wordt gerund wanneer het aantal subscribers terug naar 0 gaat. Dit gaat niet gebeuren, dus dat zit wel goed.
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

```js
// Clock store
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

Al deze variabelen gebruik op verschillende plekken in de app. Wanneer je bijvoorbeeld naar een nieuwe sectie in het artikel scrollt, worden wat filter-variabelen aangepast, waardoor de rdwData opnieuw wordt gefilterd en filteredData een nieuwe waarde krijgt. Of wanneer je over een parkeergebied in de datavisualisatie hovert, wordt de tooltipVisible op true gezet en krijg je een mooie tooltip te zien in de datavisualisatie. hotSpots worden ook op verschillende plekken gebruikt, waaronder de datavisualisatie zelf.

Het is erg fijn om alles op een vaste plek te hebben, in plaats van verspreidt over de gehele app. Zo hoef je geen properties door te passen naar components, maar kan je ze gewoon importeren waar je ze nodig hebt. Je moet altijd wel oppassen dat je niet alles in je store zet, want je kan sommige dingen ook wel in 1 component laten.

Voor mijn ClockData component, waar ik al mijn parkeergebieden plot op de grafiek, gebruik ik variabelen van beide stores die ik van daaruit importeer:

```html
<script>
  import {
    currentParkingArea,
    radialLine,
    tooltipVisible,
  } from '../../store/clock'
  import { filteredData, timeType } from '../../store/data'

  let group

  function mouseOverHandler(data) {
    return () => {
      currentParkingArea.set(data)
      tooltipVisible.set(true)
    }
  }

  function mouseOutHandler() {
    tooltipVisible.set(false)
  }
</script>

<style>
  .data-group {
    pointer-events: none;
  }
  .dot {
    pointer-events: all;
  }
  .dot-has-time {
    fill: black;
  }
  .dot-has-no-time {
    fill: darkgray;
  }
</style>

<g bind:this={group} class="data-group">
  {#each $filteredData as datum, index (datum.id + datum.description + index)}
    <circle
      class="dot"
      on:mouseover={mouseOverHandler(datum)}
      on:mouseout={mouseOutHandler}
      class:dot-has-time={($timeType === 'opening' && datum.openingHours[0]) || ($timeType === 'closing' && datum.openingHours[1])}
      class:dot-has-no-time={($timeType === 'opening' && !datum.openingHours[0]) || ($timeType === 'closing' && !datum.openingHours[1])}
      transform="translate({$radialLine([datum]).slice(1).slice(0, -1)})"
      r="4" />
  {/each}
</g>
```

De circles gebruiken timeType en radialLine om de css class en locatie te bepalen, en gebruiken tooltipVisisble en currentParkingArea om d.m.v. hover states de tooltip met het juiste parkeergebied te tonen.
