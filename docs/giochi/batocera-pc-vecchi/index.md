---
title: Batocera su un PC vecchio
description: Rendere fluido Batocera su un PC debole spegnendo gli effetti grafici che lo rallentano
autori: [Steve2811]
difficolta: principiante
tempo: 30 minuti
ultima_verifica: 2026-12
---

Serve a rendere fluido Batocera su un PC debole, spegnendo gli effetti grafici che lo rallentano. Provata con Batocera 44 su un portatile con 1 core da 1,4 GHz e 2 GB di RAM: Metal Slug X (Neo Geo) è passato da lentissimo a fluido.

**Per la velocità basta la sezione 1.** Il resto serve per mettere i tuoi giochi e sistemare i dettagli.

**Cosa serve:** Batocera già installato, tastiera e cavo di rete.

**Come muoverti:** barra spaziatrice (`Start` sul controller) apre il menu principale, dove sono tutte le voci. Frecce per spostarti, `Invio` conferma, `Esc` torna indietro. Se non trovi una voce dove indicato, cercala nei menu vicini.

(*) = non sappiamo se aiuti.

## 1. Performance

- GAME SETTINGS → SHADER SET = **NONE** - filtro effetto vecchia TV, **faceva scattare i giochi**
- GAME SETTINGS → DECORATIONS → DECORATION SET = **NONE** - cornici attorno al gioco, **facevano scattare i giochi**
- GAME SETTINGS → SMOOTH GAMES = **OFF** - sfuma i pixel (*)
- USER INTERFACE SETTINGS → GAME LAUNCH TRANSITION e LIST TRANSITION = **INSTANT** - niente animazioni
- UPDATES & DOWNLOADS → THEMES → installa **Minimal**, poi USER INTERFACE SETTINGS → THEME SET = **Minimal** - il tema originale scattava
- SYSTEM SETTINGS → BOOT SPLASH = **OFF** - video di avvio, **scattava**
- Risoluzione: lasciala automatica, Batocera 44 sceglie da solo 1080p se lo schermo lo offre a 60 Hz. Solo se resta a 4K e scatta, imposta **maximum 1920x1080** (*)

Riavvia e prova un gioco pesante, per esempio Metal Slug X.

## 2. Giochi

**Prima togli i giochi predefiniti**

Da Windows apri il terminale: `ssh root@batocera.local`, password predefinita di Batocera. Poi incolla:

```
cd /usr/share/batocera/datainit/roms && find . -type f ! -name _info.txt ! -name .keep ! -path "./iortcw/*" | while read -r f; do rm -f "/userdata/roms/$f"; done
```

Cancella da `/userdata/roms` tutti i file, di ogni formato, che hanno lo stesso nome di quelli in `/usr/share/batocera/datainit/roms`, perché lì Batocera tiene la copia dei suoi giochi.
I tuoi giochi restano, perché in quella copia non ci sono.

**Poi copia i tuoi file**

Da Windows apri `\\BATOCERA\share` (utente `root`, stessa password):

- giochi in `roms/<console>`
- BIOS in `bios`
- musiche in `music` (sostituiscono quelle originali, ordine casuale)

MAME: con zip di versioni vecchie alcuni giochi non si aprono. Dovrebbero servire zip **2003-Plus** recenti

## 3. Facoltativo

- **Volume:** SOUND SETTINGS → SYSTEM VOLUME = **30%**
- **Salvaschermo:** SCREENSAVER SETTINGS → SCREENSAVER TYPE = **DIM** - scurisce lo schermo
- **WiFi:** NETWORK SETTINGS → ENABLE WI-FI, scegli rete e password. Se rifiuta la password giusta (capita con schede vecchie), usa la **correzione WiFi** in fondo alla guida.

## Tasti nei giochi

Gettone `5` · esci dal gioco `Shift`+`Esc`

## Emergenza: schermo nero o sbagliato

**Se vedi il menu, ma su un altro schermo:** SYSTEM SETTINGS → VIDEO OUTPUT, scegli la tua uscita (es. HDMI-1) e riavvia.

**Se non vedi niente:** accendi il monitor prima del PC. Se resta nero, collega il cavo di rete e, da Windows, `ssh root@batocera.local`. Poi:

```
export DISPLAY=:0.0 XAUTHORITY=/var/lib/.Xauthority
batocera-resolution listOutputs
```

