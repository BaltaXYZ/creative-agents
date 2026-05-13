# Codex-projektanalys

## 1. Kort sammanfattning

Projektet är ett ramverk för att starta och driva kreativa produktprojekt med hjälp av ett agentteam. Användaren kan komma med en produktide, app, kampanj, varumärke, bildriktning, videoide, låt, röstkoncept, lanseringsplan eller teknisk prototyp. Codex ska analysera behovet, skapa ett passande team och hjälpa projektet framåt i faser.

## 2. Hur Claude-versionen var uppbyggd

Den ursprungliga versionen hade `CLAUDE.md` som huvudmanual. Agentdefinitioner låg i `.claude/agents/` och skills låg i `.claude/skills/`. Strukturen var gjord för Claude och innehöll Claude-specifika fält som verktygslistor, modellnamn och instruktioner för hur Claude skulle delegera till agenter.

Kärnan var redan tydlig: förstå användarens ide, sätt ihop rätt kreativt team, kör projektet i faser och spara dokument i `docs/` samt media i `assets/`.

## 3. Vad som behövde ändras för Codex

Codex behöver en tydlig repo-instruktion i `AGENTS.md`, aktiva Codex-resurser i `.codex/`, och instruktioner som inte förutsätter Claude-specifika funktioner. Därför flyttades den gamla Claude-strukturen till `legacy/claude/`, medan nya agent- och skillfiler skrevs om för Codex.

Instruktionerna har också stärkts kring självständigt arbete, när Codex ska fråga användaren, hur projektmappar ska skapas, hur externa tjänster ska hanteras och hur kvalitetssäkring ska göras.

## 4. Skapade och ändrade filer

Skapat:

- `AGENTS.md`
- `README.md`
- `.codex/agents/`
- `.codex/skills/`
- `docs/codex-project-analysis.md`
- `docs/projects/`
- `assets/images/reference/`
- `assets/videos/`
- `assets/audio/`
- `scripts/`
- `.env.example`
- `.gitignore`

Ändrat:

- `CLAUDE.md` är nu en kort legacy-notis som pekar till `AGENTS.md`.
- Hjälpscripten har placerats i `scripts/`.

Arkiverat:

- Det tidigare `.claude/`-innehållet finns kvar under `legacy/claude/` för jämförelse och historik.

## 5. Hur man använder projektet i Codex

Starta en Codex-tråd i repot och beskriv den kreativa iden. Codex ska läsa `AGENTS.md`, skapa eller uppdatera en projektbrief i `docs/projects/<projekt-slug>/`, föreslå ett agentteam och driva arbetet genom relevanta faser.

För ett större projekt bör Codex tidigt skapa:

- `project-brief.md`
- `agent-team.md`
- `workplan.md`

Därefter skapas research, strategi, copy, assets, prototyper och lanseringsplaner efter behov.

## 6. Kvarvarande begränsningar

- De externa genereringsflödena kräver egna konton och API-nycklar.
- Scripten är hjälpscript, inte en komplett produktionsplattform.
- Suno-flödet är främst en copy-ready manuell workflow eftersom Suno ofta kräver inloggning och manuell generering.
- Vissa externa API:er kan ändras över tid, så script och modellnamn kan behöva uppdateras.
- Projektet innehåller mallar och arbetsinstruktioner, inte färdiga kreativa projekt.

## 7. Rekommenderade nästa steg

1. Testa projektet med en konkret produktide och låt Codex skapa `project-brief.md`, `agent-team.md` och `workplan.md`.
2. Lägg till fler agentroller när verkliga projekt visar behov, till exempel `legal-analyst`, `packaging-designer` eller `community-manager`.
3. Skapa exempelprojekt i `docs/projects/` som visar en komplett genomförd process.
4. Uppdatera hjälpscripten om externa API:er ändras.
5. Lägg till enkla valideringsscript för att kontrollera struktur, saknade nycklar och dokumentkvalitet.
