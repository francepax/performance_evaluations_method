# Project 6 – Dynamic inference accelerator

Riassunto delle specifiche (fonte: `Project_06_Dynamic_inference_accelerator.pdf`).

## Sistema

Server di inferenza con un acceleratore hardware che esegue un modello Transformer di text classification.

- **Arrivi**: una richiesta ogni `T` secondi (`T` variabile aleatoria), messa in una coda **FIFO**.
- **Richiesta**: sequenza di input di `L` token (`L` variabile aleatoria).
- **Batching**: l'acceleratore processa batch di al più `K` richieste.
  - Quando diventa idle e la coda non è vuota, forma **subito** un batch con le prime `b = min(K, q)` richieste (`q` = lunghezza attuale della coda).
  - Le richieste che arrivano mentre un batch è in elaborazione restano in coda per un batch successivo.
- **Servizio di un batch**:
  - overhead fisso di inizializzazione `D` secondi;
  - padding: tutte le sequenze vengono portate alla lunghezza della più lunga, quindi si processano `b · L_max` token, con `L_max = max(L_1, …, L_b)`;
  - velocità costante di `C` token/s.
  - Tempo di servizio del batch: **`S = D + b · L_max / C`**.
- Il batch è **indivisibile**: tutte le sue richieste terminano insieme alla fine del batch.

## Obiettivo minimo

Valutare **almeno il tempo di risposta** delle richieste al variare di:
- carico (workload),
- `K` (dimensione massima del batch),
- `D` (overhead di inizializzazione).

## Scenari minimi

1. `T` esponenziale, `L` esponenziale.
2. `T` esponenziale, `L` **lognormale** con la stessa media del caso 1 e un coefficiente di variazione relativamente grande.

La calibrazione dei parametri (`C`, medie, range di `K` e `D`, carichi) è a carico del gruppo, in modo da ottenere risultati significativi.

## Regole

- Analisi tramite **simulazione a eventi discreti**, seguendo il workflow visto a lezione.
- Simulatore implementato in **OMNeT++**.
- Le specifiche fissano regole, metriche e scenari minimi; si possono aggiungere metriche/esperimenti utili.
- Il risultato deve spiegare **come e perché** il sistema si comporta così, con insight significativi (trend importanti, tradeoff, comportamenti non banali). Conclusioni ovvie (es. "il tempo di risposta cresce col tempo di servizio") non contano.

## Deliverable

1. **Report** in PDF (in inglese).
2. **Codice del simulatore**: ZIP con sorgenti e configurazioni necessarie per gli esperimenti — **niente** eseguibili né file di risultati.
3. **Presentazione**: max **10 slide PowerPoint** (sistema, obiettivi, modello, configurazioni, risultati principali).

## Consegna e discussione

- Caricare tutto nel canale MS Teams del gruppo e postare un messaggio taggando il docente (`@`) dichiarando la consegna. La consegna è **definitiva** una volta confermata.
- Nessuna scadenza fissa, ma il progetto va consegnato **prima della data dello scritto** a cui si vuole partecipare.
- Discussione: tutti i membri insieme, prima dell'orale, in data comunicata dal docente.

## Struttura consigliata del report

Il report deve essere autocontenuto (comprensibile senza leggere il codice).

1. **System description** – il sistema e le sue regole, con parole proprie.
2. **Objective and performance indicators** – obiettivo dell'analisi (SMART, non "valutare la metrica X") e metriche scelte.
3. **System model** – entità, interazioni, assunzioni motivate.
4. **Simulator design** – struttura del simulatore OMNeT++ (no descrizione riga per riga).
5. **Verification and validation** – test case e risultati; validazione con modelli teorici apprezzata ma non obbligatoria.
6. **Experimental design** – scenari, fattori e valori dei parametri.
7. **Results** – tabelle e figure con spiegazioni convincenti.
8. **Conclusions** – risposte agli obiettivi.

---

# Teoria rilevante per il progetto

Riferimenti agli appunti in `docs/` (DA = `notes_on_data_analysis.pdf`, QT = `notes_on_queueing_theory.pdf`, PR = `notes_on_probability.pdf`). La parte di simulazione (workflow, warm-up, repliche, IC, OMNeT++ avanzato) è in `labs/lessons/lesson05.tex`.

## Teoria delle code: validazione

