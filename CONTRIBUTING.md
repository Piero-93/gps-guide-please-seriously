# Contribuire

Grazie di voler dare una mano. Qui trovi come proporre, correggere e scrivere una guida.

## Proporre una guida o segnalare un errore

Apri una [issue](https://github.com/Piero-93/gps-guide-please-seriously/issues): basta il titolo e due righe
su cosa vorresti leggere o su cosa non torna. Non serve sapere niente di git.

## Correggere una guida

Sul sito, in alto a destra in ogni pagina, c'è il pulsante «Modifica questa pagina». Ti porta all'editor di
GitHub: fai la correzione, scrivi in una riga cosa hai cambiato e conferma. GitHub crea da solo la tua copia
del repository e la pull request.

## Scrivere una guida nuova

Ogni guida ha la sua cartella dentro la categoria giusta, con le immagini accanto:

```
docs/
  giochi/
    batocera-pc-vecchi/
      index.md
      img/
        menu-principale.png
```

Il nome della cartella diventa l'indirizzo della pagina: minuscole, parole separate da trattini, senza
accenti. Se nessuna categoria va bene, creane una e proponila nella pull request.

### L'intestazione

In cima a `index.md` va un'intestazione fra due righe `---`. Il sito la usa per il titolo e per il riquadro
con autori, difficoltà e tempo:

```yaml
---
title: Batocera su un PC vecchio
description: Rendere fluido Batocera su un PC debole spegnendo gli effetti grafici
autori: [Steve2811]
difficolta: principiante
tempo: 30 minuti
ultima_verifica: 2026-12
---
```

- `autori`: i nomi utente GitHub, separati da virgole.
- `difficolta`: `principiante`, `intermedio` o `avanzato`.
- `ultima_verifica`: anno e mese dell'ultima volta che qualcuno ha seguito la guida e ha funzionato. Il
  software cambia, e chi legge deve sapere quanto fidarsi.

Il titolo lo mette il sito: nel testo non serve la riga `# Titolo`.

### Le sezioni

Sempre queste, in quest'ordine. Se una non serve, la togli:

1. **Cosa otterrai**: una o due righe, meglio con uno screenshot del risultato.
2. **Cosa ti serve**: computer, programmi, account, e le guide da fare prima.
3. **I passi**, numerati.
4. **Verifica che funzioni**.
5. **Se qualcosa va storto**: i problemi più comuni, ognuno con il suo titolo.
6. **Per approfondire**: link alla documentazione ufficiale.

### Come scrivere

Immagina che a leggerti sia un amico bravo con il telefono ma che non ha mai aperto un terminale.

- Un'azione per ogni passo. «Apri le impostazioni e cambia la lingua» sono due passi.
- I nomi di pulsanti e menu in grassetto, come compaiono sullo schermo: **Impostazioni → Rete**.
- I comandi sempre in un blocco a sé, mai in mezzo a una frase: così si copiano con un clic.
- Ogni termine tecnico si spiega la prima volta, o si aggiunge al glossario (`docs/glossario.md`).
- Uno screenshot vale più di un paragrafo, soprattutto dove si deve cliccare.
- Le operazioni pericolose (formattare un disco, aprire una porta del router) vanno in un riquadro di
  avviso:

  ```
  !!! danger "Attenzione"
      Questo cancella tutto quello che c'è sul disco.
  ```

- Quando i passi cambiano da sistema a sistema, usa le schede:

  ```
  === "Windows"
      ...
  === "Linux"
      ...
  ```

- Gli accenti si scrivono con le lettere accentate: «perché», non «perche'».

Le guide sono solo in italiano.

### Vedere il risultato

Prima di aprire la pull request guarda come viene la pagina: i comandi sono nel [README](README.md#testare-questo-sito-sul-tuo-pc).

## Le pull request

Chiunque può aprire issue e pull request. Le approvano e le uniscono i manutentori, anche le proprie: non
serve l'approvazione di un'altra persona, ma il sito deve compilare senza errori (lo controlla GitHub da
solo). Per una guida nuova, però, è buona abitudine che almeno un altro la legga prima.

## Licenza

Le guide sono sotto [CC BY-SA 4.0](LICENSE). Contribuendo accetti che il tuo testo sia pubblicato con questa
licenza.
