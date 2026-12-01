# Oliver OS City — Bygglogg

## 2026-12-01 — Session 1

### Vad som byggdes
- **Stil vald**: Animal Crossing / Townscaper isometrisk 3D-render (Oliver valde alternativ 2 av 3)
- **Byggnader (7)**: Navet, Rådhuset, Webbglans, AI Toolshop, Valvet, Verkstaden, Morse-tornet
- **Karaktärer (5)**: Oliver, Webster, Saga, Pascal, Morse — genererade i OpenArt GPT Image 2.5 Flare
- **Oliver-sprite**: Bild från Oliver (blont hår, svart väst, runda svartbågade glasögon) → konverterad till chibi-stil
- **Bykarta**: AI-genererad by i Animal Crossing-stil (assets/map.png)
- **Canvas-app**: HTML5 canvas med requestAnimationFrame-loop, karaktärer vandrar mellan byggnader
- **Features**: dag/natt-cykel (riktig klocka), HUD med klock + agent-pills, panel vid klick på byggnad, Supabase mailbox-badge

### Assets
| Fil | Källa |
|-----|-------|
| `assets/map.png` | OpenArt GPT Image 2.5 Flare (10 MB) |
| `assets/chars/oliver.png` | Oliver-foto → chibi-konverterad (1.3 MB) |
| `assets/chars/agents_sheet.png` | Sprite-sheet med Webster/Saga/Pascal/Morse (2.3 MB) |

### OpenArt projekt
- **Project ID**: `w7vv1OUoYABMVx1cyzgT`
- **Folder**: Karaktärer (`C7ar5M8gMK9UWWRafnWd`)
- **Style ref**: `resource:ob1WfAzORlyPKuPY4t4h`

### Hosting
- GitHub: `oliverhedman1995-eng/oliver-os-city` (privat)
- Deploy: Cloudflare Pages (gratis, `Build command` tom, `Output dir` = `/`)

### Supabase
- Projekt: `eiixsjcqcmgcullkjjhp`
- Läser: `navet_briefs` (mailbox-badge)

### Återstår
- [ ] Cloudflare Pages setup (koppla GitHub-repot)
- [ ] Supabase-schema för city state (`sessions`, `context_packs`, `city_log`)
- [ ] Husväktare — schemalagda agents per byggnad
- [ ] Riktig sprite-animation (walking frames)
- [ ] Individuella sprites för Webster/Saga/Pascal/Morse (nu sprite-sheet)
- [ ] Klick på karaktär → visa info/starta chat
