*Administracija* · [English](Users-roles-and-teams) · **Samo administratori**

> Napravite račune, dodijelite uloge, složite timove, tražite ponovnu provjeru za opasne radnje i čuvajte break-glass administratora.

![Snimka zaslona: Korisnici, uloge i timovi](images/hr-users-roles-teams.jpg)

**Postavke → 🛡 Administracija → Korisnici** (administratori).

## Računi
- **Novi korisnik:** ime, uloga, neobavezni e-mail (poveznica za aktivaciju kad je pošta postavljena) ili privremena lozinka koja se mora promijeniti pri prvoj prijavi.
- **⋯** na korisniku: promjena uloge, reset lozinke ili 2FA, odjava svugdje, otključavanje, onemogućavanje, brisanje (sa svime što korisnik posjeduje ili predano drugom računu). Reset lozinke ili 2FA završava i sve što korisnik ima otvoreno. Dok je račun onemogućen, njegova su dijeljenja pauzirana.
- Registracija je zatvorena nakon prvog računa, osim ako je ne otvorite (*Pravila*).

## Uloge
- **Administrator:** sve.
- **Operater:** funkcije koje pravila ograničavaju na operatere (npr. deployevi).
- **Korisnik:** vlastite veze i ono što je s njim podijeljeno.
- **Sigurnosni revizor:** čita revizijski zapis, sesije i izmjene datoteka; mijenja samo vlastiti račun (lozinka, 2FA, izgled), ne otvara veze i ne koristi funkcije.

## Timovi
**Timovi** grupiraju ljude; pravila mogu navesti `teams:<ime>`, a dijeljenja se mogu dati timu.

## Pravila
**Admin → Pravila** odlučuje tko smije koristiti koju funkciju (isključeno, administratori, operateri, timovi ili svi) i postavlja ograničenja. Pravilo nametnuto varijablom okruženja `WRM_<KLJUČ>` prikazuje se kao zaključano.

## Step-up i break-glass
Opasne radnje (pravila, uloge, tajne) ponovno traže lozinku i 2FA (*step-up*). **Break-glass** administrator se može prijaviti i tijekom lockdowna ili kad prijava preko imenika ne radi; čuvajte jednog s jakom lozinkom i 2FA.

---

**Pojmovi za pretragu:** korisnik, korisnici, račun, novi korisnik, uloga, administrator, admin, operater, revizor, tim, timovi, dozvola, pravilo, step-up, break-glass, onemogući, obriši, reset lozinke, reset 2fa, registracija, user, account, role, auditor, team, permission, policy, disable, delete, reset password, registration

Isti članak je i u WRM-u: **?** u gornjoj traci (ili **F1**) otvara Pomoć, gdje ga možete pretražiti i pitati AI pomoći.

← Prethodno: [Vaš račun i postavke](Va%C5%A1-ra%C4%8Dun-i-postavke) · [Početna](Po%C4%8Detna) · Sljedeće: [Razine sigurnosti i stanje](Razine-sigurnosti-i-stanje) →
