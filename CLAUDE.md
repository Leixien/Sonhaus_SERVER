# CLAUDE.md — Sonhaus_SERVER

Server di **Sonhaus**, un servizio musicale self-hosted. Risponde al player su `/api` e gli serve la build del player sulla stessa origine. Prende i metadati da YouTube Music con un client proprio e scarica l'audio con yt-dlp. Gira in Docker sul server di casa, raggiungibile solo dalla tailnet.

**Stato**: solo documenti. Si parte da S0. Chi chiude una milestone aggiorna questa riga e l'elenco in fondo.

## Leggere prima di scrivere codice

`INFO_PROGETTO.md` dice cosa costruire. Si aprono le sezioni che servono.

| Lavoro | Sezioni |
|---|---|
| La prima volta in una sessione | §2 Decisioni, §3 Obiettivi |
| Una milestone | La sua voce in §4 |
| Struttura, YouTube Music, ascolto, yt-dlp | §5 |
| Endpoint | §6, e il contratto in `Sonhaus_WEB/INFO_PROGETTO.md` §7 |
| Sicurezza | §8 |
| Test | §9 |

Prima di toccare YouTube Music o yt-dlp si legge `Youtube-REA` (`docs/innertube.md`, `docs/streaming.md`).

## L'utente

Decide l'architettura e verifica il comportamento; non legge il codice. Sta imparando Rust.

- Le scelte si spiegano con comportamenti, pro e contro. Mai "guarda il codice".
- I criteri si provano dal player. Le PR dicono in italiano semplice cosa cambia per chi usa Sonhaus.
- Un concetto di Rust si spiega in poche righe la prima volta che compare in un pezzo per l'utente.

## Stack

Rust stabile, edizione 2024. axum su tokio, reqwest con rustls, serde, rusqlite, tracing, argon2 (accettate in §2, si possono cambiare in corso chiedendo). yt-dlp e Deno nell'immagine Docker.

## Comandi

```
cargo run                      # server in locale (configurazione da .env)
cargo test                     # unità e integrazione, senza rete
cargo fmt --check
cargo clippy -- -D warnings
docker compose up -d --build   # sul server: build del player e del server, avvio
```

## Non negoziabili

1. **Il contratto è quello di `Sonhaus_WEB` §7.** Si cambia prima lì. Il server non inventa campi, endpoint o codici.
2. **L'estrazione dello stream è di yt-dlp.** Niente firme, PO token o SABR scritti qui.
3. **yt-dlp si lancia da una sola funzione**, con `Command` e argomenti separati, con timeout. Mai una shell, mai dati non validati negli argomenti.
4. **Nessun percorso di file arriva dalla richiesta.** I nomi derivano da identificativi validati.
5. **Il browser non contatta terze parti**: copertine e audio passano dal server.
6. **Nessuna dipendenza nuova senza chiedere.** Prima la libreria standard o una dipendenza già presente.
7. **Niente errori muti.** Ogni guasto va nei log con il contesto; all'utente arriva il codice d'errore del contratto.
8. **Niente segreti, sessioni o audio nel repo.** Gli esempi di risposta di YouTube nei test sono ridotti e senza dati di sessione.
9. **I test non toccano la rete.** YouTube Music e yt-dlp stanno dietro un trait e nei test si usano dei finti.
10. **Codice e commit in inglese, documenti in italiano.**
11. **Non dire che un controllo è verde senza averlo eseguito.**

## Metodo

- Una milestone, o una sua parte, per sessione e per ramo. PR verso `main`, merge commit (no squash), ramo cancellato dopo. Commit piccoli.
- Prima un piano breve, poi il codice.
- Le decisioni aperte (§11) non si anticipano: se un lavoro ne tocca una, ci si ferma e si chiede.
- Per le librerie si usa la documentazione aggiornata (Context7), non la memoria.

### Pezzi per te

Ogni milestone ha uno o due pezzi marcati per l'utente (§4). Per insegnare si carica la skill `rust-tutor` (`.claude/skills/rust-tutor/`); i progressi stanno in `docs/rust-diario.md`.

1. Claude prepara la firma della funzione con `todo!()` e i test che la descrivono, già falliti.
2. Claude spiega in poche righe cosa deve fare la funzione e i concetti di Rust che servono.
3. L'utente scrive la funzione; `cargo test` dice quando è giusta. Se si blocca, chiede un aiuto, non la soluzione intera.
4. Se l'utente preferisce saltare, il pezzo lo scrive Claude.

## Prima di dichiarare finito

- `cargo fmt --check`, `cargo clippy -- -D warnings`, `cargo test` verdi.
- I criteri della milestone provati dal player contro il server.
- A fine milestone un revisore indipendente, cioè un agente nuovo che non ha scritto il codice, legge il diff e queste regole. Quello che trova si corregge nella stessa PR.
- Criteri spuntati in `INFO_PROGETTO.md` §4, stato e milestone aggiornati qui.

## Milestone

- [ ] S0 — Scaffold
- [ ] S1 — Login e ricerca
- [ ] S2 — Ascolto
- [ ] S3 — Radio e home
- [ ] S4 — Libreria
- [ ] S5 — Manutenzione
