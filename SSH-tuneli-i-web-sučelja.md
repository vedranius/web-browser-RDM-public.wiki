*Pristup* · [English](SSH-tunnels-and-web-interfaces)

> Lokalno, udaljeno i SOCKS prosljeđivanje portova, panel Tuneli i veze na web sučelja iza servera.

![Snimka zaslona: SSH tuneli i web sučelja](images/hr-tunnels.jpg)

## Vrste tunela
- **Lokalni (-L):** port na WRM računalu vodi do `host:port` kako ga vidi server. Primjer: `127.0.0.1:2443 → 10.0.0.5:443` otvara web stranicu switcha iza servera.
- **SOCKS (-D):** proxy za vaš preglednik ili alate koji dolazi do svega do čega dolazi server.
- **Udaljeni (-R):** port na serveru vodi natrag do nečega do čega dolazi WRM (treba pravilo `tunnel_remote_forward`).

## Postavljanje i korištenje
1. **Uredi vezu → 🔀 SSH tuneli → Dodaj** (ili desni klik → *Dodaj tunel…*).
2. Pokrećite ih i zaustavljajte u **🔀 Tuneli** u gornjoj traci. Pokrenuti tuneli se sami ponovno spajaju.
3. **Otvori** otvara web tunel u novoj kartici preglednika; gumb za kopiranje kopira adresu.

**Pokretanje** određuje koliko dugo tunel radi: *Ručno* dok ga ne zaustavite ili se ne odjavite, *S terminalom* dok je otvoren terminal te veze, *Uvijek* od pokretanja WRM-a, i kad ste odjavljeni. *Čeka pristup* znači da veza, ili server do kojeg tunel vodi, traži just-in-time pristup: tunel se sam pokreće ubrzo nakon odobrenja (vidi *Just-in-time pristup*). Čeka i dok administratorsko pravilo za tunele ne dopušta tunele vašoj ulozi ili timovima; pokrenuti tuneli se tada zaustavljaju.

Adresa slušanja `127.0.0.1` (zadano) drži tunel na WRM računalu. Mrežna adresa (`0.0.0.0`, LAN IP) dopušta drugim računalima da ga koriste; postaviti je smiju samo administratori, osim ako pravilo `tunnel_bind_any` to dopušta. Ostavite port prazan da dobijete slobodan.

## Veze na web sučelja
Veza s protokolom **Web sučelje (HTTPS/HTTP)** dvoklikom otvara tu stranicu. S jump hostom WRM sam otvara privremeni tunel i zaustavlja ga nakon 30 minuta bez prometa.

Udaljeno prosljeđivanje (-R) isključeno je standardno (`tunnel_remote_forward`); administratori mogu uključiti.

---

**Pojmovi za pretragu:** tunel, prosljeđivanje portova, port forwarding, ssh -L, ssh -R, ssh -D, socks, lokalni, udaljeni, dinamički, web sučelje, https, idrac web, switch web, preglednik, tunnel, local, remote, dynamic, web interface, browser

Isti članak je i u WRM-u: **?** u gornjoj traci (ili **F1**) otvara Pomoć, gdje ga možete pretražiti i pitati AI pomoći.

← Prethodno: [Jump hostovi i proxyji](Jump-hostovi-i-proxyji) · [Početna](Po%C4%8Detna) · Sljedeće: [Dijeljenje i suradnja](Dijeljenje-i-suradnja) →
