# Musica

| File | Contenuto |
|---|---|
| `brani.csv` | Brani preferiti e delle playlist, con date di aggiunta, BPM, genere e ID Spotify |

## Ultima esportazione: 29 dicembre 2026

I dati vengono dall'export CSV di Exportify. Il file ha **426 righe**:

- 426 in "Brani che ti piacciono" (tutti): 348 dall'export, più 78 che erano solo nelle playlist, aggiunti ai preferiti il 30 dicembre 2026
- 23 preferiti non sono in nessuna delle playlist elencate
- 6 righe sono in più di una playlist

## Playlist incluse

| Playlist | Brani |
|---|---|
| #01 - Deep | 47 |
| #02 - Elettronica | 70 |
| #03 - Rap | 21 |
| #04 - Indie ITA | 19 |
| #05 - Art Rock | 28 |
| #06 - Rock | 28 |
| #07 - Techno | 60 |
| #08 - Reggae / Dub | 16 |
| #09 - Jazz | 7 |
| #10 - Afrobeat / Funk | 9 |
| #11 - Soul | 4 |
| #12 - Blues/Country | 2 |
| #13 - Indie/Alternative | 57 |
| #14 - Art Electronic | 6 |
| #15 - Swing | 2 |
| #16. Classic | 3 |
| 17. ITA History | 1 |
| 18. Drum n Bass | 1 |
| NUOVA | 29 |

## Colonne

In ordine: `ID Spotify`, `Titolo`, `Artista`, `Album`, `BPM`, `Genere`, `Fonte genere`, `Brani preferiti (data aggiunta)`, `Playlist (data aggiunta)`, `Cluster`.

- Date in formato AAAA-MM-GG (UTC). Tutti i brani sono nei preferiti.
- `BPM` è il campo `Tempo` di Exportify, arrotondato: può risultare doppio o metà del tempo percepito.
- Più artisti, playlist o generi sono separati da `;`.

## Cluster

Sono le 18 playlist personali (da #01 a 18). Se un brano è in più playlist sono riportate tutte, separate da `;`. I brani senza playlist, o solo in NUOVA, sono assegnati al cluster più vicino per genere e artista.
