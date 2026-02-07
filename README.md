# Esplorazione Marittima

Simulazione 3D procedurale di esplorazione marittima realizzata con Three.js in un singolo file HTML autocontenuto.

## Demo

Apri `index.html` in un browser moderno (Chrome, Firefox, Edge). Non serve alcun server o build step.

## Controlli

| Tasto | Azione |
|-------|--------|
| `W` / `Arrow Up` | Accelera |
| `S` / `Arrow Down` | Frena / Retromarcia |
| `A` / `Arrow Left` | Timone a sinistra |
| `D` / `Arrow Right` | Timone a destra |
| Mouse (pointer lock) | Ruota visuale |

Clicca sulla finestra per attivare il pointer lock.

## Caratteristiche

### Mondo infinito
Generazione procedurale di isole tramite Simplex noise con sistema a chunk. Le isole appaiono e scompaiono in base alla posizione della barca, con terreno colorato per altitudine (sabbia, erba, roccia, neve) e alberi procedurali.

### Fisica della barca
- Inerzia realistica con drag quadratico
- Raggio di virata dipendente dalla velocita
- Beccheggio e rollio calcolati dalla superficie delle onde (spring-damper)
- Rollio aggiuntivo in curva
- Collisione con le isole (push-back + perdita di velocita)

### Acqua e shader
Vertex shader con 4 onde Gerstner sovrapposte. Fragment shader con Fresnel, specular Blinn-Phong, subsurface scattering e fog volumetrico. Scia a V a poppa e spray a prua con gravita.

### Sistema meteo
6 condizioni atmosferiche (Sereno, Nuvoloso, Pioggia, Tempesta, Neve, Nebbia) con transizioni smooth. Il meteo cambia automaticamente ogni 60 secondi, modificando fog, luce ambientale, intensita del sole e attivando sistemi di particelle per pioggia e neve.

### NPC
Fino a 8 imbarcazioni NPC con mesh low-poly, traiettorie indipendenti e oscillazione dalle onde.

### HUD
- Velocita in nodi
- Rotta (000-360 gradi)
- Coordinate pseudo lat/lon
- Meteo corrente e velocita del vento
- Bussola rotante

## Stack tecnico

- [Three.js](https://threejs.org/) r163 via CDN
- GLSL custom shaders (acqua, cielo)
- Nessuna dipendenza locale

## Struttura del codice

Il codice e organizzato in classi all'interno di un singolo `<script type="module">`:

| Classe | Responsabilita |
|--------|---------------|
| `PerlinNoise` | Generazione rumore Simplex 2D con fBm |
| `Boat` | Mesh, fisica, input della barca del giocatore |
| `World` | Generazione/rimozione procedurale delle isole |
| `WeatherSystem` | Meteo, transizioni, particelle pioggia/neve |
| `NPCManager` | Spawn e aggiornamento imbarcazioni NPC |
| `WakeEffect` | Scia a poppa e spray a prua |
| `InputManager` | Tastiera e pointer lock |
| `CameraController` | Camera terza persona con smoothing |
| `Compass` | Bussola 2D su canvas |
