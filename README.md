# Oliver OS City

Top-down animated city — visuellt gränssnitt för Oliver OS.

## Deploy

1. Push till privat GitHub-repo
2. Cloudflare Pages: `Build command` = *(tom)*, `Output` = `/`

## Sprites

Lägg karaktärssprites i `assets/chars/<id>.png` (oliver, webster, saga, pascal, morse).  
Bygg-sprites i `assets/buildings/<id>.png`.

Canvas-renderaren faller automatiskt tillbaka till färgade placeholders om bilden saknas.

## State

Supabase `eiixsjcqcmgcullkjjhp` — läser `navet_briefs` för mailbox-badge.
