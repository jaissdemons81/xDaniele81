# Radio Napoli Dance — Xatframe

Xatframe originale a tema **Radio Napoli Dance**, con sfondo nero, neon rosa e dettagli celesti: Vesuvio, skyline di Napoli, mare, vinile, palla disco, equalizzatori animati e player musicale.

## Player

Il player in `index.html` è collegato allo stream di Radio Napoli Dance:

```js
const playlist = [
  { title: "Radio Napoli Dance — Live", src: "https://stream.zeno.fm/4rtd5eagzeruv" }
];
```

L'avvio automatico della musica è normalmente bloccato dai browser: parte con un clic sul pulsante play.

## GitHub Pages

Dopo il caricamento su GitHub, attiva GitHub Pages dal branch `main` e dalla cartella principale (`/`) per ottenere il link pubblico da impostare come xatframe.
