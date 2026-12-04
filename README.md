# Westlands-kartan

En personlig, interaktiv karta över Wheel of Time-böckerna: zoombar karta i två lager (original och målad), klickbara nationer, ett karaktärsbibliotek, ett slagbibliotek och animerade slag i Rome: Total War-stil.

Huvudsida: https://oskarwikstrom85.github.io/wot_map/ (GitHub Pages, publiceras vid push till `main`).
Tidigare Claude-artefakt (privat): https://claude.ai/artifact/UGm89igRE3woNnDP7DEdSi

Arbetsregler och beslut för Claude Code står i `CLAUDE.md`.

Delade slagsidor:
- Slaget om Two Rivers: https://claude.ai/artifact/4dw4Ny1XEZcmQWZMNWGeTw
- Andra slaget om Cairhien: https://claude.ai/artifact/NAz9wAZ2eFrfKTN2gf3UTF

## Mappar

| Mapp | Innehåll |
|---|---|
| `site/` | Den färdiga sidan: `index.html`, kartplattor (`tiles/`, `tiles-malad/`, `tiles-detaljer/`) och slagsanimationerna i `slag/` (HTML + video). Det är den här mappen som publiceras. |
| `src/` | Källkod: sidmallen `index.template.html` och slagsanimationerna i `src/slag/`. Two Rivers är mallen; nya slag ligger i egna mappar (`src/slag/cairhien/`) med `paint.js`, `svg.js`, `scenes.js` och `config.json`. |
| `data/` | Platser (`locations.csv`), nationsgränser (`nations.json`), karaktärer (`characters.json`) och slag (`battles.json`). |
| `scripts/` | Byggskript, se nedan. |

## Bygga

Kräver Python 3 med Pillow, numpy, scipy, opencv och scikit-image, samt Playwright med Chrome för export och video.

```bash
# Sidan (läser data/ och src/index.template.html, kontrollerar alla länkar mellan karaktärer, slag och platser)
python3 scripts/build_page.py

# Ett nytt slag från Two Rivers-mallen (src/slag/<id>/: paint.js, svg.js, scenes.js, config.json)
python3 scripts/make_battle_page.py cairhien   # likaså övriga slag i src/slag/

# Slagsida med bildberättelse och video (kräver att src/ serveras på localhost:8765)
python3 scripts/build_export.py cairhien
python3 scripts/record_video.py cairhien
```

Animerade slag: De skinande murarna, Falme, Stenen i Tear, Two Rivers, Cairhien, Dumai's Wells, Malden, belägringen av Caemlyn och Seanchans anfall mot Tar Valon.

Kartlagren (görs sällan, tar lång tid):

```bash
python3 scripts/make_tiles.py            # originalkartan -> site/tiles
python3 scripts/prepare_masks.py          # analys av originalkartan -> out/masks
python3 scripts/render_chunks.py 2 0 56   # det målade lagret i bitar -> out/chunks
python3 scripts/make_tiles_from_chunks.py # -> site/tiles-malad
python3 scripts/details_overlay.py && python3 scripts/make_overlay_tiles.py  # namn och detaljer -> site/tiles-detaljer
python3 scripts/nations.py                # nationsgränser -> data/nations.json
```

### Aielöknen

Källkartan slutar vid Spine of the World. Öknen öster om den (3 200 källpixlar, x > 1 i
`locations.csv`) är egenritad efter böckernas och wikins beskrivningar och därför ungefärlig:

```bash
python3 scripts/extend_waste.py            # utökar maskerna i out/masks/ (läser källkartans i out/masks_west/)
python3 scripts/render_chunks.py 2 0 84    # målar nya bitar (öken, dyner, Great Rift)
python3 scripts/make_tiles_from_chunks.py site/tiles-malad
python3 scripts/extend_details.py          # namn, Silk Path och ram i detaljlagret
python3 scripts/make_overlay_tiles.py out/details.png site/tiles-detaljer
python3 scripts/original_east.py           # originalkartan + platt öken i samma stil
python3 scripts/make_tiles.py out/original_med_oknen.png site/tiles 4
```

`out/` (mellanresultat, ca 500 MB) och `package/` (Leaflet) ingår inte i repot och återskapas av skripten.

## Resor

En karaktärs resa visas på kartan via knappen "Visa …s resa på kartan" i karaktärsbiblioteket,
eller direkt med `#resa=<id>` i adressen (till exempel `#resa=mat`). Mats resa är förlagan.

**Data** – `data/resor.json`, en post per karaktär (samma id som i `characters.json`):

