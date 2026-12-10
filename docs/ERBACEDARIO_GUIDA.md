# Erbacedario: guida per scrivere le schede

Ogni pianta e' un file in `_erbacedario/<nome>.md` (layout `erba`, nessun testo fisso nel layout). Si gestisce anche da admin > Erbacedario.

## Front matter (campi letti da layout e lista)
- `title`: nome comune (la lista raggruppa per iniziale).
- `description`: UNA frase (max ~150 caratteri): che pianta e', a cosa serve tradizionalmente. Compare nella card e nei motori di ricerca.
- `scientifico`: nome binomiale con autore (es. *Melissa officinalis* L.).
- `famiglia`, `parti` (parti utilizzate), `habitat` (dove cresce / come si coltiva, 1 frase).
- `proprieta`: 2-4 voci separate da virgola, minuscole (diventano le pillole della card: le prime 3).
- `teaser` (facoltativo): percorso foto, compare nella card al posto della lettera.
- `ordine: 99`, `in_home: false` (non toccare se non serve).

## Corpo (stesse 4 sezioni, in questo ordine)
1. `## Descrizione`: aspetto, altezza, fioritura, profumo.
2. `## Usi tradizionali`: solo usi "tradizionali" (mai "cura", "guarisce", "previene").
3. `## Come si prepara`: una preparazione semplice (infuso/decotto) con dosi indicative.
4. `## Avvertenze`: allergie di famiglia, gravidanza/allattamento, interazioni, eccessi. Sempre presente.

## Regole di tono
- Linguaggio divulgativo, mai promesse terapeutiche. Verbi: "si usa tradizionalmente", "e' noto per".
- Niente dati inventati (dosi cliniche, percentuali, studi). Se non si e' sicuri, si omette.
- Lunghezza: 90-140 parole totali. Ogni scheda e' una "pillola".
- La nota di cautela finale e' gia' nel layout: non ripeterla.
