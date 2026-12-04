# CLAUDE.md – Westlands-kartan

Oskars personliga, interaktiva karta över Wheel of Time. README.md beskriver mappar, byggsteg och
dataformat. Den här filen samlar det som har bestämts under arbetet och hur arbetet går till.

## Kommunikation

- Skriv till Oskar på svenska. Allt innehåll på sidan är också på svenska, utom namn och begrepp som
  böckerna använder på engelska (Aes Sedai, Whitecloaks, Ways, Tel'aran'rhiod och liknande).
- Oskar läser fortfarande serien. Spoilerskyddet är viktigt (se nedan).
- Föreslå gärna nästa steg, men gör större saker (nya funktioner, nya slag, omfattande dataändringar)
  först när han har sagt ja.

## Publicering

- Huvudsidan är GitHub Pages: https://oskarwikstrom85.github.io/wot_map/
  En push till `main` som ändrar `site/**` publiceras automatiskt (`.github/workflows/pages.yml`).
- De äldre claude.ai-artefakterna i README (kartan, Two Rivers, Cairhien) är delade. Uppdatera dem
  bara när Oskar uttryckligen säger "publicera".
- De nyare slagen saknar "Exportera"-knapp (fältet `export` i `battles.json`), eftersom den kräver
  en delbar claude.ai-sida per slag. Skapa sådana bara om Oskar ber om det.

## Arbetsgång vid ändringar

1. Ändra i `data/` eller `src/`, aldrig direkt i `site/index.html` (den byggs).
2. Större dataändringar görs som skript i `scripts/data_tools/`, så att de går att köra om och läsa i efterhand.
3. Kör `python3 scripts/check_data.py` (konsistens: händelser mot resor, slagdeltagare på plats,
   datum inom bokens tidsspann). Tre kvarvarande fynd är avsiktliga: Birgitte i Tanchico (drömmen),
   Failes horn-händelse kopplad till Merrilor fast hon är i Blighten, och Tam vid Cairhien (Andorfronten).
4. Kör `python3 scripts/route_via.py` om nya resstopp har tillkommit, sedan `python3 scripts/build_page.py`.
5. Kontrollera i webbläsare (Playwright, sidan serverad lokalt) innan push. Titta på resultatet, inte bara att det byggs.
6. Committa med en svensk commit-text och pusha till `main`.

## Regler för datan

- **Spoilerskydd.** Läsgränsen ("Jag har läst till och med") styr vad som visas.
  - Händelser och resstopp döljs efter vald bok via `bok`.
  - `titel`, `ingress` och `om` i `characters.json` får bara säga det man vet när karaktären dyker upp
    (`forsta_bok`). Senare titlar läggs i `titel_senare: [{bok, text}]`, senare fakta som händelser.
  - Slag: det som avslöjar senare böcker läggs i `senare: [{bok, text}]`, inte i `betydelse` eller `forlopp`.
  - Animationerna (`site/slag/`) är fristående sidor utan läsgräns. Där får det som hör till slaget självt
    stå med, men inte avslöjanden från senare böcker.
- **Relationer** beskriver alltid den andra personen, eftersom sidan visar "Namn – text".
  Exempel hos Graendal: "Aviendha – gjorde henne till sin slav". Varje relation har `bok` (då texten
  stämmer) och kan ha `fore: [{bok, text}]` med tidigare formuleringar.
- **Kalender.** `datum` är ÅÅÅÅ-MM-DD med NE-år och gregoriansk månad/dag. Winternight = 998-03-23,
  Taisham 1 = 22 december. `osaker: true` för uppskattade datum. Bok 12–14 saknar säker kronologi.
- **Källor.** Faktagranska mot Encyclopaedia WoT, wot.fandom.com (inklusive årssidorna 998–1000 NE)
  och Reactors omläsning. En fullständig granskning gjordes i november 2026
  (`scripts/data_tools/granskning_*.py`). Vid osäkerhet: fråga hellre än gissa.

## Slagsanimationer

- Two Rivers (`src/slag/two-rivers.html`) är motorn och mallen. Nya slag ligger i `src/slag/<id>/` med
  `paint.js` (kartorna), `svg.js` (etiketter, effekter, enheter och kort i `GROUPS`), `scenes.js` (`SCENES`)
  och `config.json`. Bygg med `make_battle_page.py <id>`, sedan `build_export.py <id>` och
  `record_video.py <id>` (kräver att `src/` serveras på localhost:8765, Chrome och ffmpeg).
- Lägg till `"animation": "slag/<id>.html"` i `battles.json` så visas "Se slaget".
- Etiketter som skapas med ett id döljs tills en scen visar dem. Ge permanenta etiketter `null` som id.
- Kontrollera varje scen med skärmbilder innan publicering.
- Animerade: De skinande murarna, Falme, Stenen i Tear, Two Rivers, Cairhien, Dumai's Wells, Malden,
  belägringen av Caemlyn och Seanchans anfall mot Tar Valon.
- Kvar: Maradon (bok 13). Bok 14 (Caemlyns fall, Merrilor, Shayol Ghul) väntar tills Oskar säger till.

## Kartlagren

Råmaterialet för att måla om kartan (`out/`, ca 1,1 GB: masker, detaljlager, originalkartan med
Aielöknen) finns inte i repot. Det har inte flyttats med, så omritning av kartlagren kräver att
`prepare_masks.py`, `extend_waste.py` med flera körs om från originalkartan. Data, resor, tidslinje
och animationer kan ändras utan det.

## graphify

This project has a knowledge graph at graphify-out/ with god nodes, community structure, and cross-file relationships.

Rules:
- When graphify-out/graph.json exists, run `graphify query "<question>"` before your first grep, search or source-file read for a codebase question, and put this rule in every subagent prompt that explores code. Read raw files only for lines the graph or an earlier read already located. Use `graphify path "<A>" "<B>"` for relationships and `graphify explain "<concept>"` for focused concepts. When the answer is under a Markdown heading, `graphify section "<heading>"` prints that section's text, so the .md need not be opened. These return a scoped subgraph, usually much smaller than GRAPH_REPORT.md or raw grep output.
- If graphify-out/wiki/index.md exists, use it for broad navigation instead of raw source browsing.
- Read graphify-out/GRAPH_REPORT.md only for broad architecture review or when query/path/explain do not surface enough context.
- After modifying code, run `graphify update .` to keep the graph current (AST-only, no API cost).
- A committed graphify-out/graph.json is rewritten whole on every build, so a large diff to it in a pull request is expected. Do not flag it as churn or suggest skipping the graph rebuild or its hooks.
