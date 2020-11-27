# Svelte basics

## Svelte bestandsstructuur

Components worden bij Svelte in een .svelte bestand geschreven. Dit is vergelijkbaar met Vue. De components hebben html, scoped styling en logica in hun script tag zitten.

```html
<!-- JavaScript goes here-->
<script>
  let text = 'text goes here'
</script>

<!-- Styling goes here -->
<style>
  :global(body) {
    box-sizing: border-box;
  }
</style>

<!-- HTML goes anywhere -->
<div>
 {text}
</div>
```

### Styling

Styling is standaard scoped, dus elk component kan styling direct voor html tags schrijven die alleen toegepast worden voor de voorkomende tags in die component.

```html
<style>
  p {
    font-family: 'Comic sans', sans-serif;
  }
</style>

<p>Alleen deze p tag heeft Comic sans als font family</p>
```

Als je styling globaal wilt instellen, kan dat met de `:global()` css tag, die Svelte je aanbiedt.

```html
<style>
  :global(*, *:before, *:after) {
    box-sizing: border-box;
  }
  
  :global(body) {
    font-family: 'Comic Sans MS', sans-serif;
  }
</style>

<div>
  <h1>Wij hebben</h1>
  <p>Allemaal</p>
  <p>Comic sans!</p>
</div>
```
[Voorbeeld in actie](https://svelte.dev/repl/7fd7ffa7d0614c3a9f00477953845dc5?version=3.29.7)

Ik vind dit echt een hele schone manier om global styling te maken. Je hoeft geen apart CSS bestand aan te maken en in je HTML head te zetten. Hert zit gewoon ingebouwd in je Svelte component. Ik heb bijvoorbeeld mijn fonts en wat standaard styling zo in mijn "root" component, het component dat eigenlijk je hele app omvat, gezet.

## Het &lt;slot /> element

&lt;slot /> is een Svelte HTML element dat letterlijk een slot geeft voor HTML element die je doorgeeft aan je component als children. Ik gebruik dit bijvoorbeeld voor mijn tekstcomponents. Ik heb een H1, H2 en H3 component, die elk een heading hebben met daarin een slot element. Zo ziet mijn H1 component er bijvoorbeeld uit:

```html
<style>
  h1 {
    font-weight: 700;
    font-size: 3rem;
    margin: 0 0 1em;
  }
</style>

<h1>
  <slot />
</h1>
```

Erg simpel, en met dat &lt;slot /> element kan ik dus tekst in de h1 zetten met de juiste styling, overal in mijn app!

```html
<script>
  import H1 from './H1.svelte'
</script>

<section>
  <H1>Deze tekst komt op de plek van <slot /> in de H1 component</H1>
</section>
```
[Voorbeeld in actie](https://svelte.dev/repl/hello-world?version=3)

Het is best vergelijkbaar met props.children in react, maar dan een stuk implicieter en, naar mijn mening, een stuk schoner.
