# AGENTS.md — regole per chi contribuisce con un assistente IA

Questo file è per gli agenti (assistenti IA) che lavorano al repository. Chi contribuisce a mano legga
[CONTRIBUTING.md](CONTRIBUTING.md): le regole per scrivere le guide stanno lì, e valgono anche per te.

## Prima di iniziare

1. Leggi per intero `CONTRIBUTING.md`: struttura delle guide, intestazione YAML, sezioni, stile.
2. Lavora sul branch che contiene il sito (quello con `docs/` e `zensical.toml`).
3. Se hai un dubbio su «come si fa qui», guarda le guide esistenti in `docs/` e falla nello stesso modo.

## Scrivere

- Solo italiano, con gli accenti veri: «perché», non «perche'».
- Segui la struttura e lo stile del `CONTRIBUTING.md`: sono la regola, non inventarne un'altra.
- Una azione per passo; i comandi in blocchi a sé; i nomi di pulsanti in grassetto; ogni termine tecnico
  spiegato la prima volta o aggiunto al glossario (`docs/glossario.md`).
- Metti l'essenziale all'inizio: chi legge deve capire in poche righe cosa otterrà.
- Non gonfiare i testi con frasi di raccordo: se una frase non porta informazioni, toglila.

## Non inventare

- Non inventare comandi, versioni, percorsi o nomi di menu. Se non sei sicuro, marca il punto con `(*)`
  come nelle guide esistenti, oppure segnalalo esplicitamente nella pull request.
- Non aggiornare `ultima_verifica` se non hai eseguito davvero i passi e hanno funzionato.
- Se manca un'informazione che può avere solo chi ha provato la guida (hardware, versioni usate), chiedi
  invece di riempirla con un'ipotesi.

## I file

- Modifica solo ciò che la richiesta nomina. Non riformattare, riordinare o riscrivere testo che non c'entra.
- Guida nuova: cartella `docs/<categoria>/<slug>/index.md`, immagini in `img/` (vedi `CONTRIBUTING.md`),
  e aggiungi la pagina a `nav` in `zensical.toml`, senza la quale non compare nel menù del sito.
- Non toccare `.github/workflows/`, `overrides/` né il resto di `zensical.toml` se la richiesta non lo chiede.

## Prima di dire che hai finito

1. Compila il sito come fa la CI: `pip install zensical` e poi `zensical build --clean --strict`.
   Deve finire senza errori né avvisi (`--strict` fa fallire la build per un link rotto).
2. Rileggi il diff come un revisore: solo le righe che volevi cambiare, la build passa, i link sono relativi.
3. Nei riepiloghi di issue e pull request, di' cosa è cambiato e come l'hai verificato.

## Commit

Non committare e non pubblicare nulla se non te lo viene chiesto. Se te lo chiedono: messaggio breve in
italiano che dice cosa cambia.
