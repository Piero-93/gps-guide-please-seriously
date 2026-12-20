---
title: Lo stack *arr
description: Un media server che trova, scarica e organizza film e serie da solo
autori: [Piero-93]
difficolta: avanzato
tempo: 3 ore
ultima_verifica: 2026-12
---

!!! example "Guida d'esempio"
    Il testo di questa pagina è finto: serve solo a mostrare com'è fatta una guida.

## Cosa otterrai

Un server che, quando aggiungi un film a una lista, lo cerca, lo scarica, lo rinomina e lo mette in
libreria. Lo guardi da Jellyfin sul televisore o sul telefono.

## Cosa ti serve

- Un computer sempre acceso, anche vecchio, o un NAS.
- Docker installato.
- Un disco con abbastanza spazio per i film.

## I passi

1. Crea la cartella per i dati.
2. Scrivi il file `compose.yaml`:

    ```yaml
    services:
      jellyfin:
        image: jellyfin/jellyfin
        ports:
          - 8096:8096
    ```

3. Avvia tutto:

    ```
    docker compose up -d
    ```

4. Apri <http://localhost:8096> e segui la procedura guidata.

!!! danger "Attenzione"
    Non aprire queste porte su Internet dal router: chiunque potrebbe entrare.

## Verifica che funzioni

Aggiungi un film alla lista: dopo qualche minuto deve comparire in Jellyfin.

## Se qualcosa va storto

### La pagina non si apre

Controlla che il container sia avviato con `docker ps`.

## Per approfondire

- [Documentazione di Jellyfin](https://jellyfin.org/docs/)
- [Wiki dei Servarr](https://wiki.servarr.com/)
