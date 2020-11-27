# Coolste component

De coolste component is toch wel [Section](https://github.com/theonejonahgold/frontend-applications/blob/main/src/components/organs/Section.svelte). Die bouwt namelijk volledige paragrafen op op basis van de data state. Het gebruikt variabelen als de totale capaciteit binnen de huidige data, de hoeveelheid parkeergarages met doorgegeven openingstijden en de hoeveelheid parkeergarages waarvan de capaciteit bekend is.

```html
<ParagraphContainer sticky>
  <slot name="heading" />
  <slot name="image" />
  <slot />
  <p>
    Binnen een straal van
    <Highlight>{distances[0]}km tot {distances[1]}km</Highlight>
    van de hotspot
    <Highlight>
      {data.length === 1 ? 'ligt 1 parkeergelegenheid' : `liggen ${data.length} parkeergelegenheden`}
    </Highlight>
    {#if showInvalidOpeningHours}
      waarvan
      <Highlight>
        {amountWithOpeningHours === 1 ? '1 locatie' : `${amountWithOpeningHours} locaties`}
        met
      </Highlight>
      {timeType === 'opening' ? (amountWithOpeningHours === 1 ? 'een openingstijd' : 'openingstijden') : amountWithOpeningHours === 1 ? 'een sluitingstijd' : 'sluitingstijden'}
      van
      {timeFormatter(times[0], true)}
      tot
      {timeFormatter(times[1], true)}
      uur en
      <Highlight>
        {data.length - amountWithOpeningHours}
        parkeergelegenheden zonder
      </Highlight>
      {timeType === 'opening' ? (data.length - amountWithOpeningHours === 1 ? 'openingstijd' : 'openingstijden') : data.length - amountWithOpeningHours === 1 ? 'sluitingstijd' : 'sluitingstijden'}.
    {:else}
      met een
      {timeType === 'opening' ? 'openingstijd' : 'sluitingstijd'}
      van
      {timeFormatter(times[0], true)}
      tot
      {timeFormatter(times[1], true)}.
    {/if}
  </p>
  {#if amountCapacitySources > 0}
    <p>
      Er kunnen, als we kijken naar de
      <Highlight>
        {amountCapacitySources === 1 ? 'enige locatie' : `${amountCapacitySources} locaties`}
      </Highlight>
      waarvan de totale capaciteit bekend is, in totaal
      <Highlight>{totalCapacity} auto's</Highlight>
      terecht bij de
      {data.length === 1 ? 'gelegenheid' : 'gelegenheden'}.
      
      <Highlight>
        {totalCapacity > 750 ? "Dat zijn veel auto's" : totalCapacity > 500 ? "Dat zijn best wat auto's" : totalCapacity > 250 ? 'Dat komt al best ver' : 'Dat zijn best wel weinig parkeerplaatsen'}.
      </Highlight>
    </p>
  {/if}
</ParagraphContainer>
```

Dit is de HTML template voor het bakbeest. Ik raad je aan om het in de repo te bekijken met de link aan het begin van de pagina, aangezien syntax highlighting voor Svelte niet top is in Markdown. Het oogt namelijk ook een stuk overzichtelijker dan, en kan je de state zien van het component zelf.
