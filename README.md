# The House of Slocabaia, website

De pagina maak en onderhoud je in **Canvas**, in het project `canvas/Slocabaia.canvas`. De server
(`server/index.js`) serveert wat Canvas publiceert uit `site/`, en schrijft daar zelf in wat uit het
dashboard (`/admin/`) komt: de hero (film of foto), de foto's, de winkel en de events. Leden,
berichten, bestellingen en de nieuwsbrief blijven in het dashboard.

## Aanpassen en live zetten
1. Open Canvas. Het project staat op het beginscherm onder **Recent**. Staat het er niet, klik dan
   **Open...** (Cmd+O, op Windows Ctrl+O) en kies de map `canvas/Slocabaia.canvas` in deze repo.
2. Pas teksten, knoppen, de documenten en de stijl aan.
3. **Publish** en dan, onder *GitHub and Coolify*, **Publish Live**. Canvas zet de pagina in
   `site/` en dit Canvas-project in `canvas/Slocabaia.canvas`, in een commit op `main`. Coolify
   deployt elke push naar `main` vanzelf (zie hieronder). Pas als slocabaia.com de nieuwe versie
   toont, meldt Canvas *Live*.

Twee manieren om te publiceren, in het publiceervenster onder *Settings*:
- **Git on this computer**: de repository is deze map op de Mac en git logt in zoals altijd.
  Vink *Coolify deploys by itself on every push* aan; een Coolify-token is niet meer nodig.
  Heeft iemand anders intussen gepubliceerd, dan weigert de push: eerst `git pull`.
- **GitHub directly** (Windows, of een computer zonder deze repo): Canvas stuurt de site en het
  project via GitHub's API, zonder git. Nodig: een fine-grained GitHub-sleutel die alleen
  `kreamart-art/slocabaia` mag wijzigen (*Contents: read and write*). Canvas bewaart hem
  versleuteld op die computer. Bij het openen haalt Canvas een nieuwere versie van GitHub binnen
  als er lokaal niets veranderd is; heeft iemand anders intussen gepubliceerd en jij ook iets
  veranderd, dan publiceert Canvas niet zomaar over het werk van de ander heen, maar laat je
  kiezen (de versie van GitHub binnenhalen, met de jouwe bewaard onder History, of de jouwe
  eroverheen zetten).

### Automatisch deployen
Op GitHub staat een webhook (alleen *push*) naar Coolify:
`http://178.105.193.198:8000/webhooks/source/github/events/manual`. Het geheim staat in Coolify
bij de app, onder *Webhooks*, *GitHub Webhook Secret*, en hetzelfde in de webhook op GitHub. Auto
Deploy staat aan. Elke push naar `main` gaat dus live, ook een wijziging aan de server.

## Wat waar staat
| Wat | Waar |
|---|---|
| Teksten, knoppen, socials, footer | Canvas |
| De documenten (privacy, cookies, voorwaarden, verkoop, verzending, retour, FAQ) | Canvas, onderaan de pagina (*Document: ...*). Op de site zijn ze verborgen en opent de footer ze in het venster |
| Stijl | Canvas, *Settings, Code, site.css* (de oude stylesheet), plus wat je per element instelt |
| Gedrag: de film, het verschijnen bij scrollen, het venster, cookies, de tas, de formulieren | Canvas, *Settings, Code, site.js* |
| Hero, foto's, winkel, events | Dashboard (`/admin/`). In Canvas zijn dat grijze vakken met *Code: ...* |
| Aanmeld- en contactformulier | Eigen HTML in Canvas (*Code*), ze sturen naar `/api/subscribe` en `/api/contact` |
| Server, API's, dashboard | `server/`, `admin/` |

## Afspraken in Canvas
- Wat nog ingevuld moet worden (*FILL IN: ...*) staat in de documenten **vet en cursief**; zo
  markeert de site het. Vul je het echte gegeven in, haal dan ook de opmaak weg.
- Een woord als code (zoals `sloca_consent`) is in de documenten onderstreept; de site zet het in
  een codeletter.
- Een link naar een document is een link naar zijn deel van de pagina (`#n_doc-privacy`,
  `#n_doc-terms` enzovoort); de site opent het dan in het venster.
- Elementen die bij het scrollen verschijnen hebben de class `r-up`, `r-text` of `r-media`, met
  hun vertraging als class `d-60` (60 ms).
- Oude adressen met `#about`, `#member` of `#contact` komen nog steeds op de goede plek.

## Zolang er nog niet gepubliceerd is
Tot de eerste Publish Live staat in `site/` alleen een README. Dan serveert de server de oude
handgeschreven `index.html`, die als terugval in de repo blijft.

## Lokaal bekijken
Preview-config **`slocabaia`** (poort 5410): `node server/index.js --port=5410`. Met
`SITE_DIR=<map>` serveert de server een Canvas-export uit een andere map. Tests: `npm test`.
