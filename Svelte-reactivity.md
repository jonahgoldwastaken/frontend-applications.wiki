# Reactivity en Logica

Reactivity in Svelte is een heel stuk anders dan in andere frameworks. Omdat Svelte in feite [een compiler is](https://gist.github.com/Rich-Harris/0f910048478c2a6505d1c32185b61934), wordt er heel wat gedaan om Reactivity deel te maken van JavaScript zelf. Ik leg in dit document de aspecten van reactivity in Svelte uit met simpele voorbeelden, met links naar mijn code en de voorbeelden die ik hieronder heb geschreven.

## State

De state van een Svelte component is extreem simpel. Hier is een counter voorbeeld met state die veranderd.:

```html
<script>
  let count = 0
</script>

<button on:click={() => count += 1}>Count: {count}</button>
```
> [Voorbeeld in actie](https://svelte.dev/repl/4eb66f14339a45a2a9305a714745858e?version=3)

Wanneer je op de knop klikt, wordt de count geüpdate, je component opnieuw gerenderd en zie je het resultaat gelijk in je browser-scherm terug. In mijn tooltip gebruik een mousemove event listener op de html body (`<svelte:body>` in Svelte) om de locatie van de tooltip op de pagina [op de plek van je muis te krijgen](https://github.com/theonejonahgold/frontend-applications/blob/78bab0480f2a73fc2317f546b90f1ad2ad633a04/src/components/atoms/Tooltip.svelte#L37).

## Props

Props zijn ook erg simpel, je exporteert gewoon de variabele die je doorgegeven wilt krijgen in je component.

```html
<!-- App.svelte -->
<script>
  import Hello from './Hello.svelte'
</script>

<!-- Dit output <p>Hello Jonah!</p> -->
<Hello name="Jonah" />
<!-- Dit output <p>Hello world!</p> -->
<Hello />
```

```html
<!-- Hello.svelte -->
<script>
  export let name = "world"
</script>

<p>Hello {name}!</p>
```
> [Voorbeeld in actie](https://svelte.dev/repl/9e2414c7725c4f968ff052899e66c176?version=3)

## Lifecycle

De Svelte component lifecycle bevat 4 stappen waarbij je logica uit kan voeren:

- onMount
- beforeUpdate
- afterUpdate
- onDestroy

Deze vier stappen zijn lifecycle hooks die je kan importeren in je code en uit kan voeren. De lifecycle hooks nemen een functie als parameter, en voeren die uit op het juiste moment.

```html
<script>
	import { onMount } from 'svelte'
	
  let assignedAfterComponentIsFirstMounted
  
  onMount(() => {
    assignedAfterComponentIsFirstMounted = 'hoi'
  })
</script>

<p>{assignedAfterComponentIsFirstMounted}</p>
```
> [Voorbeeld in actie](https://svelte.dev/repl/21a9cf91f8eb4e56bc5468236b967d36?version=3.29.7)

## Events

Zoals je in het state voorbeeld al had gezien, kan je event listeners direct op html elementen zetten met `on:{eventname}`. Voor mijn SVG circles die parkeerplaatsen representeren voeg ik een mouseover en mouseout event listener toe, die de tooltip zichtbaar of onzichtbaar maken.

```html
<script>
  function mouseOverHandler() {
    showTooltip = true
  }
  function mouseOutHandler() {
    showTooltip = false
  }
</script>

<circle on:mouseover={mouseOverHandler} on:mouseout={mouseOutHandler} />
```
De echte code is ietwat gecompliceerder, en kan je [hier vinden](https://github.com/theonejonahgold/frontend-applications/blob/78bab0480f2a73fc2317f546b90f1ad2ad633a04/src/components/atoms/ClockData.svelte#L103). De code gebruikt nog wat extra onderdelen van Svelte, zoals de Svelte store, waar ik [hier](https://github.com/theonejonahgold/frontend-applications/wiki/Svelte-store) meer over uitleg.

Je kan ook je eigen events aanmaken, maar heb daar nog niet meer gespeeld. Wellicht komt dat nog, en dat zal ik dan ook uitleggen op deze pagina.

## Reactive declarations

In Svelte heb je naast props en state ook iets dat reactive declarations heet. Reactive declarations zijn declarations die opnieuw worden uitgevoerd wanneer de waarde in de declaration veranderd. Ze zijn te herkennen aan `$:`.

```html
<script>
  let count = 0

  $: doubled = count * 2
</script>

<button>{count} doubled is {doubled}</button>
```
> [Voorbeeld in actie](https://svelte.dev/repl/11e05847bcb5467db89325937116e2d3?version=3.29.7)

Dit voorbeeld heb ik direct van de [examples pagina](https://svelte.dev/examples#reactive-declarations). Ik gebruik het zelf bijvoorbeeld voor mijn D3 berekeningen voor de angle van mijn klokuren en de radius van de gezette afstanden:

```html
  <script>
    $: angleScale = scaleLinear().domain([minAngle, maxAngle]).range([0, 360])
  </script>

  <g transform="rotate({angleScale(dataPoint)})"></g>
```

De daadwerkelijke toepassingen voor radius en angle vindt je [hier](radius) en [hier](angle).

Je kan dit feature ook gebruiken voor bijvoorbeeld [if statements](if-example) of for loops, dus statements in plaats van declarations.

## Logica in templates

Het fijne aan JavaScript frameworks is natuurlijk dat je components op basis van props en state iets anders of helemaal niets kan laten zien. Je kan met Svelte heel makkelijk je template logica rondom of in je HTML tags zetten:

```html
<script>
  let show = false

  function clickHandler() {
    show = !show
  }
</script>

<button on:click={clickHandler}>{show ? 'Hide' : 'Show'}</button>
{#if show} <!-- Laat alles binnen de if statement alleen zien als de variabele 'show' true is -->
  <p>Kiekeboe!</p>
{/if}
```
> [Voorbeeld in actie](https://svelte.dev/repl/0b1ccad0922c4ec7bcba7726c4ea9d7b?version=3)

```html
<script>
  let mark = 1
</script>

<label>
  Cijfer voor Jonah's Frontend-applications oplevering: <input bind:value={mark} type="number" step="1" min="1" max="10"> <!-- bind:value verbind de waarde van de input met de waarde van 'mark' -->
</label>

{#if mark < 10}
  <small>Kan wel wat hoger toch?</small>
{:else}
  <h1>Dankjewel!!! 😊</h1>
{/if}
```
> [Voorbeeld in actie](https://svelte.dev/repl/6d9f0d3df1ba43fea2c47675bf960255?version=3.29.7)

Ik gebruik de template if statement om mijn toaster [te tonen of te verbergen](https://github.com/theonejonahgold/frontend-applications/blob/78bab0480f2a73fc2317f546b90f1ad2ad633a04/src/components/atoms/Tooltip.svelte#L39) wanneer dat nodig is.

Je kan ook je template genereren met door middel van een for loop, maar die laat ik zien op de [Svelte datavisualisatie pagina](https://github.com/theonejonahgold/frontend-applications/wiki/Svelte-datavisualisatie).

[radius]: [https://github.com/theonejonahgold/frontend-applications/blob/main/src/components/atoms/ClockRadius.svelte#L9]
[angle]: [https://github.com/theonejonahgold/frontend-applications/blob/main/src/components/atoms/ClockAngle.svelte#L13]
[if-example]: [https://svelte.dev/examples#reactive-statements]