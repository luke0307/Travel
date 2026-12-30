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

- `Data aggiunta ai preferiti` e `Data aggiunta alle playlist`: formato AAAA-MM-GG (UTC).
- `BPM`: campo `Tempo` di Exportify, arrotondato. È una stima automatica e può risultare doppio o metà del tempo percepito.
- `Genere` e `Fonte genere`:
  - Spotify (artista): 335
  - Deezer (album): 61
  - iTunes (brano): 23
  - nessun genere trovato: 6
  - MusicBrainz (artista): 1
  - "Spotify (artista)" e "MusicBrainz (artista)" descrivono l'artista; "Deezer (album)" l'album; "iTunes (brano)" il brano.
- `ID Spotify`: URI del brano.

## Note

- Più artisti, playlist, date o generi sono separati da `;`.
- L'abbinamento tra preferiti e playlist considera anche edizioni diverse con stesso titolo e stessi artisti. Le edizioni diverse entrambe nei preferiti restano su righe separate.

## Cluster

`Cluster` segue le playlist personali. I brani senza playlist (o solo in NUOVA) sono assegnati per genere e artista, e Bob Dylan ha un cluster a sé. Se un brano è in più playlist vale la prima. I brani indie della playlist Elettronica sono spostati in Indie / Alternative. `Origine cluster` dice quale regola è stata usata.

## Schema Discogs

`Genere (schema Discogs)` e `Stile (schema Discogs)` seguono i due livelli Genere → Stile di Discogs. Sono assegnati per artista con una revisione manuale, non scaricati da Discogs. `Affidabilità revisione` segnala le righe da verificare. La colonna `Genere` resta quella originale delle fonti.
