[English](Home)

**WRM PRO (Web Remote Manager)** je upravitelj udaljenim serverima koji radi u bilo kojem web pregledniku: SSH terminali, SFTP/FTP datoteke, RDP/VNC radne površine, tuneli, ključevi i vjerodajnice, nadzor, logovi, Git deploy, dijeljenje, AI asistent i još puno toga, u jednoj Go binarnoj datoteci.

**Trenutna verzija: v14.63.4** · [Download](https://github.com/vedranius/web-browser-RDM-public/releases/latest) · [Changelog](https://github.com/vedranius/web-browser-RDM-public/blob/main/CHANGELOG.md)

![Glavni zaslon s izmišljenim demo serverima](images/hr-main.jpg)

Pretraga: upišite pojam u okvir **Search wiki** na vrhu stranice (pretražuje sve stranice) ili otvorite [Indeks pojmova](Indeks-pojmova).

[Brzi početak (engleski)](Quick-start) · [Novosti (engleski)](Whats-new) · [Usporedba (engleski)](How-WRM-compares)

## Teme

### Osnove

| | |
|---|---|
| [Prvi koraci](Prvi-koraci) | Što je WRM PRO, kako je zaslon složen i prvih pet minuta. |
| [Veze i mape](Veze-i-mape) | Dodajte, uredite, organizirajte, premjestite i pretražite servere; protokoli, oznake i bilješke. |
| [Uvoz i izvoz](Uvoz-i-izvoz) | Uvezite veze iz mRemoteNG-a, PuTTY-ja, OpenSSH-a, CSV/Excela, NetBoxa ili drugog WRM-a. |
| [SSH terminal, snippeti i broadcast](SSH-terminal-snippeti-i-broadcast) | Rad u terminalima; pretraga, ponovno spajanje, snippeti, pokretanje pri spajanju, zabilješke mapa i tipkanje u više servera. |
| [Datoteke, uređivač i prijenosi](Datoteke-ure%C4%91iva%C4%8D-i-prijenosi) | SFTP/FTP upravitelj datoteka, pretraga u datotekama, uređivač teksta s AI-jem, pregledi i kopiranje sa servera na server. |
| [Udaljena radna površina, konzole i BMC](Udaljena-radna-povr%C5%A1ina-konzole-i-BMC) | RDP, VNC i Telnet u pregledniku, upravljanje izvan pojasa (iDRAC, iLO, IPMI) i serijske konzole. |
| [Centar aktivnosti](Centar-aktivnosti) | Jedno mjesto za pozadinske poslove koji rade, neuspjele i nedavne: AI sesije, odobrenja, Git provjere i prijenosi datoteka. |
| [Prozori, paneli, sesije i Workboard](Prozori-paneli-sesije-i-Workboard) | Rasporedite prozore i panele, spremite radne prostore kao sesije, koristite panel Međuspremnik i Workboard dodatke. |
| [Početna i kontrolna lista postavljanja](Po%C4%8Detna-i-kontrolna-lista-postavljanja) | Dnevni pregled: stanje poslužitelja, odobrenja na čekanju, poslovi u tijeku, sigurnosno stanje, pričvršćene veze, brze radnje i kontrolna lista postavljanja. |
| [Jednostavan i napredan način sučelja](Jednostavan-i-napredan-na%C4%8Din-su%C4%8Delja) | Jednostavno zadržava svakodnevni rad i skriva napredne kartice, rijetke postavke i sirove filtre revizije; Napredno prikazuje sve. Po korisniku, uz neobavezno zaključavanje od administratora. |

### Pristup

| | |
|---|---|
| [SSH ključevi, vjerodajnice i Bitwarden](SSH-klju%C4%8Devi-vjerodajnice-i-Bitwarden) | Generirajte i rasporedite SSH ključeve, dijelite prijave bez otkrivanja, rotirajte lozinke, koristite certifikate i Bitwarden. |
| [Just-in-time pristup (zahtjevi i odobrenja)](Just-in-time-pristup-zahtjevi-i-odobrenja) | Zatraži vremenski ograničen pristup zaštićenim vezama, odobri, skrati ili odbij zahtjeve, prekini pristup drugih, break-glass upotreba. |
| [Jump hostovi i proxyji](Jump-hostovi-i-proxyji) | Dođite do servera iza bastiona (kao ssh -J) ili kroz SOCKS/HTTP proxy, i kao zadano za mapu. |
| [SSH tuneli i web sučelja](SSH-tuneli-i-web-su%C4%8Delja) | Lokalno, udaljeno i SOCKS prosljeđivanje portova, panel Tuneli i veze na web sučelja iza servera. |
| [Dijeljenje i suradnja](Dijeljenje-i-suradnja) | Dijelite veze ili mape s ulogama i poveznicama, radite zajedno u sobi uživo s chatom, glasom i dijeljenim terminalima. |

### Access

| | |
|---|---|
| [SSH certifikacijsko tijelo (WRM CA)](SSH-certifikacijsko-tijelo-WRM-CA) 🛡 | Potpisuj kratkotrajne SSH korisničke certifikate u memoriji, rotiraj CA ključ, daj pouzdane ključeve i KRL serverima te instaliraj CA pomoćnikom. |

### Rad

| | |
|---|---|
| [Nadzor i stanje servera](Nadzor-i-stanje-servera) | Stanje radi/ne radi uživo, prozor Nadzor (servisi, funkcionalnost, metrike) i upozorenja kad se nešto pokvari. |
| [Logovi](Logovi) | Pronađite svaki log na serveru, pregledajte ga i pratite, pretražite više logova odjednom i pitajte AI asistenta za logove. |
| [Lanci](Lanci) | Pratite cijeli radni sustav (servere, spremišta, krajnje točke i veze među njima) na jednom dijagramu uživo. |
| [Git radni prostor](Git-radni-prostor) | Vidite koja verzija kojeg servisa radi gdje, usporedite servere s GitLabom/GitHubom/Giteom, ažurirajte, deployajte i sigurno vratite. |
| [Medium deployevi](Medium-deployevi) | Deployajte projekte opisane u deploy-configu (serveri, okruženja, projekti) WRM-ovim ugrađenim mehanizmom. |
| [Spremišta (S3)](Spremi%C5%A1ta-S3) | Pregledavajte S3-kompatibilne buckete pokraj servera, s podacima o cijeni zahtjeva po pružatelju. |
| [Mrežni alati](Mre%C5%BEni-alati) | Provjera porta, ping, traceroute, DNS, HTTP/TLS provjere i više, s WRM-a ili s bilo kojeg vašeg servera. |

### Operations

| | |
|---|---|
| [Pouzdanost isporuke](Pouzdanost-isporuke) | Pregled na jednom ekranu što radi gdje, koja su okruženja ažurna, trebaju pregled ili su zaključana, i sažetak rizika prije svake isporuke. |

### AI

| | |
|---|---|
| [Postavi AI (kratki put)](Postavi-AI-kratki-put) | Jedna stranica koja uključuje AI, dodaje AI servis (Claude, ChatGPT, Gemini, lokalni modeli…) i spaja AI aplikacije. |
| [AI asistent na serverima](AI-asistent-na-serverima) | Pitajte o serveru običnim jezikom; asistent čita kroz WRM-ove alate i pita prije svake promjene. |
| [AI i MCP na Windows serverima (WinRM)](AI-i-MCP-na-Windows-serverima-WinRM) | Neka AI asistent i tvoje AI veze rade na Windows serverima preko PowerShell remotinga, uz postojeće RDP veze. |
| [AI aplikacije preko MCP-a](AI-aplikacije-preko-MCP-a) | Neka Claude, ChatGPT, Claude Code, Codex, Cursor i druge MCP aplikacije rade na vašim serverima kroz WRM, uz vaše odobrenje. |
| [AI profili i odobrenja](AI-profili-i-odobrenja) | Svakom korisniku dodijelite jedan AI profil (AI promatrač, AI rookie, AI operater, AI god) umjesto upisivanja opsega i načina rada i pogledajte gdje se daje koje odobrenje. |
| [Korištenje Pomoći i AI pomoći](Kori%C5%A1tenje-Pomo%C4%87i-i-AI-pomo%C4%87i) | Pretražite pomoć, odaberite bilo koji dio zaslona da pitate o njemu i neka vam AI pomoć objasni ili napravi. |

### Prilagodba

| | |
|---|---|
| [Dodaci](Dodaci) | Proširite WRM dodacima (paneli, teme, kod na serveru), instalirajte s popisa zajednice ili izradite svoj s AI-jem. |
| [Izgled, teme i jezik](Izgled-teme-i-jezik) | Teme, vlastite boje, fontovi, veličina sučelja, razmaci, pomagala za raspoznavanje boja i jezik. |
| [Passkeyevi (otisak prsta, lice, sigurnosni ključ)](Passkeyevi-otisak-prsta-lice-sigurnosni-klju%C4%8D) | Prijava, otključavanje zaslona i potvrda radnji uz Windows Hello, Touch ID, Face ID, mobitel ili sigurnosni ključ. |
| [Zaključavanje zaslona](Zaklju%C4%8Davanje-zaslona) | Zaključajte WRM odmah ili automatski dok terminali, prijenosi i AI rade dalje. |
| [Obavijesti](Obavijesti) | Poruke u aplikaciji i upozorenja e-mailom, chatom, pushom ili webhookom te kako ih držati urednima. |
| [Vaš račun i postavke](Va%C5%A1-ra%C4%8Dun-i-postavke) | Lozinka, prijava u dva koraka, prijavljeni uređaji, kartice Postavki i instalacija WRM-a kao aplikacije. |
| [Mobiteli i tableti](Mobiteli-i-tableti) | Koristite WRM na mobitelu ili tabletu; ladice, geste dodirom i instalacija na početni zaslon. |

### Personalise

| | |
|---|---|
| [Zdravlje, pouzdanost i dozvole dodataka](Zdravlje-pouzdanost-i-dozvole-dodataka) | Vidi odakle je dodatak instaliran, što njegove mogućnosti znače običnim jezikom, što smije raditi i jesu li njegove pozadinske provjere zdrave. |

### Administracija

| | |
|---|---|
| [Korisnici, uloge i timovi](Korisnici-uloge-i-timovi) 🛡 | Napravite račune, dodijelite uloge, složite timove, tražite ponovnu provjeru za opasne radnje i čuvajte break-glass administratora. |
| [Razine sigurnosti i stanje](Razine-sigurnosti-i-stanje) 🛡 | Odaberite sigurnost Home, Business ili Enterprise, pogledajte odstupanja i jednim klikom popravite slabe postavke. |
| [Spremište ključeva i ključ za šifriranje](Spremi%C5%A1te-klju%C4%8Deva-i-klju%C4%8D-za-%C5%A1ifriranje) 🛡 | Drži ključ za spremljene lozinke u HashiCorp Vaultu, Azure Key Vaultu ili AWS KMS-u umjesto na serveru i zamijeni ga jednom naredbom. |
| [Prijava preko imenika (Entra ID, AD, LDAP, SCIM)](Prijava-preko-imenika-Entra-ID-AD-LDAP-SCIM) 🛡 | Neka se ljudi prijavljuju s Microsoft Entra ID, Okta, Google ili bilo kojim OpenID Connect pružateljem, ili LDAP/Active Directoryjem, i dodjeljujte račune preko SCIM-a. |
| [Povjerenje u uređaje (samo upravljani uređaji)](Povjerenje-u-ure%C4%91aje-samo-upravljani-ure%C4%91aji) 🛡 | Neka se u WRM prijavljuju samo upravljani, usklađeni uređaji, preko uvjetnog pristupa (Conditional Access) i konteksta autentifikacije u Microsoft Entri ili preko zero-trust proxyja s pravilima o stanju uređaja. |
| [Revizijski zapis, snimke, SIEM i lockdown](Revizijski-zapis-snimke-SIEM-i-lockdown) 🛡 | Tko je što i kada napravio, snimke sesija, izmjene datoteka, izvoz u SIEM, sigurnosna upozorenja i hitni lockdown. |
| [Izvještaji za audit i incidente](Izvje%C5%A1taji-za-audit-i-incidente) 🛡 | Tko može otvoriti koji poslužitelj, što je korisnik radio i što se događalo na odabranim poslužiteljima, za ispis ili CSV. |
| [Ažuriranja, sigurnosne kopije i instalacija](A%C5%BEuriranja-sigurnosne-kopije-i-instalacija) 🛡 | Potpisana ažuriranja jednim klikom, što spremati u sigurnosnu kopiju, WRM kao servis, u Dockeru i iza reverse proxyja. |
| [Zaštićeni backupovi i vraćanje](Za%C5%A1ti%C4%87eni-backupovi-i-vra%C4%87anje) 🛡 | Šifrirane kopije WRM baze koje preuzeti poslužitelj ne može ni pročitati ni obrisati, i kako ih vratiti. |
| [Nakon incidenta](Nakon-incidenta) 🛡 | Što napraviti kad je možda kompromitiran račun ili cijeli WRM poslužitelj, popis za rotaciju svih spremljenih tajni i pričuvni poslužitelj. |
| [Spremište datoteka za snimke i addone](Spremi%C5%A1te-datoteka-za-snimke-i-addone) 🛡 | Kako snimke sesija i datoteke addona držati šifrirane u S3 storageu umjesto na WRM poslužitelju, premjestiti ih onamo i natrag te što napraviti kad nešto ne radi. |
| [WRM na bazi PostgreSQL](WRM-na-bazi-PostgreSQL) 🛡 | Kako podatke WRM-a držati u bazi PostgreSQL umjesto u SQLite datoteci, premjestiti postojeću instalaciju onamo i natrag te što se mijenja kod backupa. |
| [Više WRM poslužitelja](Vi%C5%A1e-WRM-poslu%C5%BEitelja) 🛡 | WRM na dva ili više poslužitelja (čvorova) iza load balancera, da ljudi mogu nastaviti raditi kad jedan od njih stane, i što pokazuje kartica Čvorovi. |

### Pomoć

| | |
|---|---|
| [Rješavanje problema](Rje%C5%A1avanje-problema) | Što napraviti kad veza, radna površina, AI, uvoz ili sam WRM ne radi. |

### Na mobitelu

![Na mobitelu](images/hr-phone.jpg "390 px")
