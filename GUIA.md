# Un desembre per a Sofia

## Revisió local

Des de la carpeta que conté `web-sofia`, executa `python3 -m http.server 8000` i obri `http://localhost:8000/web-sofia/previsualitzacio.html`. Aquesta pàgina local obri tots els dies per revisar-los. El progrés es guarda al navegador; per reiniciar-lo, elimina la dada local `sofia-advent-2026` des de les eines del navegador. La previsualització comparteix aquest progrés amb el calendari normal en el mateix navegador.

## Personalització

Edita `dies.js`: cada objecte correspon a un dia, en ordre. Canvia `titol`, `text`, les rutes de `fotos` o `video`. També es pot afegir `audio: 'media/nom.mp3'`. Desa els fitxers nous dins de `media` i usa rutes relatives. Les imatges es mostren completes i els reproductors no s'inicien automàticament.

Totes les dedicatòries són textos d'exemple creats per a aquest calendari i convé revisar-les. Les propostes explícites dels dies 5, 9, 13, 16, 20 i 22 són també exemples, no records reals. No s'ha trobat un muntatge cinematogràfic final ni àudios independents; els tres clips curts inicials són muts per evitar publicar converses sense revisar. El vídeo del dia 1 conserva l’àudio del muntatge facilitat. Pots substituir-los o afegir àudios després de revisar-ne el contingut i els drets.

Les còpies de `media` s'han preparat sense metadades fotogràfiques. Abans de publicar, revisa visualment tots els fitxers i assegura't que les persones que hi apareixen accepten que siguen públics.

## Publicació gratuïta

El calendari utilitza HTML, CSS i JavaScript estàtics. Crea un repositori dedicat a GitHub i puja-hi el contingut de `web-sofia` a l'arrel (amb `index.html` a l'arrel). No cal pujar `previsualitzacio.html`. A **Settings → Pages**, selecciona el desplegament des d'una branca i tria la branca i l'arrel on has pujat els fitxers. GitHub mostrarà l'adreça de la web quan estiga disponible. Aquest projecte és dins d'un repositori existent no relacionat; no s'ha modificat ni publicat.

El calendari usa la data del dispositiu en la zona Europe/Madrid i permet obrir els dies anteriors. El bloqueig és visual: els fitxers d'un lloc de GitHub Pages són públics i es poden consultar directament. El progrés és local a cada navegador i dispositiu.

Imatge del calendari Milka del dia 3: fotografia de producte de [Piccantino](https://www.piccantino.com/milka/tender-moments-advent-calendar).

Imatge del local Bok Food del dia 4: [La Tocineria](https://latocineria.es/restaurante-bok-food/); s’han desenfocat les persones que hi apareixen.
