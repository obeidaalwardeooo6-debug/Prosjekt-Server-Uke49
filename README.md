# Prosjekt Server – Uke 49

**Fag:** IT – Serverdrift og infrastruktur  
**Bedrift:** FjordTek AS (fiktiv bedrift)  
**Prosjektperiode:** Uke 49, 2026  
**Tema:** Nettverk, Windows Server, Active Directory, DNS, filtilgang, Group Policy, sikkerhet og feilsøking  
**Formål:** Bygge og teste et fungerende servermiljø som forberedelse til prøveeksamen i uke 50.

---

## Innhold

1. [Innledning og mål](#1-innledning-og-mål)
2. [Sjekkpunkt 0 – Planlegging og nettverk](#2-sjekkpunkt-0--planlegging-og-nettverk)
3. [Sjekkpunkt 1 – SERVER01, AD DS, DNS og CLIENT01](#3-sjekkpunkt-1--server01-ad-ds-dns-og-client01)
4. [Sjekkpunkt 2 – OU-er, brukere og grupper](#4-sjekkpunkt-2--ou-er-brukere-og-grupper)
5. [Sjekkpunkt 3 – AGDLP og filrettigheter](#5-sjekkpunkt-3--agdlp-og-filrettigheter)
6. [Sjekkpunkt 4 – Group Policy og kontosikkerhet](#6-sjekkpunkt-4--group-policy-og-kontosikkerhet)
7. [Sjekkpunkt 5 – Logging, sikkerhet og feilsøking](#7-sjekkpunkt-5--logging-sikkerhet-og-feilsøking)
8. [Sjekkpunkt 6 – Kontrollert omstart og helsesjekk](#8-sjekkpunkt-6--kontrollert-omstart-og-helsesjekk)
9. [Sjekkpunkt 7 – Sluttkontroll](#9-sjekkpunkt-7--sluttkontroll)
10. [Kommandooversikt](#10-kommandooversikt)
11. [Refleksjon og forbedringsmuligheter](#11-refleksjon-og-forbedringsmuligheter)

## 1. Innledning og mål

Jeg har bygget et Windows Server-miljø for den fiktive bedriften **FjordTek AS**. Bedriften har to avdelinger: **Administrasjon** og **Support**. Ansatte skal kunne bruke domenekontoer og få tilgang til filene de trenger. De skal ikke automatisk få tilgang til andre avdelingers filer.

Målet var å forstå hvordan flere tjenester fungerer sammen i en IT-infrastruktur. Derfor installerte jeg ikke bare Windows Server. Jeg konfigurerte også nettverk, Active Directory, DNS, brukere, grupper, fildeling, NTFS og Group Policy. Til slutt gjennomførte jeg sikkerhetskontroller, en kontrollert feil og en helsesjekk etter omstart.

Under hele prosjektet brukte jeg denne arbeidsmåten:

1. **Planlegge:** Hva trenger bedriften, og hvordan skal miljøet bygges?
2. **Konfigurere:** Opprette eller endre én del av systemet om gangen.
3. **Kontrollere:** Bruke PowerShell, administrasjonsverktøy og praktiske klienttester.
4. **Dokumentere:** Skrive hva jeg gjorde, hvorfor jeg gjorde det og hva resultatet viste.
5. **Feilsøke:** Undersøke årsaken når resultatet ikke er som forventet.

Dette er et **isolert læringsmiljø**. Det er ikke en ferdig løsning for produksjonsbruk. Bildene under hvert avsnitt er hentet fra min egen gjennomføring og viser både riktige resultater og feil jeg undersøkte.

## 2. Sjekkpunkt 0 – Planlegging og nettverk

### 2.1 Hvorfor jeg opprettet et nytt miljø

Jeg hadde virtuelle maskiner fra tidligere øvinger. Jeg ønsket ikke å endre eller slette dem. Derfor laget jeg et eget nettverk og nye virtuelle maskiner for uke 49.

Jeg brukte **VMware Workstation Pro** og åpnet **Virtual Network Editor**. Jeg undersøkte de eksisterende nettverkene og opprettet **VMnet2**.

### 2.2 Nettverksplan

| Innstilling | Valg |
|---|---|
| Virtuelt nettverk | `VMnet2` |
| Nettverkstype | `Host-only` |
| Nettverksadresse | `192.168.149.0/24` |
| Subnettmaske | `255.255.255.0` |
| VMware DHCP | Deaktivert |
| Host virtual adapter | Aktivert |
| SERVER01 | `192.168.149.10` |
| CLIENT01 | `192.168.149.20` |
| DNS for CLIENT01 | `192.168.149.10` |
| Standard gateway | Ikke satt i dette isolerte labnettet |

**Hvorfor valgte jeg Host-only?** VM-ene kan kommunisere i det interne testnettet uten å bli blandet med andre laboratorier. Et vanlig Host-only-nettverk har ikke direkte tilgang til internett. Det var også grunnen til at Windows 11-installasjonen senere måtte fullføres uten internett.

**Hvorfor deaktiverte jeg DHCP?** Jeg ville gi SERVER01 og CLIENT01 faste IP-adresser. Det gjør det enklere å feilsøke og sikrer at klienten kjenner IP-adressen til DNS-serveren.

**Kontroll:** Virtual Network Editor viste VMnet2 som Host-only med riktig subnett og deaktivert VMware DHCP.

![Virtual Network Editor med VMnet2 og Host-only](docs/bilder/side-02-bilde-01.png)

*Figur 1 – VMnet2 er konfigurert som et separat Host-only-nettverk. Dette er grunnlaget for serveren og klienten.*

### 2.3 Plan for servere og tjenester

| Maskin | Rolle | Viktige oppgaver |
|---|---|---|
| SERVER01 | Domenekontroller og DNS-server | AD DS, DNS, brukere, grupper, fildeling og Group Policy |
| CLIENT01 | Domenetilknyttet klient | Pålogging, filtilgang og testing av GPO |

Jeg planla én forest og ett domene: **`fjordtek49.test`**. Dette var tilstrekkelig for en liten bedrift i et testmiljø.

**Resultat Sjekkpunkt 0:** Nettverket og adressene var planlagt, og VMnet2 ble opprettet og kontrollert.

## 3. Sjekkpunkt 1 – SERVER01, AD DS, DNS og CLIENT01

### 3.1 Opprettelse av SERVER01

Jeg opprettet den virtuelle maskinen **U49-SERVER01** i VMware. Jeg valgte Windows Server 2025 Standard Evaluation med **Desktop Experience**, slik at jeg kunne bruke både grafiske administrasjonsverktøy og PowerShell.

Jeg brukte en virtuell disk på omtrent 80 GB, NVMe og VMnet2 som nettverk. Etter installasjonen logget jeg inn og åpnet Server Manager.

**Hvorfor Desktop Experience?** Jeg var i en læringssituasjon og ønsket å se hvordan Server Manager, Active Directory Users and Computers og Group Policy Management fungerer. PowerShell ble brukt til å kontrollere konfigurasjonen.

![Server Manager etter Windows Server-installasjonen](docs/bilder/side-04-bilde-01.png)

*Figur 2 – Windows Server er installert, og Server Manager åpnes på SERVER01.*

### 3.2 Datamaskinnavn og fast IP-adresse

Jeg endret Windows-navnet til **SERVER01** og konfigurerte IPv4 manuelt:

```text
Datamaskinnavn: SERVER01
IPv4:            192.168.149.10
Subnettmaske:    255.255.255.0
Gateway:         Ingen
Labnettverk:     VMnet2 – Host-only
```

SERVER01 skal brukes som DNS-server for domenet. Under den tidlige konfigurasjonen brukte jeg serverens egen IPv4-adresse som DNS-adresse. Senere kontroller viste også lokale loopback-adresser som DNS-klientinnstillinger på serveren.

Jeg kontrollerte innstillingene med:

```powershell
hostname
ipconfig /all
Get-Date
```

`hostname` viste SERVER01, og `ipconfig /all` viste riktig statisk IPv4-adresse. Jeg kontrollerte også dato og klokkeslett, fordi riktig tid er viktig for domenepålogging og Kerberos.

![PowerShell med IP-konfigurasjon og dato](docs/bilder/side-04-bilde-02.png)

*Figur 3 – Kontroll av nettverksinnstillinger og tid på SERVER01 før konfigurasjon av domenet.*

### 3.3 Installasjon av AD DS og DNS

I **Server Manager → Add Roles and Features** installerte jeg:

- **Active Directory Domain Services (AD DS)** – brukes til å administrere identiteter og domenet.
- **DNS Server** – brukes til navneoppslag og til å finne domenekontrolleren.
- Nødvendige administrasjonsverktøy for Active Directory og Group Policy.

**Hvorfor begge rollene?** Active Directory er avhengig av DNS. En Windows-klient bruker DNS-poster for å finne en domenekontroller og tjenester i domenet.

![Installasjon av AD DS og DNS i Server Manager](docs/bilder/side-05-bilde-02.jpeg)

*Figur 4 – Installasjon av Active Directory Domain Services og DNS Server.*

### 3.4 Opprettelse av en ny forest

Etter rolleinstallasjonen valgte jeg **Promote this server to a domain controller**. Jeg valgte **Add a new forest** med domenenavnet:

```text
fjordtek49.test
```

Dette opprettet et nytt Active Directory-miljø som er adskilt fra de tidligere labprosjektene mine. Jeg brukte en egen DSRM-hemmelighet for gjenopprettingsmodus; slike passord skal ikke legges i prosjektet.

![Veiviseren for ny Active Directory-forest](docs/bilder/side-06-bilde-01.jpeg)

*Figur 5 – Konfigurasjon av en ny forest i AD DS-veiviseren.*

Før installasjonen kjørte veiviseren en kontroll av forutsetningene. Den viste **All prerequisite checks passed successfully**. Jeg fikk også en DNS Delegation-advarsel. I dette isolerte labnettet var det ingen overordnet DNS-sone der en delegasjon kunne opprettes.

![Prerequisites Check for domenekontroller](docs/bilder/side-07-bilde-01.jpeg)

*Figur 6 – Forutsetningene for å opprette domenekontrolleren ble godkjent.*

### 3.5 Kontroll av Active Directory og DNS

Etter installasjonen kontrollerte jeg serverens tjenester:

```powershell
Get-Service DNS,NTDS
```

Begge tjenestene viste **Running**.

![DNS og NTDS viser Running](docs/bilder/side-07-bilde-02.png)

*Figur 7 – De to sentrale domenetjenestene kjører.*

Deretter kontrollerte jeg domenet og foresten:

```powershell
Get-ADDomain
Get-ADForest
```

Resultatene viste domenet `fjordtek49.test`, forest med samme navn og SERVER01 som domenekontroller. Domene- og forestnivået var Windows Server 2025.

![Resultat fra Get-ADDomain](docs/bilder/side-08-bilde-01.jpeg)

*Figur 8 – Get-ADDomain bekrefter informasjon om Active Directory-domenet.*

![Resultat fra Get-ADForest](docs/bilder/side-08-bilde-03.png)

*Figur 9 – Get-ADForest viser informasjon om den nye foresten.*

Jeg undersøkte også DNS:

```powershell
nslookup fjordtek49.test
nslookup -type=SRV _ldap._tcp.dc._msdcs.fjordtek49.test
```

Domenenavnet ble slått opp til `192.168.149.10`. SRV-posten pekte til `SERVER01.fjordtek49.test` med LDAP-port **389**. Dette er viktig fordi klienter bruker slike oppføringer for å finne domenetjenester.

![DNS-oppslag med nslookup](docs/bilder/side-08-bilde-02.png)

*Figur 10 – DNS returnerte riktig IPv4-adresse, men viste også en timeout-melding. Observasjonen ble dokumentert.*

![SRV-post som peker til domenekontrolleren](docs/bilder/side-08-bilde-04.png)

*Figur 11 – SRV-posten viser SERVER01 som LDAP-tjeneste på port 389.*

### 3.6 SYSVOL, NETLOGON og tidlig feilsøking

Jeg brukte `dcdiag /q` for å undersøke domenekontrolleren. I en tidlig test rapporterte den feil knyttet til **DFSREvent** og **SystemLog**. Jeg undersøkte derfor tjenester, delinger og hendelser før jeg vurderte endringer.

```powershell
net share
Get-Service DNS,NTDS,DFSR,Netlogon
```

`net share` viste at både **SYSVOL** og **NETLOGON** fantes. De fire tjenestene viste Running. Jeg undersøkte også DFS Replication-loggen; de nyeste hendelsene som ble kontrollert, var av typen Information.

![SYSVOL og NETLOGON i net share](docs/bilder/side-11-bilde-01.png)

*Figur 12 – SYSVOL og NETLOGON er tilgjengelige som domenedelinger.*

![DNS, NTDS, DFSR og Netlogon i Running-tilstand](docs/bilder/side-11-bilde-02.png)

*Figur 13 – Viktige tjenester ble kontrollert som del av feilsøkingen.*

Jeg fant også at et omvendt DNS-oppslag (**PTR**) ikke fungerte i testen. Jeg dokumenterte dette, men valgte ikke å gjøre en unødvendig endring i DNS før de obligatoriske funksjonene var testet.

![Kontroll av vanlig DNS-oppslag og PTR-oppslag](docs/bilder/side-12-bilde-02.png)

*Figur 14 – A-oppslaget fungerte, mens PTR-oppslaget ga DNS server failure. Dette var et registrert funn, ikke en bekreftet fullstendig årsak.*

### 3.7 Installasjon og domenetilkobling av CLIENT01

Jeg opprettet **U49-CLIENT01** og installerte Windows 11 Pro. Under oppsettet var det ingen direkte internettforbindelse, fordi klienten var koblet til VMnet2 Host-only. Jeg fullførte derfor oppsettet uten internett og opprettet en lokal administratorkonto til første konfigurasjon.

Etter installasjonen konfigurerte jeg:

```text
Datamaskinnavn: CLIENT01
IPv4:            192.168.149.20
Subnettmaske:    255.255.255.0
DNS-server:      192.168.149.10
Domene:          fjordtek49.test
```

Jeg kontrollerte nettverket og DNS fra CLIENT01:

```powershell
hostname
ipconfig /all
nslookup fjordtek49.test
Test-NetConnection 192.168.149.10 -Port 389
```

LDAP-testen viste `TcpTestSucceeded : True`. Dette betyr at klienten kunne opprette TCP-forbindelse til SERVER01 på port 389.

![TCP-test til LDAP-port 389 fra CLIENT01](docs/bilder/side-13-bilde-01.png)

*Figur 15 – CLIENT01 kunne opprette forbindelse til SERVER01 på TCP-port 389.*

![IP og DNS-konfigurasjon på CLIENT01](docs/bilder/side-14-bilde-02.png)

*Figur 16 – CLIENT01 har riktig IPv4-adresse og bruker SERVER01 som DNS-server.*

På SERVER01 kontrollerte jeg at klientobjektet fantes i Active Directory:

```powershell
Get-ADComputer CLIENT01 -Properties DistinguishedName
```

Jeg undersøkte også domenemedlemskapet på klienten:

```powershell
Get-CimInstance Win32_ComputerSystem |
    Select-Object Name,Domain,PartOfDomain
```

Resultatet viste:

```text
Name          : CLIENT01
Domain        : fjordtek49.test
PartOfDomain  : True
```

![CLIENT01 er medlem av domenet](docs/bilder/side-15-bilde-01.jpeg)

*Figur 17 – PartOfDomain = True bekrefter domenemedlemskap.*

Jeg kontrollerte deretter domenepålogging med en domenekonto. `whoami` viste at brukeren tilhørte **FJORDTEK49**, ikke bare en lokal konto på CLIENT01.

![whoami med domenekonto](docs/bilder/side-15-bilde-02.png)

*Figur 18 – Domenepålogging er bekreftet med whoami.*

**Resultat Sjekkpunkt 1:** SERVER01 fungerer som domenekontroller, DNS gir nødvendige svar, og CLIENT01 er medlem av domenet. Tidlige DNS- og SystemLog-observasjoner ble dokumentert separat.

## 4. Sjekkpunkt 2 – OU-er, brukere og grupper

### 4.1 Opprettelse av OU-struktur

Jeg åpnet **Active Directory Users and Computers** med:

```powershell
dsa.msc
```

Jeg opprettet denne strukturen:

```text
fjordtek49.test
└── Bedrift
    ├── Brukere
    │   ├── Administrasjon
    │   └── Support
    ├── Datamaskiner
    └── Grupper
```

**Hva er en OU?** OU betyr **Organizational Unit**. Jeg bruker OU-er til å organisere brukere og datamaskiner og til å knytte Group Policy til riktige deler av bedriften.

![OU-struktur med avdelingene Administrasjon og Support](docs/bilder/side-17-bilde-01.png)

*Figur 19 – Brukerne er organisert under Bedrift → Brukere → Administrasjon/Support.*

### 4.2 Opprettelse av testbrukere

Jeg opprettet fire brukere med egne domenekontoer:

| Avdeling | Bruker | Kontonavn |
|---|---|---|
| Administrasjon | Kari Hansen | `kari.hansen` |
| Administrasjon | Per Olsen | `per.olsen` |
| Support | Ola Nordmann | `ola.nordmann` |
| Support | Anne Berg | `anne.berg` |

Alle kontoene er **testkontoer**. De representerer ansatte i den fiktive bedriften.

**Hvorfor egne brukere?** En personlig konto gjør det mulig å kontrollere hvem som logger inn, og hvilke ressurser personen får bruke.

### 4.3 Globale sikkerhetsgrupper

Jeg opprettet to grupper med **Group scope: Global** og **Group type: Security**:

- `GG-Administrasjon` – Kari Hansen og Per Olsen.
- `GG-Support` – Ola Nordmann og Anne Berg.

Her står **GG** for *Global Group*. Disse gruppene samler ansatte etter avdeling. De er ikke det samme som OU-er: **OU organiserer objekter; en sikkerhetsgruppe brukes blant annet til tilgangsstyring.**

![GG-Administrasjon og GG-Support i Active Directory](docs/bilder/side-17-bilde-02.png)

*Figur 20 – De to globale sikkerhetsgruppene i OU-en Grupper.*

![Medlemmene i GG-Administrasjon](docs/bilder/side-17-bilde-03.png)

*Figur 21 – Kari Hansen og Per Olsen er medlemmer av GG-Administrasjon.*

![Medlemmene i GG-Support](docs/bilder/side-17-bilde-04.png)

*Figur 22 – Ola Nordmann og Anne Berg er medlemmer av GG-Support.*

Jeg kontrollerte også medlemskapet i PowerShell:

```powershell
Get-ADGroupMember "GG-Administrasjon"
Get-ADGroupMember "GG-Support"
```

### 4.4 Flytting av CLIENT01 til riktig OU

CLIENT01 lå først i standardcontaineren **Computers**. Jeg flyttet datamaskinobjektet til **Bedrift → Datamaskiner**. Deretter brukte jeg:

```powershell
Get-ADComputer CLIENT01 -Properties DistinguishedName
```

Resultatet viste:

```text
CN=CLIENT01,OU=Datamaskiner,OU=Bedrift,DC=fjordtek49,DC=test
```

**Hva betyr DistinguishedName?** Det er objektets fullstendige plassering i Active Directory. Jeg bruker denne verdien når jeg skal bekrefte hvilken OU et objekt ligger i.

![CLIENT01 i Datamaskiner-OU](docs/bilder/side-18-bilde-01.png)

*Figur 23 – Datamaskinobjektet CLIENT01 er plassert i Bedrift → Datamaskiner.*

![PowerShell med DistinguishedName for CLIENT01](docs/bilder/side-18-bilde-04.png)

*Figur 24 – PowerShell bekrefter den nøyaktige OU-plasseringen.*

**Resultat Sjekkpunkt 2:** OU-strukturen ble opprettet, fire brukere ble plassert i riktige avdelinger, globale sikkerhetsgrupper fikk riktige medlemmer, og CLIENT01 ble flyttet til riktig OU.

## 5. Sjekkpunkt 3 – AGDLP og filrettigheter

### 5.1 Hvorfor jeg brukte AGDLP

Jeg ønsket at ansatte i Support skulle åpne **Support**-mappen, men ikke **Administrasjon**-mappen. Det samme skulle gjelde motsatt vei for Administrasjon.

Jeg brukte **AGDLP**:

```text
A  = Account          (brukerkonto)
G  = Global Group     (avdelingens brukere)
DL = Domain Local     (ressursgruppe)
P  = Permission       (rettighet på ressursen)
```

Eksempel:

```text
Ola Nordmann
    ↓
GG-Support
    ↓
DL-Felles-Support-RW
    ↓
Modify på C:\Felles\Support
```

**Hvorfor denne modellen?** Hvis en ny medarbeider begynner i Support, kan jeg legge personen i `GG-Support`. Jeg trenger ikke å endre NTFS-rettighetene for hver ny bruker.

### 5.2 Domenelokale grupper

Jeg opprettet to **Domain Local Security Groups**:

- `DL-Felles-Administrasjon-RW`
- `DL-Felles-Support-RW`

Jeg la `GG-Administrasjon` inn i `DL-Felles-Administrasjon-RW` og `GG-Support` inn i `DL-Felles-Support-RW`.

Jeg kontrollerte koblingen med:

```powershell
Get-ADGroupMember "DL-Felles-Administrasjon-RW"
Get-ADGroupMember "DL-Felles-Support-RW"
```

![Kontroll av globale grupper som medlemmer i DL-grupper](docs/bilder/side-22-bilde-01.png)

*Figur 25 – PowerShell bekrefter gruppene i AGDLP-kjeden.*

### 5.3 Mapper og nettverksdeling

Jeg opprettet denne strukturen på SERVER01:

```text
C:\Felles
├── Administrasjon
└── Support
```

Deretter delte jeg hovedmappen over SMB som:

```text
\\SERVER01\Felles
```

Share Permissions ble satt opp slik:

| Gruppe | Share Permission |
|---|---|
| Administrators | Full |
| DL-Felles-Administrasjon-RW | Change |
| DL-Felles-Support-RW | Change |

![Advanced Sharing for mappen Felles](docs/bilder/side-23-bilde-01.png)

*Figur 26 – Oppsett av nettverksdelingen Felles på SERVER01.*

### 5.4 NTFS-rettigheter på avdelingsmapper

**Share Permissions** kontrollerer hva brukeren kan gjøre gjennom nettverksdelingen. **NTFS-rettigheter** kontrollerer tilgangen til selve filene og mappene. Ved bruk over nettverket må begge tillate handlingen.

Jeg konfigurerte derfor egne NTFS-rettigheter:

| Mappe | Gruppe | NTFS-rettighet |
|---|---|---|
| `C:\Felles\Administrasjon` | DL-Felles-Administrasjon-RW | Modify |
| `C:\Felles\Support` | DL-Felles-Support-RW | Modify |
| Begge mapper | SYSTEM og Administrators | Full Control |

Jeg deaktiverte arv på undermappene der jeg trengte separate rettigheter. Jeg valgte å konvertere arvede rettigheter til egne rettigheter, slik at jeg kunne kontrollere hvilke kontoer og grupper som beholdt tilgang.

![Valget Convert inherited permissions](docs/bilder/side-23-bilde-04.png)

*Figur 27 – Jeg undersøkte og brukte egne rettigheter for å skille de to avdelingsmappene.*

**Et problem jeg fant:** Administrasjon-gruppen hadde først bare **Read & execute**. Det ville ikke være nok for ansatte som skulle opprette og endre filer. Jeg endret derfor rettigheten til **Modify**.

![Tidlig NTFS-innstilling med Read and execute](docs/bilder/side-23-bilde-02.png)

*Figur 28 – Dette var en tidligere innstilling med for svake rettigheter. Den ble korrigert.*

![Korrigert Modify-rettighet på Administrasjon](docs/bilder/side-25-bilde-01.jpeg)

*Figur 29 – Etter korrigeringen viste Administrasjon-mappen Modify for riktig DL-gruppe.*

### 5.5 Kontroll med PowerShell

På SERVER01 brukte jeg:

```powershell
Get-SmbShareAccess -Name Felles
icacls "C:\Felles"
icacls "C:\Felles\Administrasjon"
icacls "C:\Felles\Support"
```

- `Get-SmbShareAccess` viser tillatelser til nettverksdelingen.
- `icacls` viser NTFS-rettigheter på de valgte mappene.

Resultatene viste Change på delingen for begge DL-gruppene og **Modify** på de respektive undermappene. `icacls` fullførte kontrollene uten behandlingsfeil.

![PowerShell-kontroll av Share Permissions og NTFS](docs/bilder/side-28-bilde-01.png)

*Figur 30 – Jeg kontrollerte rettighetene med kommandoer, ikke bare i grafiske vinduer.*

### 5.6 Praktisk test fra CLIENT01

Jeg testet med to **domenebrukere**:

| Bruker | Administrasjon | Support |
|---|---|---|
| Ola Nordmann | Avvist | Tillatt |
| Kari Hansen | Tillatt | Avvist |

Dette var både **positive tester** (brukeren fikk tilgang til sin mappe) og **negative tester** (brukeren fikk ikke tilgang til feil avdeling).

![Avvist tilgang til en mappe som brukeren ikke skal åpne](docs/bilder/side-26-bilde-01.png)

*Figur 31 – Eksempel på avvist tilgang. Avvisning til feil avdeling er en forventet og ønsket sikkerhetskontroll.*

**Resultat Sjekkpunkt 3:** Brukerne fikk forventede rettigheter. AGDLP, Share Permissions og NTFS fungerte sammen. Jeg dokumenterte også feilen med Read & execute og korrigeringen til Modify.

## 6. Sjekkpunkt 4 – Group Policy og kontosikkerhet

### 6.1 Hvorfor jeg opprettet en GPO

Group Policy gjør det mulig å styre innstillinger sentralt. Jeg ønsket å vise at en innstilling kunne knyttes til **brukerne i Support**, uten å legge samme begrensning på alle i domenet.

Jeg åpnet **Group Policy Management**:

```powershell
gpmc.msc
```

Jeg opprettet **`GPO-Support-Kontrollpanel`** og knyttet den til:

```text
Bedrift → Brukere → Support
```

![GPO lenket til OU Support](docs/bilder/side-28-bilde-02.png)

*Figur 32 – GPO-Support-Kontrollpanel er knyttet til OU-en Support.*

### 6.2 Innstillingen jeg valgte

Jeg åpnet GPO-en i **Group Policy Management Editor** og valgte:

```text
User Configuration
  → Policies
    → Administrative Templates
      → Control Panel
        → Prohibit access to Control Panel and PC settings
```

Jeg satte policyen til **Enabled**.

**Hvorfor User Configuration?** Innstillingen skal følge brukerne i Support. Det er derfor viktig at brukerne ligger i riktig OU.

![Group Policy-innstillingen for Control Panel](docs/bilder/side-29-bilde-01.png)

*Figur 33 – Policyen for å blokkere Control Panel og Windows Settings er konfigurert.*

### 6.3 Test av GPO på CLIENT01

Jeg logget inn på CLIENT01 med `FJORDTEK49\ola.nordmann` og kjørte:

```powershell
gpupdate /force
gpresult /scope:user /r
```

`gpupdate /force` oppdaterer Group Policy. `gpresult` viser hvilke brukerpolicyer som ble brukt i den aktuelle økten.

I rapporten fant jeg:

```text
Applied Group Policy Objects
----------------------------
GPO-Support-Kontrollpanel
```

![gpresult viser riktig GPO på Ola](docs/bilder/side-29-bilde-02.png)

*Figur 34 – gpresult viser at GPO-Support-Kontrollpanel gjelder for Ola Nordmann.*

Jeg prøvde også å åpne Control Panel. Windows viste en melding om at operasjonen ble stoppet på grunn av begrensninger på datamaskinen. Dette var forventet og samsvarte med GPO-innstillingen.

### 6.4 Kontroll av passord og administratorrettigheter

På SERVER01 kjørte jeg:

```powershell
Get-ADDefaultDomainPasswordPolicy
Get-ADGroupMember "Domain Admins"
```

Jeg fant blant annet:

| Innstilling | Faktisk verdi |
|---|---|
| ComplexityEnabled | True |
| MinPasswordLength | 7 tegn |
| MaxPasswordAge | 42 dager |
| MinPasswordAge | 1 dag |
| PasswordHistoryCount | 24 |
| LockoutThreshold | 0 |
| ReversibleEncryptionEnabled | False |

`LockoutThreshold = 0` betyr at denne standardpolicyen ikke låser brukerkontoer automatisk etter et gitt antall feil passordforsøk. Dette og en minimumslengde på 7 tegn bør vurderes på nytt før et miljø brukes i produksjon. Jeg endret ikke policyen under kontrollen.

`Domain Admins` viste **Administrator** som eneste direkte medlem. Ingen av de fire vanlige testbrukerne var direkte medlemmer. Dette er i tråd med målet om **minste privilegium**: en vanlig bruker skal ikke få unødvendige administrative rettigheter.

![PowerShell-resultater for passordpolicy og Domain Admins](docs/bilder/side-32-bilde-01.png)

*Figur 35 – Faktiske sikkerhetsinnstillinger og medlemskapet i Domain Admins ble kontrollert.*

**Resultat Sjekkpunkt 4:** GPO-en ble brukt på riktig bruker og blokkerte Control Panel som forventet. Passordpolicy og privilegerte grupper ble undersøkt og dokumentert.

## 7. Sjekkpunkt 5 – Logging, sikkerhet og feilsøking

### 7.1 Sikkerhetslogg i Event Viewer

Jeg åpnet **Event Viewer** med:

```powershell
eventvwr.msc
```

Jeg gikk til **Windows Logs → Security** og filtrerte på **Event ID 4624**. Det betyr at Windows har registrert en vellykket påloggingshendelse.

Jeg fant flere 4624-hendelser. En slik hendelse kan komme fra en bruker, en nettverkspålogging eller en tjeneste. Derfor må man undersøke feltene **New Logon**, **Account Name** og **Logon Type** før man sier hvilken bruker som logget inn.

![Event Viewer med Event ID 4624](docs/bilder/side-34-bilde-01.png)

*Figur 36 – Security-loggen er filtrert på Event ID 4624.*

![Detaljer fra en hendelse med ID 4624](docs/bilder/side-34-bilde-02.png)

*Figur 37 – Hendelsesdetaljene er åpnet. Subject med NULL SID identifiserer ikke alene kontoen som logget inn.*

### 7.2 Kontroll av Windows Firewall

Jeg brukte:

```powershell
Get-NetFirewallProfile | Select-Object Name,Enabled
```

Resultatet viste:

```text
Domain   True
Private  True
Public   True
```

Dette betyr at Windows Firewall var aktivert for alle tre profilene på tidspunktet for kontrollen.

![PowerShell-kontroll av brannmurprofilene](docs/bilder/side-34-bilde-03.png)

*Figur 38 – Domain, Private og Public var aktivert.*

Jeg hadde også kontrollert passordpolicy og Domain Admins i Sjekkpunkt 4. Til sammen gjennomførte jeg derfor flere forskjellige sikkerhetskontroller.

### 7.3 Kontrollert feil med Anne Berg

Jeg simulerte en vanlig situasjon fra IT-support: **En ansatt mister tilgang til en delt mappe.** Jeg brukte testkontoen `anne.berg`, ikke en ekte ansatt.

**Normaltilstand:** Anne var medlem av `GG-Support` og kunne bruke Support-mappen.

**Kontrollert endring:** Jeg fjernet Anne midlertidig fra `GG-Support`. Etter en ny pålogging ble tilgangen til Support-mappen avvist. Dette viste at gruppemedlemskap påvirker filrettighetene.

**Reparasjon:** Jeg la Anne tilbake i `GG-Support`. Active Directory viste igjen både Ola Nordmann og Anne Berg som medlemmer.

![Anne Berg og Ola Nordmann i GG-Support](docs/bilder/side-35-bilde-01.png)

*Figur 39 – Get-ADGroupMember bekreftet at Anne var lagt tilbake i GG-Support.*

**Problemet etter reparasjonen:** Anne fikk fortsatt ikke tilgang i den eksisterende Windows-økten. Jeg undersøkte kontoen og dens grupper:

```powershell
whoami
whoami /groups
```

`whoami` viste `fjordtek49\anne.berg`, men gruppelisten i den aktuelle økten viste ikke de forventede gruppene `GG-Support` og `DL-Felles-Support-RW`.

![whoami og whoami groups på CLIENT01](docs/bilder/side-35-bilde-02.jpeg)

*Figur 40 – Den aktive Windows-økten viste ikke de forventede Support-gruppene.*

**Løsningen:** Jeg logget Anne **ut** av CLIENT01 og deretter **inn** igjen. Etter ny pålogging fungerte tilgangen til Support-mappen. Jeg måtte ikke endre Share Permissions eller NTFS.

**Hvorfor hjalp ny pålogging?** Windows oppretter et sikkerhetstoken når brukeren logger inn. Tokenet inneholder blant annet brukerens gruppemedlemskap. Hvis en gruppe endres i Active Directory, er det ikke sikkert at den eksisterende økten bruker den oppdaterte informasjonen.

### 7.4 Min feilsøkingsmetode

| Trinn | Mitt arbeid |
|---|---|
| Symptom | Anne fikk ikke tilgang til Support-mappen |
| Hypotese | Gruppen manglet eller var ikke oppdatert i økten |
| Test | `whoami`, `whoami /groups`, `Get-ADGroupMember` |
| Funn | Anne var tilbake i AD-gruppen, men den aktive økten hadde ikke forventet gruppemedlemskap |
| Løsning | Logge helt ut og inn igjen |
| Ny test | Tilgang til Support fungerte |

Jeg oppdaget også en gang at servernavnet var skrevet feil i en nettverkssti. En feil i et navn kan gi en annen melding enn en feil i tilgangsrettighetene. Derfor lærte jeg å kontrollere **sti, nettverk, konto, grupper og tillatelser** i riktig rekkefølge.

**Resultat Sjekkpunkt 5:** Event Viewer og Windows Firewall ble kontrollert. Den kontrollerte feilen ble oppdaget, analysert, rettet og testet på nytt.

## 8. Sjekkpunkt 6 – Kontrollert omstart og helsesjekk

### 8.1 Målet med omstartstesten

En server kan virke mens den er på, men feil kan oppstå når tjenester skal starte på nytt. Derfor skulle jeg kontrollere at SERVER01 og CLIENT01 fortsatt fungerte etter en **normal omstart av SERVER01**.

Jeg sammenlignet de viktigste funksjonene **før og etter** omstart. Jeg slettet ikke eller installerte virtuelle maskiner på nytt.

### 8.2 Kontroller før omstart

På SERVER01 kontrollerte jeg:

```powershell
hostname
ipconfig /all
Get-Service DNS,NTDS
Get-SmbShare -Name Felles
```

Resultatene viste riktig servernavn, IP-adressen `192.168.149.10`, tjenester i Running-tilstand og delingen Felles.

Jeg kontrollerte også at Group Policy var registrert på Ola Nordmann på CLIENT01.

![Tilstand før omstart – nettverk og DNS og NTDS](docs/bilder/side-37-bilde-01.png)

*Figur 41 – Kontroll av SERVER01 før den planlagte omstarten.*

### 8.3 Kontrollert omstart

Jeg gjennomførte en normal omstart av SERVER01 og logget inn igjen etter at Windows var startet. Målet var å undersøke om tjenestene kom tilbake uten at jeg måtte konfigurere domenet på nytt.

### 8.4 Nettverk og tjenester etter omstart

Jeg brukte:

```powershell
hostname
ipconfig /all
Get-Service DNS,NTDS,DFSR,Netlogon
```

SERVER01 beholdt IP-adressen **192.168.149.10**, og alle de fire tjenestene viste **Running**.

![Nettverksinnstillinger etter omstart](docs/bilder/side-38-bilde-01.png)

*Figur 42 – Servernavn og IPv4-adresse var uendret etter omstart.*

![Kontroll av DNS NTDS DFSR og Netlogon](docs/bilder/side-38-bilde-02.png)

*Figur 43 – Alle de fire kontrollerte domenetjenestene viste Running.*

### 8.5 Kontroll av Active Directory og dcdiag

Jeg kjørte:

```powershell
Get-ADDomain
dcdiag /q
```

`Get-ADDomain` viste fortsatt `fjordtek49.test`. `dcdiag /q` rapporterte imidlertid **SERVER01 failed test SystemLog**. Loggmeldingene omfattet blant annet en DCOM-timeout og en KDC-hendelse.

![dcdiag SystemLog-feil etter omstart](docs/bilder/side-39-bilde-01.png)

*Figur 44 – SystemLog-testen rapporterte feil. Dette ble dokumentert og ikke skjult.*

Jeg kjørte derfor mer målrettede tester:

```powershell
dcdiag /test:Advertising /q
dcdiag /test:SysVolCheck /q
```

Disse kommandoene ga **ingen feilmeldinger** i den utførte kontrollen. Det var positive funn for domenekontrollerens annonsering og SYSVOL, men de betyr **ikke** at SystemLog-feilen automatisk var løst.

![Advertising og SysVolCheck uten rapporterte feil](docs/bilder/side-42-bilde-01.png)

*Figur 45 – Målrettede tester rapporterte ingen feil.*

### 8.6 Kontroll av filressurs og Share Permissions

På SERVER01 brukte jeg:

```powershell
Get-SmbShare -Name Felles
Get-SmbShareAccess -Name Felles
```

Delingen eksisterte fortsatt på `C:\Felles`. Resultatet viste **Full** for Administrators og **Change** for begge DL-gruppene.

![Get-SmbShare og Get-SmbShareAccess etter omstart](docs/bilder/side-39-bilde-02.png)

*Figur 46 – Felles og Share Permissions var beholdt etter omstart.*

### 8.7 Funksjonstester fra CLIENT01

Jeg logget inn med `FJORDTEK49\ola.nordmann` og kontrollerte DNS:

```powershell
whoami
nslookup fjordtek49.test
```

`nslookup` returnerte `192.168.149.10`. Også denne gangen ble en **DNS request timed out**-melding vist. Jeg dokumenterte begge delene av resultatet.

![DNS-kontroll fra CLIENT01 etter omstart](docs/bilder/side-39-bilde-03.jpeg)

*Figur 47 – Riktig adresse ble returnert, men en timeout ble også registrert.*

Jeg testet også filtilgangen med Ola:

- `\\SERVER01\Felles\Support` – **tilgang**.
- `\\SERVER01\Felles\Administrasjon` – **avvist**.

Dette var de samme forventede resultatene som før omstart.

![Avvist tilgang til Administrasjon etter omstart](docs/bilder/side-39-bilde-04.jpeg)

*Figur 48 – Ola hadde fortsatt ikke tilgang til Administrasjon. Dette viser at avdelingsskillet ble beholdt.*

Til slutt kontrollerte jeg Group Policy fra CLIENT01:

```powershell
gpresult /r
```

Rapporten viste **GPO-Support-Kontrollpanel** under Applied Group Policy Objects, med ny behandling fra SERVER01 etter omstart.

![gpresult etter omstart av SERVER01](docs/bilder/side-42-bilde-02.jpeg)

*Figur 49 – GPO-Support-Kontrollpanel var fortsatt brukt på Ola Nordmann etter omstart.*

### 8.8 Samlet vurdering av omstartstesten

| Funksjon | Resultat etter omstart |
|---|---|
| Servernavn og IPv4 | Uendret |
| DNS, NTDS, DFSR, Netlogon | Running |
| Get-ADDomain | Domenet var tilgjengelig |
| Felles og Share Permissions | Fortsatt tilgjengelig |
| Domenepålogging på CLIENT01 | Fungerte |
| Ola → Support | Tillatt |
| Ola → Administrasjon | Avvist |
| GPO-Support-Kontrollpanel | Brukt etter omstart |
| dcdiag Advertising | Ingen feil rapportert |
| dcdiag SysVolCheck | Ingen feil rapportert |
| dcdiag SystemLog | **Feil registrert – krever eventuell videre undersøkelse** |
| nslookup | Riktig adresse, men også timeout-melding |

**Resultat Sjekkpunkt 6:** De obligatoriske funksjonstestene viste at miljøet fortsatte å fungere etter omstart. To logg-/DNS-observasjoner ble dokumentert uten at jeg påstod at de var løst.

## 9. Sjekkpunkt 7 – Sluttkontroll

### 9.1 Samlet arkitektur

```text
                      VMware Workstation Pro
                       VMnet2 – Host-only
                        192.168.149.0/24
                                |
                    +-----------+-----------+
                    |                       |
                 SERVER01                CLIENT01
              192.168.149.10          192.168.149.20
              Windows Server 2025     Windows 11 Pro
                    |                       |
              AD DS + DNS <--------- Domenemedlem
              fjordtek49.test
                    |
              Active Directory
              ┌──────────────┬────────────────┐
              |              |                |
            Brukere        Grupper       Datamaskiner
          Admin / Support  GG + DL           CLIENT01
              |
         SMB: \\SERVER01\Felles
          ├── Administrasjon
          └── Support

         GPO-Support-Kontrollpanel → Brukere i Support
```

Dette diagrammet viser hoveddelene i miljøet og hvordan serveren og klienten henger sammen. Det er en forenklet oversikt, ikke et fullstendig fysisk nettverksdiagram.

### 9.2 Sluttresultater per sjekkpunkt

| Sjekkpunkt | Hva jeg leverte og kontrollerte | Status |
|---|---|---|
| 0 | Isolert VMnet2 og nettverksplan | Fullført |
| 1 | SERVER01, AD DS, DNS og domenetilknyttet CLIENT01 | Fullført |
| 2 | OU-er, fire brukere, GG og CLIENT01 i riktig OU | Fullført |
| 3 | AGDLP, Felles, Share/NTFS og positive/negative tester | Fullført |
| 4 | GPO-test og kontroll av passordpolicy og Domain Admins | Fullført |
| 5 | Sikkerhetslogg, brannmur og kontrollert feilsøking | Fullført |
| 6 | Omstart og helsesjekk fra server og klient | Fullført med dokumenterte merknader |
| 7 | Samlet sluttkontroll og oppsummering | Dokumentert her |

### 9.3 Hva prosjektet viser

Jeg har ikke bare installert tjenester. Jeg har også vist **hvordan de virker sammen**:

- **DNS** hjelper klienten med å finne domenekontrolleren.
- **Active Directory** administrerer brukere, grupper og datamaskiner.
- **OU-er** organiserer objekter og gjør det mulig å bruke GPO på riktige brukere.
- **AGDLP** knytter brukere til rettigheter gjennom grupper.
- **Share Permissions og NTFS** styrer tilgangen til de delte mappene.
- **Group Policy** gjør det mulig å administrere innstillinger sentralt.
- **Event Viewer, PowerShell og dcdiag** hjelper meg med å kontrollere og feilsøke miljøet.

## 10. Kommandooversikt

| Kommando | Hva den brukes til | Når jeg bruker den |
|---|---|---|
| `hostname` | Viser datamaskinnavn | Ved grunnkontroll og etter omstart |
| `ipconfig /all` | Viser IP, DNS og nettverksinnstillinger | Ved nettverksfeil |
| `Get-Date` | Viser dato og tid | Ved tidskontroll for domenet |
| `Get-Service DNS,NTDS,DFSR,Netlogon` | Viser tjenestestatus | Ved helsesjekk |
| `Get-ADDomain` | Viser domeneinformasjon | Ved kontroll av Active Directory |
| `Get-ADForest` | Viser forest-informasjon | Ved kontroll av forest |
| `nslookup fjordtek49.test` | Gjør DNS-oppslag | Når domenet ikke blir funnet |
| `nslookup -type=SRV _ldap._tcp.dc._msdcs.fjordtek49.test` | Finner AD-relaterte SRV-poster | Ved DC-oppdagelse |
| `Test-NetConnection 192.168.149.10 -Port 389` | Tester TCP-kontakt til LDAP-porten | Ved tilkoblingsfeil |
| `net share` | Viser delte ressurser | Kontroll av SYSVOL/NETLOGON |
| `dcdiag /q` | Viser rapporterte testfeil | Diagnose av domenekontroller |
| `Get-ADComputer CLIENT01 -Properties DistinguishedName` | Viser plassering i AD | Kontroll av datamaskin-OU |
| `Get-ADGroupMember "GG-Support"` | Viser medlemmer i gruppen | Tilgangsfeilsøking |
| `Get-SmbShare -Name Felles` | Viser filressursen | Kontroll av SMB-deling |
| `Get-SmbShareAccess -Name Felles` | Viser Share Permissions | Kontroll av nettverkstilgang |
| `icacls "C:\Felles\Support"` | Viser NTFS-rettigheter | Kontroll av mapperettigheter |
| `whoami` | Viser innlogget konto | Før brukerrettighetstester |
| `whoami /groups` | Viser grupper i gjeldende økt | Ved problemer med oppdaterte gruppemedlemskap |
| `gpupdate /force` | Oppdaterer Group Policy | Etter GPO-endringer |
| `gpresult /scope:user /r` | Viser brukte bruker-GPO-er | Ved GPO-test |
| `Get-ADDefaultDomainPasswordPolicy` | Viser standard passordpolicy | Ved sikkerhetskontroll |
| `Get-ADGroupMember "Domain Admins"` | Viser direkte gruppemedlemmer | Ved kontroll av privilegier |
| `Get-NetFirewallProfile` | Viser brannmurprofiler | Ved sikkerhetskontroll |
| `dcdiag /test:Advertising /q` | Tester DC-annonsering | Ved kontroll etter omstart |
| `dcdiag /test:SysVolCheck /q` | Tester SYSVOL-status | Ved kontroll etter omstart |

## 11. Refleksjon og forbedringsmuligheter

### Hva jeg lærte

Det viktigste jeg lærte, var at **en installasjon ikke er ferdig bare fordi den er gjennomført**. Jeg må også kontrollere at den fungerer. Derfor testet jeg både fra SERVER01 og fra CLIENT01.

Jeg lærte forskjellen mellom **OU** og **sikkerhetsgruppe**, mellom **Share Permissions** og **NTFS**, og mellom en konfigurasjon i Active Directory og gruppene som brukes i en aktiv Windows-økt.

Feilsøkingen med Anne Berg var spesielt nyttig. Den viste hvorfor jeg må arbeide metodisk: først finne symptomet, så velge en hypotese, undersøke resultatene, rette feilen og teste på nytt. Jeg fant en konkret løsning uten å gjøre unødvendige endringer i filrettighetene.

### Hva jeg ville forbedret i en virkelig bedrift

Dette er et testmiljø, ikke en ferdig produksjonsløsning. I en virkelig bedrift ville jeg blant annet:

- Vurdert sterkere passordkrav og passende beskyttelse mot gjentatte feilpålogginger.
- Planlagt sikkerhetskopiering og gjenoppretting av Active Directory og viktige filer.
- Vurdert om filserverrollen burde ligge på en egen server, adskilt fra domenekontrolleren.
- Undersøkt DNS-timeout og SystemLog-feilen videre før produksjonsbruk.
- Innført rutiner for logging, oppdateringer og kontroll av administrative rettigheter.

### Endelig konklusjon

Jeg har bygget et fungerende, isolert Windows Server-miljø for FjordTek AS. SERVER01 tilbyr Active Directory, DNS, filressurs og Group Policy. CLIENT01 er medlem av domenet og ble brukt til å teste brukerrettigheter og policyer.

Jeg oppnådde de viktigste målene for prosjektet og dokumenterte både vellykkede tester og observasjoner som kan undersøkes videre. Prosjektet gir et praktisk grunnlag for videre arbeid med **IT-drift, brukerstøtte og prøveeksamen i uke 50**.

---

*Alle navn i brukereksemplene er testbrukere i et undervisningsmiljø. Ingen passord eller private nøkler er tatt med i denne README-filen.*
