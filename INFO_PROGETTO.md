# Sonhaus — specifiche del server

Ultimo aggiornamento: 2026-11-27.

Questo file dice **cosa** costruire in `Sonhaus_SERVER`. Come lavorare nel repo (comandi, regole, metodo) sta in `CLAUDE.md`.

**Indice**: 1 Contesto · 2 Decisioni · 3 Obiettivi · 4 Milestone · 5 Architettura · 6 Contratto API · 7 Dati sul disco · 8 Sicurezza · 9 Qualità · 10 Messa in servizio · 11 Decisioni aperte · 12 Fuori perimetro

---

## 1. Contesto

Sonhaus è un servizio musicale self-hosted: cerchi un brano, lo ascolti, la riproduzione continua da sola con brani simili, e col tempo ti costruisci una libreria. Questo repo è il **server**: risponde al player su `/api`, prende i metadati da YouTube Music, scarica l'audio la prima volta che un brano viene ascoltato e poi lo serve dal disco.

| Componente | Repo | Stato |
|---|---|---|
| Ricerca sull'API di YouTube Music | [`Youtube-REA`](https://github.com/Leixien/Youtube-REA) | Fatta: documenti e un client di prova in Python |
| Player web | [`Sonhaus_WEB`](https://github.com/Leixien/Sonhaus_WEB) | M0–M4 fatte, contro un mock dell'API |
| Server | `Sonhaus_SERVER` (questo repo) | Solo documenti |
| Eseguibile desktop | Da decidere (`Sonhaus_WEB` §11.2) | Dopo |

Il server gira sul server Ubuntu di casa dell'utente, in un container Docker, ed è raggiungibile solo dai dispositivi della tailnet Tailscale dell'utente.

**Cosa resta fuori da qui e perché.** Le regole per ottenere l'audio stanno in `Youtube-REA/docs/streaming.md` e valgono così come sono (§5.4). Il comportamento dell'API lo decide il contratto in `Sonhaus_WEB` (§6).

## 2. Decisioni

### Prese dall'utente (non riaprirle)

- **Rust**, anche per impararlo: l'utente scrive alcuni pezzi del server (§4, "Pezzi per te").
- **Docker** sul server di casa. Sull'host non si installa niente oltre a Docker.
- **Solo tailnet**: il container ascolta su `127.0.0.1:8090`, e Tailscale lo pubblica in HTTPS su `https://leixien.tailf9a974.ts.net:10000`. Niente esposizione su Internet.
- **Una sola origine**: lo stesso server serve la build del player e `/api`.
- **Audio AAC in M4A** (itag 140) così come arriva da YouTube, senza ricodifica.
- **yt-dlp come componente esterno** per l'audio; tutto il resto è codice proprio, compreso il client di YouTube Music (decisione del 2026-11-25 in `Youtube-REA`).
- **Il contratto API** resta in `Sonhaus_WEB/INFO_PROGETTO.md` §7 finché questo server non lo implementa tutto.

### Accettate dall'utente il 2026-11-27 (si possono cambiare in corso)

Proposte da chi ha scritto queste specifiche. Valgono finché un lavoro non mostra che conviene altro: in quel caso ci si ferma e si chiede.

| # | Proposta | Motivo |
|---|---|---|
| P1 | HTTP con **axum** su **tokio** | È lo stack Rust più usato per i servizi web: documentazione ed esempi abbondanti, utile per chi impara |
| P2 | **SQLite** con `rusqlite` (libreria inclusa nella build) per sessioni, libreria e cronologia | Un file, nessun servizio in più, backup copiando un file |
| P3 | **reqwest** con rustls per parlare con YouTube Music | Client HTTP standard; rustls evita di dipendere da OpenSSL nel container |
| P4 | `serde` e `serde_json` per il JSON, `tracing` per i log, `argon2` per la password | Le scelte standard per ognuna di queste cose |
| P5 | Un solo utente, con nome e hash della password nella configurazione (variabili d'ambiente) | Il login ha già il nome utente; più utenti si aggiungono dopo (`Sonhaus_WEB` §11.6) |
| P6 | Identificativo di un brano = `videoId` di YouTube | 11 caratteri `[A-Za-z0-9_-]`: rispetta già la regola degli identificativi del contratto |
| P7 | La build del player si costruisce dentro l'immagine Docker, da `Sonhaus_WEB` clonato accanto a questo repo | Un `docker compose up --build` aggiorna tutto; niente file copiati a mano |
| P8 | yt-dlp nella versione binaria autonoma, dentro il volume dei dati, aggiornato ogni notte dal server stesso | Le regole 2, 3 e 5 di `streaming.md`: nightly, aggiornamento senza riavvio, versione precedente pronta |

## 3. Obiettivi

**Obiettivi**

- Il player web funziona contro il server vero senza cambiare una riga: stesso contratto del mock.
- Un brano già ascoltato suona sempre, anche se YouTube o yt-dlp non rispondono.
- Quando la sorgente non risponde, il server lo dice (`source: "degraded"`) invece di fallire a caso.
- Si mette in servizio e si aggiorna con un comando, e si guasta in modo leggibile dai log.
- Il codice è fatto di pezzi piccoli e testati, adatti a chi sta imparando Rust.

**Non obiettivi di questa fase**: più utenti, ricodifica dell'audio, testi delle canzoni, pagine di album e artisti, sincronizzazione tra dispositivi, accesso da Internet senza Tailscale.

**Anti-obiettivi** (un fallimento anche se funziona)

- Logica di estrazione dello stream scritta qui (firme, PO token, SABR): è di yt-dlp.
- Il browser che contatta YouTube o Google: copertine e audio passano dal server.
- Un comando di shell costruito con dati che arrivano da fuori.
- Errori muti: ogni guasto finisce nei log e, se riguarda l'utente, nella risposta.

## 4. Milestone

Ogni milestone è finita quando i suoi criteri sono veri e i controlli di `CLAUDE.md` sono verdi. I criteri sono comportamenti che si possono provare dal player, senza leggere codice.

**Pezzi per te.** In ogni milestone alcuni pezzi piccoli e isolati sono marcati per l'utente. Il test viene scritto prima da Claude; l'utente scrive la funzione finché `cargo test` è verde, e Claude spiega i concetti di Rust che servono. Se un pezzo non lo vuoi scrivere, lo scrive Claude: non blocca la milestone.

### S0 — Scaffold

- [ ] Progetto Cargo con axum, `GET /api/status` che risponde secondo il contratto.
- [ ] Il server serve la build del player: aprendo l'indirizzo si vede la pagina di login di Sonhaus.
- [ ] Dockerfile a più fasi (build del player, build del server, immagine finale piccola con yt-dlp e Deno) e `compose.yaml`.
- [ ] In servizio sul server di casa: dal telefono, nella tailnet, `https://leixien.tailf9a974.ts.net:10000` mostra il login.
- [ ] CI: `cargo fmt --check`, `cargo clippy`, `cargo test`.
- Pezzo per te: l'handler di `GET /api/status` (il primo "ciao mondo" in axum).

### S1 — Login e ricerca

- [ ] `POST /api/login`, `POST /api/logout`, `GET /api/me` con cookie di sessione (§8).
- [ ] `GET /api/search` e `GET /api/suggest` con risultati veri da YouTube Music.
- [ ] Copertine servite dal server su `/api/artwork/{id}`, prese da YouTube e tenute in cache: il browser non contatta Google.
- [ ] Dal player: entro, cerco "Paper Lanterns" o un brano vero, vedo i risultati con le copertine.
- Pezzo per te: la funzione che trasforma una riga dei risultati di YouTube nel `Track` del contratto, con i test pronti su un esempio di risposta.

### S2 — Ascolto

- [ ] `GET /api/stream/{id}`: al primo ascolto il server scarica il brano con yt-dlp, poi lo serve dal disco, con le richieste `Range` (`Sonhaus_WEB` §7.4).
- [ ] Due richieste dello stesso brano durante il download aspettano lo stesso download, non ne fanno due.
- [ ] `POST /api/tracks/{id}/prefetch`: scarica in anticipo, al massimo due download insieme.
- [ ] Errori: `404`, `503 source_unavailable`, `504 source_timeout`, secondo il contratto.
- [ ] `GET /api/status` dice `degraded` quando l'estrazione fallisce (§5.4), e `cached` nei brani è vero quando il file c'è.
- [ ] Dal player: cerco un brano, lo sento entro pochi secondi; la seconda volta parte subito; con la rete del server staccata i brani già ascoltati suonano ancora.
- Pezzo per te: la funzione che decide il nome del file in cache di un brano, e rifiuta gli identificativi non validi.

### S3 — Radio e home

- [ ] `GET /api/tracks/{id}/radio`: la playlist `RDAMVM` + `videoId` (`Youtube-REA/docs/innertube.md`).
- [ ] `GET /api/home`: le sezioni della home di YouTube Music, solo con i brani.
- [ ] Dal player: la musica continua da sola a fine coda; la home mostra sezioni vere.
- Pezzo per te: il parser di una voce della radio (`playlistPanelVideoRenderer`).

### S4 — Libreria

- [ ] Preferiti, playlist e cronologia in SQLite, secondo le regole di `Sonhaus_WEB` §7.3.
- [ ] Il server ricorda il `Track` di ogni identificativo che ha mandato, così libreria e cronologia hanno titoli e copertine anche giorni dopo.
- [ ] Dal player: i flussi di M4 funzionano e sopravvivono al riavvio del container.
- Pezzo per te: il controllo che un nuovo ordine di una playlist sia una permutazione delle voci (`409` altrimenti).

### S5 — Manutenzione

- [ ] Aggiornamento notturno di yt-dlp (nightly), con la versione precedente tenuta da parte e il ritorno indietro a portata di comando.
- [ ] Controllo periodico su un brano noto (§5.4), che segna la sorgente come degradata.
- [ ] Limite allo spazio della cache audio, con eliminazione dei brani ascoltati meno di recente (soglia da decidere, §11).
- [ ] Backup del database con un comando.

## 5. Architettura

### 5.1 Pezzi

```
src/
  main.rs        avvio: configurazione, database, router, compiti periodici
  config.rs      variabili d'ambiente (§10.2)
  api/           un modulo per gruppo di endpoint: status, auth, search, stream, radio, home, library
  auth.rs        sessioni e password
  ytmusic/       client di YouTube Music: client.rs (HTTP), parse.rs (funzioni pure, testate)
  audio/         yt-dlp.rs (l'unica funzione che lancia yt-dlp), cache.rs (file su disco), downloads.rs
  library/       SQLite: preferiti, playlist, cronologia, brani conosciuti
  web.rs         la build del player, con il fallback a index.html per le route della SPA
```

I due punti che parlano col mondo esterno, il client di YouTube Music e il downloader, sono dietro un'interfaccia (un trait, in Rust). Nei test si sostituiscono con dei finti: i test non toccano mai la rete.

### 5.2 YouTube Music

Le chiamate sono quelle documentate in `Youtube-REA/docs/innertube.md`: `search`, `music/get_search_suggestions`, `next` (radio), `browse` (home). Sono anonime e senza token.

- I parser cercano le chiavi a qualunque profondità, come `client/ytm.py`, perché la struttura cambia tra un test A/B e l'altro.
- La versione del client (`clientVersion`) sta nella configurazione, così si aggiorna senza ricompilare.
- Una risposta che non si riesce a leggere è un errore nei log con l'endpoint, mai un elenco vuoto silenzioso.
- Il filtro "solo brani" della ricerca richiede un `params` non ancora catturato (`Youtube-REA/docs/metodo.md`). Fino ad allora la ricerca tiene le righe con un `videoId`, video compresi.

### 5.3 Ascolto

```
GET /api/stream/{id}
  ├─ il file c'è ─────────────────────────────► servito dal disco, con Range
  └─ non c'è ─► download già in corso? ─ sì ─► aspetta quello
                                       └ no ─► yt-dlp → file temporaneo → rinomina → servito
```

- Il file si rinomina solo a download finito: un file in cache è sempre completo.
- Il download si fa tutto prima di rispondere. Un brano di 4 minuti in AAC pesa circa 4 MB, quindi pochi secondi; il contratto concede fino a 30 secondi. Servire mentre scarica si fa solo se servirà.
- Timeout del download: 40 secondi, poi `504 source_timeout` (il player rinuncia a 45).

### 5.4 yt-dlp

Valgono le regole di `Youtube-REA/docs/streaming.md`:

1. Cache al primo ascolto.
2. Canale nightly, aggiornato ogni notte.
3. Processo esterno con timeout, dietro una sola funzione: `video_id → file audio`.
4. Controllo automatico ogni qualche ora su un brano noto; se fallisce, `GET /api/status` dice `degraded`.
5. La versione precedente a portata di mano.

yt-dlp richiede un runtime JavaScript per YouTube: nell'immagine c'è Deno (versione minima 2.3.0, wiki EJS di yt-dlp). Il comando chiede solo l'audio M4A: `-f 140` (o `bestaudio[ext=m4a]`), senza conversioni, quindi senza ffmpeg.

La sorgente è `degraded` quando l'ultimo download o l'ultimo controllo è fallito e nessuno è riuscito dopo.

## 6. Contratto API

Il contratto è `Sonhaus_WEB/INFO_PROGETTO.md` §7, versione 1. Il server lo implementa per intero, comprese le regole degli endpoint di M4 e i codici d'errore.

- Una modifica al contratto si fa prima lì, poi nel player e nel mock, poi qui.
- Ogni endpoint ha test d'integrazione che controllano forma e codici delle risposte, con YouTube e yt-dlp sostituiti dai finti.
- La prova finale di ogni milestone è il player vero contro il server vero: `VITE_API_TARGET=https://leixien.tailf9a974.ts.net:10000 npm run dev` in `Sonhaus_WEB`, oppure la build servita dal server.

## 7. Dati sul disco

Tutto sta in un volume Docker montato in `/data`:

| Percorso | Contenuto |
|---|---|
| `/data/sonhaus.db` | SQLite: sessioni, brani conosciuti, preferiti, playlist, cronologia |
| `/data/audio/<videoId>.m4a` | Cache dell'audio |
| `/data/artwork/<videoId>.jpg` | Cache delle copertine |
| `/data/bin/yt-dlp`, `/data/bin/yt-dlp.prev` | yt-dlp corrente e precedente |

Il nome di ogni file deriva solo da un identificativo validato: nessun percorso arriva dalla richiesta.

## 8. Sicurezza

- **Rete**: il container pubblica `127.0.0.1:8090`; da fuori si arriva solo da Tailscale, in HTTPS.
- **Sessione**: cookie `HttpOnly`, `SameSite=Lax`, `Secure`. Sessioni in SQLite, scadenza 30 giorni, cancellate al logout.
- **Password**: hash argon2 nella configurazione, mai in chiaro nel repo. Login sbagliati rallentati (al massimo uno al secondo per indirizzo).
- **Origin**: le richieste non `GET` con un `Origin` diverso dal proprio vengono rifiutate (`Sonhaus_WEB` §7.1).
- **yt-dlp**: lanciato con `Command` e argomenti separati, mai attraverso una shell. L'identificativo è validato (`^[A-Za-z0-9_-]{11}$`) prima di diventare un URL, e `--` separa le opzioni dall'URL.
- **Player**: servito con `Content-Security-Policy: default-src 'self'` (la build del player è pensata per questo).
- **Niente segreti nel repo**: la configurazione vera sta in un file `.env` sul server, in `.gitignore`.

## 9. Qualità

| Tipo | Strumento | Cosa copre |
|---|---|---|
| Unità | `cargo test` | Parser di YouTube Music su esempi di risposta, nomi dei file in cache, regole della libreria, validazione degli identificativi |
| Integrazione | `cargo test` con il router axum | Ogni endpoint del contratto: forma, codici, cookie, Range, con YouTube e yt-dlp finti |
| Dal vivo | Comando manuale, fuori dalla CI | Una ricerca e un download veri, per sapere se YouTube è cambiato |
| Fine milestone | Il player web contro il server | I criteri della milestone, provati a mano |

Gli esempi di risposta di YouTube nei test sono ridotti all'essenziale, con titoli e nomi sostituiti: niente sessioni, IP o token, e niente audio.

`cargo fmt --check` e `cargo clippy -- -D warnings` sono verdi a ogni commit.

## 10. Messa in servizio

### 10.1 Sul server

```bash
git clone https://github.com/Leixien/Sonhaus_WEB.git
git clone <questo repo> Sonhaus_SERVER
cd Sonhaus_SERVER && cp .env.example .env    # poi si compila .env
docker compose up -d --build
sudo tailscale serve --bg --https=10000 http://127.0.0.1:8090
```

Aggiornare: `git pull` nei due repo e di nuovo `docker compose up -d --build`. Log: `docker compose logs -f`.

### 10.2 Configurazione

| Variabile | Esempio | Cosa |
|---|---|---|
| `SONHAUS_USERNAME` | `leixien` | Nome utente |
| `SONHAUS_PASSWORD_HASH` | `$argon2id$...` | Hash della password; un comando del server lo genera |
| `SONHAUS_DATA_DIR` | `/data` | Volume dei dati |
| `SONHAUS_WEB_DIR` | `/app/web` | Build del player dentro l'immagine |
| `SONHAUS_YTM_CLIENT_VERSION` | `1.20261122.17.00` | Versione del client di YouTube Music |

## 11. Decisioni aperte

Non vanno anticipate nel codice. Se un lavoro ne tocca una, ci si ferma e si chiede.

1. **Account YouTube**: alcuni brani (con limiti d'età, o certi formati) richiedono una sessione loggata e i cookie. Senza, quei brani non sono disponibili.
2. **PO token**: se YouTube li richiede anche ai client usati da yt-dlp di default, servono token forniti dall'esterno (PO Token Guide di yt-dlp). È il rischio principale della scelta di yt-dlp.
3. **Spazio della cache audio**: quanto spazio lasciare (oggi ci sono circa 417 GB liberi) e se eliminare i brani vecchi.
4. **Notifiche** quando il controllo di yt-dlp fallisce: per esempio attraverso `homelab-notify`, che l'utente ha già.
5. **Più utenti**: struttura del database pronta o no fin da S4.

## 12. Fuori perimetro

- Il player e le sue regole: stanno in `Sonhaus_WEB`.
- Estrazione dello stream fatta in casa: firme, PO token, SABR.
- Accesso da Internet senza Tailscale.
- Uso diverso da quello personale. Aprire un'istanza ad altri ha implicazioni legali (condizioni d'uso di YouTube, diritti sui contenuti) da valutare prima.
