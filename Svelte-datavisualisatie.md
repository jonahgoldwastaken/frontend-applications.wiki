# Svelte datavisualisatie

Een datavisualisatie maken met Svelte en D3 gaat erg gemakkelijk. De twee frameworks vullen elkaar goed aan, waardoor je niet het gevoel hebt dat je het ene framework forceert om samen te werken met het andere. Wel hebben de frameworks een unieke rol in het maken van de visualisatie voor mij, een rol die misschien net niet helemaal aansluit bij de aanpak van anderen.

## Berekeningen met D3

Ik gebruik D3 namelijk voor het berekenen van schalen en mijn radiale lijn, waarvan ik het laatste gebruik voor het plotten van de parkeergelegenheden op mijn diagram.

Hieronder zie je de JavaScript voor mijn [ClockData component](https://github.com/theonejonahgold/frontend-applications/blob/main/src/components/atoms/ClockData.svelte):

```javascript
import { fade, fly } from 'svelte/transition'
import { cubicInOut } from 'svelte/easing'
import { lineRadial, scaleLinear } from 'd3'
import { dimension, distanceRadius } from '../../store/clock'

export let mouseover // Mouseover event handler
export let mouseout // Mouseout event handler
export let data = [] // Dataset
export let distances // Min- en max-afstand in een array
export let times // Min- en max-tijd in een array
export let timeType // Tijdsoort: 'opening' of 'closing'
export let chosenHotspot // Gekozenhotspot
export let animate // Of de datapuntjes moeten animeren of niet

$: angleScale = scaleLinear()
.domain(times)
.range([0, 2 * Math.PI])
$: radiusScale = scaleLinear()
.domain(distances)
.range([$dimension / 10, $distanceRadius])
$: radialLine = lineRadial()
.radius(d => radiusScale(d.distanceToHotspot[chosenHotspot]))
.angle(d =>
  angleScale(
    d.openingHours[0]
      ? timeType === 'opening'
        ? d.openingHours[0]
        : d.openingHours[1]
      : times[0]
  )
)
```

Dit component heeft als enige taak om de data die het met zich mee krijgt te plotten en eventueel te animeren als ik dat wil. De angleScale bepaald op een minimum- en maximumtijd de hoek waarop een parkeergelegenheid moet komen te staan, en de radiusScale bepaald de afstand tot het middenpunt op basis van de fysieke afstand tot de gekozen hotspot. De radialLine zorgt ervoor dat deze twee schalen juist worden toegepast in het plotten van de parkeergelegenheden. Als een datumpunt geen openingstijden heeft, dan is `d.openingHours[0]` een array met twee `null` waardes. Vandaar die extra ternary.

En hier is de template:

```html
<g class="data-group">
  {#each data as datum (datum.id)}
    <circle
      class="dot"
      on:mouseover={mouseover(datum)}
      on:mouseout={mouseout}
      class:animate
      transition:fade={{ duration: animate ? 200 : 0, easing: cubicInOut }}
      class:dot-has-time={(timeType === 'opening' && datum.openingHours[0]) || (timeType === 'closing' && datum.openingHours[1])}
      class:dot-has-no-time={(timeType === 'opening' && !datum.openingHours[0]) || (timeType === 'closing' && !datum.openingHours[1])}
      transform="translate({radialLine([datum]).slice(1).slice(0, -1)})"
      r="4" />
  {/each}
</g>
```

Voor elk datapunt in mijn doorgegeven dataset maak ik dus een circle aan, met datum.id als unique key. Die circle krijgt een transform attribute mee die translate op basis van mijn radialLine. De datumpunt krijgt een class mee op basis van of het wel of geen openings- of sluitingstijd heeft, en animeert wanneer ik dat wil.

Dit is heel anders dan hoe je het doet met alleen D3, want dan laat je dat framework al het werk doen in method chains. Ik vind dit echter een overzichtelijkere manier om de SVG op te bouwen. Aangezien SVG ook een XML format is, ligt het dichtbij HTML. Het enige verschil is dat SVG deels andere attributes gebruikt, voornamelijk meer naar mijn idee. Hierdoor vind ik het dus vrij logisch om de SVG als een Svelte template op te bouwen, in plaats van via D3.

## Opbouwe datavisualisatie

De Datavisualisatie is volledig modulair opgebouwd in components die elk een eigen rol spelen in het maken van de visualisatie. Hieronder vind je de [DataClock component](https://github.com/theonejonahgold/frontend-applications/blob/main/src/components/molecules/DataClock.svelte), die alle delen van de visualisatie verzameld en netjes in een outline stopt.


```html
<script>
  import ClockAngle from '../atoms/ClockAngle.svelte'
  import ClockCenter from '../atoms/ClockCenter.svelte'
  import ClockData from '../atoms/ClockData.svelte'
  import ClockOutline from '../atoms/ClockOutline.svelte'
  import ClockRadius from '../atoms/ClockRadius.svelte'
  import Tooltip from '../atoms/Tooltip.svelte'
  import { timeFormatter } from '../../utilities/string.js'

  let currentParkingArea = null // Het parkeergebied waar op dit moment overheen wordt gehoverd
  export let data = [] // De dataset
  export let times // De min- en max-tijden
  export let timeType // De tijdsoort: 'opening' of 'closing'
  export let distances // De min- en max-afstanden
  export let chosenHotspot // De gekozen hotspot voor de datavisualisatie
  export let preview = false // Of deze visualisatie deel is van de preview aan het begin van het artikel, en dus niet moet animeren. 

  function mouseOverHandler(data) {
    return () => {
      currentParkingArea = data
    }
  }

  function mouseOutHandler() {
    currentParkingArea = null
  }
</script>

<ClockOutline>
  <ClockRadius minRadius={distances[0]} maxRadius={distances[1]} />
  <ClockAngle
    minAngle={times[0]}
    maxAngle={times[1]}
    legend={timeType === 'opening' ? 'Openingstijd' : 'Sluitingstijd'}
    textFormatter={timeFormatter} />
  <ClockData
    bind:data
    animate={!preview}
    {times}
    {timeType}
    {distances}
    {chosenHotspot}
    mouseover={mouseOverHandler}
    mouseout={mouseOutHandler} />
  <ClockCenter>{chosenHotspot}</ClockCenter>
</ClockOutline>
{#if !preview}
  <Tooltip bind:currentParkingArea bind:chosenHotspot />
{/if}
```

`ClockOutline` is de SVG container, `ClockRadius` zorgt ervoor dat de afstand-cirkels netjes in de SVG staan, `ClockAngle` doet dit voor de kloktijden en de lijnen van het midden naar buiten toe, `ClockData` hebben we net besproken en `ClockCenter` is het middenpunt van de hotspot met de tekst van de hotspot erin verwerkt.

Deze DataClock kan ik dan weer ergens anders importeren, en met de filters aanpassen.

## De visualisatie aanpassen

De visualisatie wordt op drie plekken gebruikt: de [Preview](https://github.com/theonejonahgold/frontend-applications/tree/main/src/components/organs/Preview.svelte), [Section](https://github.com/theonejonahgold/frontend-applications/tree/main/src/components/organs/Section.svelte) en [Playground](https://github.com/theonejonahgold/frontend-applications/tree/main/src/components/organs/Playground.svelte) components. Deze drie components bewaren de state van de visualisatie, en geven die ook door naar mijn `Form` component die de state kan aanpassen met form inputs. Hieronder zie je versimpeld hoe zo'n state management te werk gaat:

```html
<script>
  import { always, filter, pipe, unless } from 'ramda'
  import { rdwData, hotspotData } from '../../store/data'
  import DataClock from '../molecules/DataClock.svelte'
  import ArticleSection from '../molecules/ArticleSection.svelte'
  import Form from '../molecules/Form.svelte'

  let distances = [0, 1]
  let times = [0, 12]
  let timeType = 'opening'
  let showInvalidOpeningHours = false
  let chosenHotspot = 'Dam'

  $: data = pipe(
    filter(filterOnDistanceToHotspot(distances, chosenHotspot)),
    filter(filterOnOpeningHours(times, timeType)),
    unless(always(showInvalidOpeningHours), filter(filterDataWithValidHours))
  )($rdwData)
</script>

<ArticleSection>
  <DataClock {distances} {times} {timeType} {chosenHotspot} bind:data />
  <Form
    bind:showInvalidOpeningHours
    bind:chosenHotspot
    bind:distances
    bind:times
    bind:timeType />
</ArticleSection>
```

Ik 'bind' alle state waardes naar `Form`, zodat veranderingen van waardes terug worden gestuurd naar dit component. De state wordt dan bijgewerkt, en ik kan met reactive statements dan de data, en alles wat met de data te maken heeft wat interessant is, opnieuw berekenen zonder daar moeite voor te doen.

Check de [coolste component pagina](https://github.com/theonejonahgold/frontend-applications/wiki/Coolste-component) om te zien hoe ik dit combineer met een bijna volledig dynamische tekst om een interactief verhaal te maken.