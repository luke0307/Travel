# Musica

| File | Contenuto |
|---|---|
| `brani.csv` | Canzone, album, artista, playlist, presenza nei preferiti, BPM (dato di Spotify) e ID Spotify |

## Ultima esportazione: 29 dicembre 2026

Il file ha **321 righe**:

- 261 da "Brani che ti piacciono", su 348 totali
- 60 presenti solo nelle playlist
- 19 preferiti non sono in nessuna delle playlist, tra i brani visibili
- 8 righe sono in più di una playlist

I brani mancanti non sono mostrati dal connettore Spotify per restrizioni di licenza.

## Playlist

| Playlist | Brani totali | Esportati | Mancanti |
|---|---|---|---|
| #01 - Deep | 47 | 41 | 6 |
| #02 - Elettronica | 70 | 52 | 18 |
| #03 - Rap | 21 | 9 | 12 |
| #04 - Indie ITA | 19 | 14 | 5 |
| #05 - Art Rock | 28 | 15 | 13 |
| #06 - Rock | 28 | 24 | 4 |
| #07 - Techno | 60 | 54 | 6 |
| #08 - Reggae / Dub | 16 | 8 | 8 |
| #09 - Jazz | 7 | 3 | 4 |
| #10 - Afrobeat / Funk | 9 | 8 | 1 |
| #11 - Soul | 4 | 4 | 0 |
| #12 - Blues/Country | 2 | 2 | 0 |
| #13 - Indie/Alternative | 57 | 39 | 18 |
| #14 - Art Electronic | 6 | 4 | 2 |
| #15 - Swing | 2 | 2 | 0 |
| #16. Classic | 3 | 2 | 1 |
| 17. ITA History | 1 | 1 | 0 |
| 18. Drum n Bass | 1 | 0 | 1 |
| NUOVA | 29 | 25 | 4 |

## Note

- Più artisti o più playlist sono separati da `;`.
- L'abbinamento tra preferiti e playlist considera anche edizioni diverse con stesso titolo e stessi artisti.
- La colonna `Playlist` è vuota se il brano non risulta in nessuna playlist. Potrebbe comunque essere tra i mancanti di una playlist.

## ID e data di aggiunta

`ID Spotify` è l'URI del brano (`spotify:track:…`). Se lo stesso titolo e artista compare con URI diversi, la riga riporta il primo trovato (i preferiti vengono prima).

La data di aggiunta ai preferiti o alle playlist non è nel CSV: il plugin Spotify non la restituisce.