```json
"mat": {"stopp": [
  {"plats": "emonds-field", "bok": 1, "text": "Flyr på Winternight …"},
  {"plats": "taren-ferry",  "bok": 1, "satt": "land", "text": "Korsar Taren …"},
  {"plats": "tear",         "bok": 3, "satt": "flod", "via": ["aringill"], "text": "…"}
]}
```

- `plats` – id i `locations.csv`. Saknas platsen läggs den till där först (med "Mät koordinat").
- `bok` – i vilken bok stoppet sker. Böckerna får inte gå bakåt. Stopp efter läsgränsen döljs.
- `satt` – hur karaktären tar sig dit från föregående stopp (inte på första stoppet):
  `land` (till fots/häst), `flod` (båt på flod), `hav` (skepp), `ways`, `portalsten`, `portal`.
  De tre sista är hopp och ritas som prickade bågar.
- `via` – valfri lista med plats-id som sträckan ska passera, för att styra vägen.
- `text` – en eller två meningar om vad som händer där.

**Vägar** – sträckor till lands och vatten räknas fram automatiskt längs vägarna och floderna på
originalkartan (`out/masks_west/roads.npy`, flodmasken) och sparas i `data/rutter.json`:

```bash
python3 scripts/route_via.py      # räknar sträckor som saknas
python3 scripts/build_page.py     # stoppar om en plats, ett sätt eller en rutt saknas
```

**Visning** – varje bok har en egen färg. "Hela resan" visar allt till läsgränsen; väljer man en
bok visas den i färg och tidigare böcker blekt, senare inte alls. "Spela upp" ritar sträcka för
sträcka och följer med kameran.

## Tidslinje

Knappen "Tidslinje" visar var alla karaktärer befinner sig dag för dag, från Winternight 998 NE
till Sista striden. Reglaget går dag för dag; romberna ovanför är nyckelögonblick (ihåliga =
ungefärligt datum) och färgremsan visar böckerna. Läsgränsen begränsar hur långt reglaget går.
Länk direkt till en dag: `#tid=<dag>` (dag 0 = 1 jan 998).

- Varje stopp i `data/resor.json` har `datum` (ÅÅÅÅ-MM-DD med NE-år, Winternight = 998-03-23,
  Taisham 1 = 22 dec) – dagen karaktären kommer dit. `osaker: true` markerar uppskattade datum
  och `borta` ett datum då karaktären lämnar kartan (död eller försvunnen). Stopp i bok 0 saknar datum.
- Mellan två stopp står karaktären kvar tills den måste ge sig av (restid efter rutten: ungefär
  25 miles/dag till lands, 50 med båt på flod, 100 till sjöss) och rör sig sedan längs rutten.
  Hopp (ways, portalsten, portal) sker samma dag som ankomsten.
- `data/tidslinje.json`: nyckelögonblick, när varje bok slutar, start och slut.
- Slagen får `dag` i `data/battles.json` och visas på kartan först från den dagen.
- Datumen bygger på wikins årssidor (998–1000 NE) fram till Knife of Dreams; bok 12–14 saknar
  kronologi och är uppskattade. `scripts/data_tools/add_datum.py` sätter alla datum.

## Spoilerskydd och granskning

Karaktärernas `titel`, `ingress` och `om` beskriver bara det man vet när karaktären dyker upp. Senare
titlar ligger i `titel_senare` (`[{bok, text}]`) och senare fakta som händelser, som döljs efter vald bok.
Relationstexter beskriver alltid den andra personen (sidan visar "Namn – text"). Varje relation har `bok`
(då texten stämmer) och kan ha `fore` (`[{bok, text}]`, texter som visas innan dess).

```bash
python3 scripts/check_data.py              # kontrollerar att händelser, resor, slag och datum stämmer med varandra
python3 scripts/record_video.py two-rivers # spelar in slagsvideon igen (kräver att src/ serveras på localhost:8765)
```

Faktagranskningen i november 2026 finns i `scripts/data_tools/granskning_*.py`.

## Källor

Originalkartan är Westlands-kartan av Adam Whitehead. Texterna om karaktärer och slag är egna sammanfattningar baserade på böckerna, Wheel of Time-wikin, Dragonmount och Reactor/Tor.com. Projektet är för privat bruk.

## Publicering

Mappen `site/` publiceras automatiskt till GitHub Pages
(https://oskarwikstrom85.github.io/wot_map/) vid varje push till `main`
som ändrar `site/`. Flödet finns i `.github/workflows/pages.yml` och kan
också startas manuellt under fliken Actions.
