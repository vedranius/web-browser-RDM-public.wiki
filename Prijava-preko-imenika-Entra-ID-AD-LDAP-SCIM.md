*Administracija* · [English](Directory-sign-in-Entra-ID-AD-LDAP-SCIM) · **Samo administratori**

> Neka se ljudi prijavljuju s Microsoft Entra ID, Okta, Google ili bilo kojim OpenID Connect pružateljem, ili LDAP/Active Directoryjem, i dodjeljujte račune preko SCIM-a.

![Snimka zaslona: Prijava preko imenika (Entra ID, AD, LDAP, SCIM)](images/hr-directory-sign-in.jpg)

**Administracija → Prijava preko imenika**.

## OpenID Connect (Entra ID, ADFS, Okta, Keycloak, Google)
1. **Dodajte pružatelja** i odaberite vrstu; uređivač kaže gdje tamo napraviti klijenta.
2. Registrirajte prikazanu **adresu za preusmjeravanje** (`https://<WRM>/api/auth/oidc/callback`).
3. Upišite issuer, client ID i tajnu; **Testiraj vezu** provjerava svaki korak.
4. **Pravila** povezuju claim (`roles`, `groups`, `hd`…) s WRM ulogom i timovima. Bez pravila se mogu prijaviti samo povezani računi.

### Potvrda osjetljivih radnji
Prije osjetljive radnje (npr. prikaza spremljene lozinke) korisnik bez WRM lozinke ponovno se prijavljuje u imenik. WRM to prihvaća samo kad token kaže kad se korisnik prijavio: to je claim `auth_time`. *Probna prijava* pokazuje šalje li ga vaš pružatelj.

**Microsoft Entra ID šalje ga samo ako ga uključite:** u Entra admin centru otvorite **App registrations → vaša aplikacija → Token configuration → Add optional claim → ID → auth_time → Add**. Zatim ponovite *Probnu prijavu*.

Ako pružatelj ne može slati taj claim, za njega uključite **Prihvati potvrdu bez vremena prijave**. WRM tada ne može znati je li se korisnik ponovno prijavio, pa potvrditi može svatko tko sjedi za otvorenim preglednikom. Prekidač je uključen za pružatelje dodane prije WRM-a 14.54, da nitko ne ostane bez pristupa: uključite claim, provjerite ga pa isključite prekidač. **Administracija → Sigurnost** pokazuje što je još otvoreno.

## LDAP / Active Directory
**Dodaj imenik:** vrsta (Active Directory ili drugi LDAP), `ldaps://` server (ili `ldap://` sa StartTLS-om), servisni račun koji smije čitati korisnike i grupe, baza korisnika i grupa te pravila od grupa do uloga. Kad je zadana baza grupa, broje se samo grupe ispod nje; u Active Directoryju broji se i primarna grupa (*Domain Users*). *Testiraj* prijavljuje korisnika po vašem izboru. Postojeći račun može se povezati s imenikom (**Postavke → Sigurnost**); WRM to odbija kad bi pravila računu oduzela pristup ili ulogu administratora. `wrm -reset-password KORISNIK` na serveru uklanja povezanost, pa nova lozinka radi. Imenik koji ne odgovara ne broji se kao pogrešna lozinka: WRM to kaže i pita ostale imenike. Razlozi kao što je istekla lozinka prikazuju se samo onome tko je upisao ispravnu.

## SCIM
Entra ID ili Okta mogu automatski stvarati, mijenjati i onemogućavati WRM račune: **SCIM → Dodaj klijenta za provisioning**, odaberite pružatelja kod kojeg se ti ljudi prijavljuju, pa adresu i token dajte imeniku. Prva prijava kod tog pružatelja povezuje račun; kod drugoga je WRM odbija umjesto da napravi drugi račun. Kad prijeđete na drugog pružatelja, odaberite ga ovdje.

Korisnici iz imenika se ne mogu prijaviti lokalnom lozinkom osim ako to dopustite; break-glass administrator uvijek može.

---

**Pojmovi za pretragu:** sso, jedinstvena prijava, oidc, openid, entra, azure ad, active directory, ad, ldap, adfs, okta, keycloak, google workspace, scim, grupe, domena, dodjela računa, single sign-on, groups, domain, provisioning

Isti članak je i u WRM-u: **?** u gornjoj traci (ili **F1**) otvara Pomoć, gdje ga možete pretražiti i pitati AI pomoći.

← Prethodno: [Spremište ključeva i ključ za šifriranje](Spremi%C5%A1te-klju%C4%8Deva-i-klju%C4%8D-za-%C5%A1ifriranje) · [Početna](Po%C4%8Detna) · Sljedeće: [Povjerenje u uređaje (samo upravljani uređaji)](Povjerenje-u-ure%C4%91aje-samo-upravljani-ure%C4%91aji) →
