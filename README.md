# Plasma — interaktívna časticová simulácia (WebGL2)

Interaktívna fyzikálna simulácia 100 000+ častíc v jedinom samostatnom `index.html` —
žiadny build, žiadne závislosti. Stačí otvoriť v prehliadači s podporou WebGL2.

## Funkcie

- **Fyzika na GPU** — transform feedback s ping-pong buffermi, velocity verlet
  integrácia, takže utiahne 100k+ častíc pri 60 fps (na mobile predvolene 15k).
- **Curl noise flow field** — divergence-free šumové pole, častice organicky
  driftujú ako plazma aj keď sa nič nedeje.
- **Interakcia myšou/dotykom** — ľavé tlačidlo / jeden prst priťahuje, pravé
  tlačidlo / dva prsty odpudzujú (inverzný štvorec so softening konštantou).
- **Post-processing** — HDR trail buffer, bright pass + separabilný gaussovský
  bloom, chromatická aberácia, exponenciálny tonemap, vinetácia.
- **Stopy pohybu** — nastaviteľná perzistencia trailov.
- **UI** — glassmorphism panel: počet častíc, sila atraktora, mierka/sila šumu,
  dĺžka stôp, tlmenie, bloom, farebné témy (Plasma, Aurora, Inferno, Monochrome),
  hranice (wrap/bounce), FPS počítadlo.

## Ovládanie

| Vstup | Akcia |
| --- | --- |
| Ľavé tlačidlo myši / 1 prst | priťahovanie |
| Pravé tlačidlo myši / 2 prsty | odpudzovanie |
| `Space` | pauza |
| `E` | explózia (radiálny impulz zo stredu) |
| `R` | reset |
| `H` | skryť/zobraziť UI |

## Spustenie

Otvor `index.html` v prehliadači, prípadne lokálne:

```sh
npx serve .
```
