# Label Guidelines

**Last Updated**: 08 November 2025

---

## Label Categories

### Priority (Verplicht - Kies ÉÉN)

| Label | Gebruik | Kleur |
|-------|---------|-------|
| `priority: critical` | Blokkeert anderen, onmiddellijke actie vereist | 🔴 Rood |
| `priority: high` | Belangrijk voor huidige sprint | 🟠 Oranje |
| `priority: medium` | Standaard werk | 🟡 Geel |
| `priority: low` | Nice to have | 🟢 Groen |
| `priority: none` | Nog niet geprioriteerd (backlog items) | ⚪ Grijs |

---

### Component (Kies ÉÉN of MEERDERE)

| Label | Gebruik | Kleur |
|-------|---------|-------|
| `component: backend` | Java, Spring Boot, API, Database | 🔵 Blauw |
| `component: frontend` | CesiumJS, JavaScript, UI | 🟣 Paars |
| `component: devops` | Docker, Linux, Deployment, Infrastructure | ⚫ Grijs |
| `component: docs` | Documentatie, Wiki, Rapporten | 🔷 Lichtblauw |
| `component: tests` | Unit tests, Integration tests, Test rapporten | 🟢 Groen |

**Meerdere labels mogelijk**: Een issue kan bijvoorbeeld zowel `component: backend` als `component: tests` hebben.

---

### Type (Verplicht - Kies ÉÉN)

| Label | Gebruik | Kleur |
|-------|---------|-------|
| `type: feature` | Nieuwe functionaliteit toevoegen | 🟢 Groen |
| `type: bug` | Iets werkt niet, moet gefixed worden | 🔴 Rood |
| `type: documentation` | Alleen documentatie wijzigingen | 🔵 Blauw |
| `type: update` | Bestaande functionaliteit verbeteren/aanpassen | 🔷 Lichtblauw |

---

### Deliverable (Optioneel - Kies ÉÉN indien relevant)

| Label | Gebruik | Deadline |
|-------|---------|----------|
| `deliverable: pva` | Plan van Aanpak gerelateerd | Week 2 (23 nov) |
| `deliverable: deelproduct` | Tussenproduct | Variabel |
| `deliverable: onderzoek` | Onderzoeksrapport (2 koppels) | Week 8 (18 jan) |
| `deliverable: product` | Final Digital Twin product | Week 8 (18 jan) |
| `deliverable: profskills` | Professional Skills portfolio | Week 8 (18 jan) |

---

### Status (Voeg toe wanneer nodig)

| Label | Gebruik | Actie |
|-------|---------|-------|
| `blocked` | Kan niet verder door externe dependency | Escaleren naar coach/docent |
| `needs-review` | Werk is af, klaar voor peer review | Teamlid moet reviewen |
| `needs-workshop` | Vraag voor docent of workshop | Bespreken in atelier |
| `final` | Definitief afgerond - niet meer aanraken | Alleen bij kritieke bugs aanpassen |

**Let op**: `final` label betekent code/document is volledig af, goedgekeurd en mag alleen nog worden aangepast bij kritieke bugs of security issues.

---

### Sprint (Verplicht - Kies ÉÉN)

| Label | Week | Focus |
|-------|------|-------|
| `sprint: week-1` | Week 1 | Project setup, Wiki, PvA starten |
| `sprint: week-2` | Week 2 | PvA deadline (23 nov) |
| `sprint: week-3` | Week 3 | Development start |
| `sprint: week-4` | Week 4 | Backend MVP |
| `sprint: week-5` | Week 5 | Frontend MVP |
| `sprint: week-6` | Week 6 | Data integration |
| `sprint: week-7` | Week 7 | Testing & refinement |
| `sprint: week-8` | Week 8 | Final delivery (18 jan) |

---

## Label Combinaties - Voorbeelden

### Setup Taak