| Caso degenere | Modello | Risultato atteso |
|---|---|---|
| `K = 1`, `D = 0`, `L` esponenziale | **M/M/1** con `μ = C / E[L]` | `E[R] = 1 / (μ − λ)` (QT §3.3) |
| `K = 1`, `D > 0`, qualunque `L` | **M/G/1** con `t_S = D + L/C` | Pollaczek-Khinchine (QT §3.9) |
| qualunque caso a regime | — | **Legge di Little** `E[R] = E[N] / λ` (QT §3.3.1) |

- **P-K**: `E[N] = ρ + ρ²·(1 + CoV(t_S)²) / (2(1 − ρ))`, con `ρ = λ·E[t_S]`, `E[t_S] = D + E[L]/C`, `CoV(t_S) = (σ_L/C) / (D + E[L]/C)`. Poi `E[R] = E[N]/λ`. Vale anche con `L` lognormale, quindi valida entrambi gli scenari con `K = 1`.
- **Insight da P-K**: le code nascono dalla variabilità. A parità di media, un `L` con CoV alto (lognormale) allunga le code anche a carico basso: è l'effetto atteso nel secondo scenario, amplificato dal padding.
- Con `K > 1` non c'è un modello in forma chiusa negli appunti (è un sistema a servizio di gruppo): la simulazione serve proprio a questo. Little resta utilizzabile per controllare la coerenza tra `E[N]` (media pesata nel tempo) e `E[R]`.

## Ragionamenti utili per calibrare (ricavati da me, non dagli appunti)

- **Padding con `L` esponenziale**: il massimo di `b` esponenziali i.i.d. di media `m` ha media `m·H_b` (`H_b` = numero armonico, ≈ `ln b + 0.577`). Un batch di `b` richieste costa in media `D + b·m·H_b / C`, contro `D + b·m / C` senza padding, quindi l'efficienza utile è `1/H_b` (≈ 0.48 per `b = 4`, ≈ 0.30 per `b = 16`). Con la lognormale ad alto CV il massimo cresce più in fretta: il padding pesa di più.
- **Capacità massima** (batch sempre pieni): `λ_max ≈ K / (D + K·E[L_max(K)]/C)` richieste/s. Il tradeoff su `K` emerge così: `K` grande ammortizza `D`, ma aumenta lo spreco per padding e allunga i batch, durante i quali le nuove richieste aspettano (il sistema non attende di riempire il batch: a carico basso i batch sono piccoli e `D` non viene ammortizzato). Conviene calibrare il carico come frazione di questa capacità e verificare che i punti scelti stiano sotto la saturazione.

## Lognormale (PR §4.3 per la definizione; la conversione dei parametri è ricavata da me)

`L = e^X`, con `X ~ N(m, w²)`. Per avere media `μ_L` e coefficiente di variazione `CV`:

```
w² = ln(1 + CV²)
m  = ln(μ_L) − w²/2
```

In OMNeT++: `lognormal(m, w)`, dove `m` e `w` sono media e deviazione standard della **normale sottostante**, non di `L`. Va verificato con ECDF/QQ plot che media e CV campionari siano quelli voluti.

> ⚠️ Gli appunti di probabilità (PR §4.2.5) mettono la lognormale tra le distribuzioni a varianza infinita: non è così. La lognormale ha tutti i momenti finiti (varianza `(e^{w²} − 1)·μ_L²`), è heavy-tailed nel senso che la coda decade più lentamente di un'esponenziale. Per il progetto conta che CV e IC siano ben definiti.

## Analisi dei dati (DA)

- **Intervalli di confidenza** (§2.4.1): t di Student su `n` repliche indipendenti; numero di repliche per una precisione relativa `r`: `n = (z·S / (r·X̄))²` (§2.4.4).
- **Esperimenti accoppiati** (§2.4.2): stessi seed (`seed-set = ${repetition}`) per i diversi `K`/`D`, e IC della differenza: utile per dire "K=8 è meglio di K=4" in modo rigoroso.
- **Indipendenza** (§2.5): lag plot e correlogramma, se si usano le batch means.
- **Presentazione delle distribuzioni** (§2.1): ECDF, istogrammi, box plot del tempo di risposta (la media da sola nasconde la coda, rilevante con la lognormale). Percentili (es. 95°/99°) con IC per probabilità di successo (§2.4.3).
- **Fitting/QQ plot** (§2.3): verificare i generatori di `T` e `L`.
- **Design of experiments** (§4): full factorial su `K × D × carico × distribuzione` è fattibile; `2^k r` (§4.2) per quantificare quanta variazione del tempo di risposta spiega ciascun fattore e le interazioni (es. `K × D`).
