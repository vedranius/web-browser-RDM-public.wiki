*Rad* · [English](Chains)

> Pratite cijeli radni sustav (servere, spremišta, krajnje točke i veze među njima) na jednom dijagramu uživo.

![Snimka zaslona: Lanci](images/hr-chains.jpg)

Lanac prati sustav umjesto pojedinačnih servera, npr. ingest → transkodiranje → spremište → CDN s primarnim i rezervnim putem.

## Izrada lanca
**⛓ Lanci → Novi lanac**, zatim:
- **Izradi s AI-jem:** opišite sustav riječima; AI pogleda vaše veze i spremišta i napravi nacrt lanca. Ništa se ne nadzire dok ne pregledate nacrt na dijagramu i ne napravite ga.
- **Korak po korak:** odaberite čvorove (vaše SSH veze, spremišta, vanjske krajnje točke), dodajte provjere iz kataloga (proces, port, HTTP, starost datoteke, disk, uzorak u logu…), povežite ih i opišite **stanja** (npr. *radi na rezervi*) s uvjetima.
- Tu su i **predlošci** i napredni JSON uređivač.

## Korištenje
Dijagram prikazuje svaki čvor i vezu u boji s vremenom zadnje provjere. Kliknite čvor za njegove provjere i povijest; *Testiraj sada* jednom pokreće sve provjere. Obavijesti vam mogu javiti kad lanac promijeni stanje.

## AI na lancu
Iz prozora lanca pitajte AI da objasni stanje ili predloži promjenu; vraća nacrt koji sami primijenite.

Kad asistent testira lanac, provjere koje ste već spremili pokreću se odmah. Nova provjera koja se spaja na neku adresu prvo pita vas; u sesijama samo za čitanje i za AI aplikacije se odbija, pa je testirajte ovdje u prozoru Lanci. Konfiguracijske datoteke u kojima mogu biti tajne ne čitaju se za asistenta. Ako spremljeni lanac provjerava vrijednost u takvoj datoteci, asistent vidi rezultat, ali ne i vrijednost; kad promijeni očekivanu vrijednost, skriven je i rezultat.

---

**Pojmovi za pretragu:** lanac, lanci, dijagram, tok, pipeline, ingest, cdn, primarni, rezervni, scenarij, stanje, provjera, ovisnost, topologija, izradi s ai, chain, flow, backup, state, check, dependency, topology

Isti članak je i u WRM-u: **?** u gornjoj traci (ili **F1**) otvara Pomoć, gdje ga možete pretražiti i pitati AI pomoći.

← Prethodno: [Logovi](Logovi) · [Početna](Po%C4%8Detna) · Sljedeće: [Git radni prostor](Git-radni-prostor) →
