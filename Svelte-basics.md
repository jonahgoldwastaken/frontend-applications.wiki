## Svelte bestandsstructuur

Components worden bij Svelte in een .svelte bestand geschreven. Dit is vergeljkbaar met Vue. De components hebben html, scoped styling en logica in hun script tag zitten.

```html
<!-- HTML goes anywhere -->
<div>
 {text}
</div>

<!-- Styling goes here -->
<style>
  :global(body) {
    box-sizing: border-box;
  }
</style>

<!-- JavaScript goes here-->
<script>
  let text = 'text goes here'
</script>
```

### Styling

Styling is standaard scoped, dus elk component kan styling direct voor html tags schrijven die alleen toegepast worden voor de voorkomende tags in die component.

```html
<p>Alleen deze p tag heeft Comic sans als font family</p>

<style>
  p {
    font-family: 'Comic sans', sans-serif;
  }
</style>

<script></script>
```

Als je styling globaal wilt instellen, kan dat met de `:global()` css tag, die Svelte je aanbiedt.

```html
<div>
  <h1>Wij hebben</h1>
  <p>Allemaal</p>
  <p>Comic sans!</p>
</div>

<style>
  :global(*, *:before, *:after) {
    box-sizing: border-box;
  }
  
  :global(body) {
    font-family: 'Comic sans', sans-serif;
  }
</style>

<script></script>
```