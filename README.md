# Responsivitet - Guide
Detta dokument syftar till att ge riktlinjer för responsiv design i projektet och säkerställa konsekvent användning av flexibla enheter, breakpoints och högupplösta skärmar.

## Flexibla komponenter
- Sträva efter att skapa återanvändbara komponenter med responsiva enhetsmått i rem.
- Vid behov kan clamp() användas för ytterligare flexibilitet mellan minsta och största storlek.
- Flexbox: För standardkomponenter och enklare layout.
- Grid: Endast för mer komplexa layouter där flexbox inte räcker.

## Breakpoints
- Basstorleken för designen är **1440×900 px**. Basstorlekens styles ska skapas enligt layoutdesignen innan queries.
- Breakpoints definieras **visuellt**, där designen bryts naturligt, inte i förväg.  
- **Principer:**
  1. Skapa alltid 1-DPI queries innan högre DPI.  
  2. Återanvänd befintliga breakpoints om möjligt.  
  3. Om ingen befintlig passar, skapa en ny och uppdatera dokumentationen.  

 ### EXEMPEL - HUR BREAKPOINTS KAN SE UT (OBS - dessa värden är endast exempel!):

 ```scss
 // Variabler för breakpoints som skapas vid behov
$breakpoints: (
  xxs: 320px,
  xs: 480px,
  sm: 768px,
  md: 1024px,
  lg: 1280px,
  xl: 1920px
);

// Mixin som definierar hur breakpoints skapas
@mixin mixinQuery($key) {
  $size: map-get($breakpoints, $key);

  @media (min-width: $size) {
    @content;
  }
}

// Exempel på komponent som använder mixin
.container {
  // Your own styling

  @include mixinQuery(md) {
    // Styling for your breakpoint
  }
}
 ```

## Högre DPI
Queries för 2-DPI samt 3-DPI skapas efter att standard (1-DPI) skapats enligt följande:

```scss
@media (-webkit-min-device-pixel-ratio: 2), (min-resolution: 2dppx)
```

```scss
@media (-webkit-min-device-pixel-ratio: 3), (min-resolution: 3dppx)
```
OBS - rekommenderar att testa detta på en mac-enhet med högre DPI för att kunna se faktiska förändringar. Verktygen nedan är inte alltid 100% pålitliga. 

Exempel på användning med mixins: 
```scss
$dppxs: (
 high: 2,
 ultrahigh: 3,
);

@mixin retinaQuery($key) {
 $dppx: map-get($dppxs, $key);

 @media (-webkit-min-device-pixel-ratio: $dppx), (min-resolution: #{$dppx}dppx) {
   @content;
 }
}

// Exempel på komponent som använder mixin
.container {
  // your styling

  @include retinaQuery(high) {
    // your retina styling
  }
}
```

## Bildhantering
- Använd alltid NextImage för bilder.
- Dra nytta av inbyggd optimering, responsiv laddning och automatisk srcset-generering.
- Säkerställ att bilder är pixel-skarpa även på hög-DPI-skärmar.

## Verktyg
- Chrome Inspector - för att inspektera element och jämföra pixelstorlekar.
- MultiGlancer - enkel och smidig översikt av olika upplösningar. (rekommenderad i de flesta fall)
- Responsively - Har mer funktioner men är lite mer komplext och kräver nedladdning.
- PolyPane - bästa alternativet som är mest pålitligt - begränsade licenser (fråga Helena om möjlighet att få åtkomst.) 

## Övrigt
- Prefers queries ska användas för att respektera användares enhetsinställningar (t.ex. synnedsättning, mörkt läge).
- För mobila enheter finns ännu ingen Figma-design, hanteras senare.
- Håll stilar återanvändbara och konsekventa genom mixins och variabler.