- `export`: permette al terminale di parlare con lo schermo
- `batocera-resolution listOutputs`: elenca le uscite video

Esempi: `LVDS-1` = schermo del portatile, `HDMI-1` = monitor. Metti la tua al posto di `HDMI-1`:

```
sed -i 's/^es\.resolution/#&/' /userdata/system/batocera.conf
batocera-settings-set global.videooutput HDMI-1
batocera-settings-set global.videooutput2 none
reboot
```

- `sed`: disattiva un eventuale limite di risoluzione
- `videooutput`: sceglie lo schermo da usare
- `videooutput2 none`: spegne il secondo schermo
- `reboot`: riavvia

## Correzione WiFi

Collega il cavo di rete e, da Windows, `ssh root@batocera.local`. Poi incolla tutto il blocco:

??? note "Il blocco da incollare (clicca per aprirlo)"

    ```
    mkdir -p /userdata/system/services
    cat > /userdata/system/services/wifi_wpa2_compat <<'FINE'
    #!/bin/bash
    # WiFi compatibility for cards without PMF (e.g. Intel WiFi Link 5100).
    # On WPA2/WPA3 mixed routers wpa_supplicant picks WPA3 and the router refuses
    # the card (code 31). sae_check_mfp=1 makes it use WPA2 when PMF is missing.
    # Also reconnects to the networks in batocera.conf when there is no connection.
    # No personal data in this file.

    PIDFILE=/var/run/wifi_wpa2_compat.pid
    LOG=/var/log/wifi_wpa2_compat.log
    CONF=/userdata/system/batocera.conf
    WPA=fi.w1.wpa_supplicant1
    PROPS=org.freedesktop.DBus.Properties

    log() { echo "$(date '+%F %T') $*" >> "$LOG"; }

    dbus() { timeout 10 dbus-send --system --print-reply --dest=$WPA "$@" 2>/dev/null; }

    # The setting is lost whenever the interface is recreated: check every time
    apply_setting() {
        local i
        pidof wpa_supplicant >/dev/null || return
        for i in $(dbus /fi/w1/wpa_supplicant1 $PROPS.Get string:$WPA string:Interfaces |
                   grep -o '/fi/w1/wpa_supplicant1/Interfaces/[0-9]*'); do
            dbus "$i" $PROPS.Get string:$WPA.Interface string:SaeCheckMfp | grep -q '"1"' && continue
            dbus "$i" $PROPS.Set string:$WPA.Interface string:SaeCheckMfp variant:string:1 >/dev/null &&
                log "setting applied on $i"
        done
    }

    has_ip() { ip -4 -o addr show scope global | grep -v 'inet 169\.254\.' | grep -q inet; }

    reconnect() {
        local key ssid
        [ "$(batocera-settings-get wifi.enabled)" = "1" ] || return
        for key in $(grep -oE '^wifi[0-9]*\.ssid=' "$CONF" | tr -d '='); do
            ssid="$(batocera-settings-get "$key")"
            [ -n "$ssid" ] || continue
            if timeout 40 batocera-wifi connect "$ssid"; then
                log "connected ($key)"
                return
            fi
            log "connection failed ($key)"
        done
    }

    run() {
        local down=0
        log "started"
        while true; do
            apply_setting
            if has_ip; then
                down=0
            else
                # give connman about 10 s to connect by itself
                down=$((down + 1))
                [ "$down" -ge 3 ] && { reconnect; down=0; }
            fi
            sleep 5
        done
    }

    running() { [ -f "$PIDFILE" ] && kill -0 "$(cat "$PIDFILE")" 2>/dev/null; }

    case "$1" in
        start)
            running && exit 0
            setsid bash "$0" run </dev/null >/dev/null 2>&1 &
            echo $! > "$PIDFILE"
            ;;
        run) echo $$ > "$PIDFILE"; run ;;
        stop) running && kill "$(cat "$PIDFILE")"; rm -f "$PIDFILE" ;;
        status) running && echo "running" || echo "stopped" ;;
        *) echo "usage: $0 {start|stop|status}" ;;
    esac
    FINE
    batocera-services enable wifi_wpa2_compat
    reboot
    ```

Crea in `/userdata/system/services` un servizio che parte a ogni avvio e fa usare WPA2 alle schede che non reggono WPA3, perché alcuni router WPA2/WPA3 altrimenti le rifiutano.
Se la connessione cade, si ricollega da solo alla rete scelta nel menu.
