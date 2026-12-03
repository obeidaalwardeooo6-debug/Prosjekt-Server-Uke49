# Prosjekt Server – Uke 49

**Fag:** IT – Serverdrift og infrastruktur  
**Prosjekt:** Windows Server, Active Directory og IT-drift  
**Bedrift:** FjordTek AS  
**Periode:** Uke 49, 2026

---

## 1. Innledning

I dette prosjektet har jeg bygget et Windows Server-miljø for en fiktiv bedrift som heter FjordTek AS.

Bedriften har to avdelinger: Administrasjon og Support.

Målet var å planlegge, installere, konfigurere og teste en IT-infrastruktur med sentral administrasjon av brukere, datamaskiner og tilgang til ressurser.

Jeg har arbeidet med VMware Workstation Pro, Windows Server 2025, Windows 11 Pro, Active Directory, DNS, sikkerhetsgrupper, NTFS, fildeling og Group Policy.

Jeg har også gjennomført sikkerhetskontroller, systematisk feilsøking og testing etter omstart.

Gjennom prosjektet har jeg dokumentert hva jeg gjorde, hvorfor jeg gjorde det, og hvordan jeg kontrollerte resultatene.

## 2. Teknisk miljø og nettverk

Jeg opprettet et nytt og isolert nettverk i VMware Workstation Pro.

| Komponent | Konfigurasjon |
|---|---|
| Virtuelt nettverk | VMnet2 – Host-only |
| Nettverksadresse | 192.168.149.0/24 |
| SERVER01 | Windows Server 2025 |
| SERVER01 IP | 192.168.149.10 |
| CLIENT01 | Windows 11 Pro |
| CLIENT01 IP | 192.168.149.20 |
| DNS på CLIENT01 | 192.168.149.10 |
| Active Directory-domene | fjordtek49.test |
| VMware DHCP | Deaktivert |

**Hvorfor valgte jeg Host-only?**

Jeg ønsket å bygge et eget testmiljø uten å påvirke tidligere prosjekter.

Jeg brukte faste IP-adresser fordi domenekontrolleren og DNS-serveren må ha en forutsigbar adresse.

## 3. Active Directory og DNS

Jeg installerte Active Directory Domain Services (AD DS) og DNS Server på SERVER01.

Deretter opprettet jeg et nytt domene:

**fjordtek49.test**

SERVER01 fungerer som domenekontroller og DNS-server.

Jeg installerte også Windows 11 Pro på CLIENT01 og meldte maskinen inn i domenet.

Jeg kontrollerte oppsettet med blant annet:

- `Get-Service DNS,NTDS`
- `Get-ADDomain`
- `Get-ADForest`
- `nslookup fjordtek49.test`
- `Test-NetConnection 192.168.149.10 -Port 389`
- `Get-ADComputer CLIENT01 -Properties DistinguishedName`

**Resultat:**

CLIENT01 ble medlem av domenet, og jeg kunne logge inn med domenekontoer.

Jeg bekreftet også at klienten kunne kontakte SERVER01 på LDAP-port 389.

**Hva lærte jeg?**

Jeg lærte hvordan DNS og Active Directory samarbeider, og hvorfor riktig DNS-konfigurasjon er viktig for domenepålogging.

## 4. OU-struktur, brukere og sikkerhetsgrupper

Jeg opprettet en OU-struktur for å organisere bedriftens brukere, grupper og datamaskiner.

**OU-struktur:**

- Bedrift
  - Brukere
    - Administrasjon
    - Support
  - Datamaskiner
  - Grupper

Jeg opprettet fire testbrukere.

| Avdeling | Bruker |
|---|---|
| Administrasjon | Kari Hansen |
| Administrasjon | Per Olsen |
| Support | Ola Nordmann |
| Support | Anne Berg |

Jeg opprettet også to globale sikkerhetsgrupper:

- GG-Administrasjon
- GG-Support

Jeg la brukerne i riktige grupper og flyttet CLIENT01 til OU-en Datamaskiner.

Jeg kontrollerte resultatene med `Get-ADGroupMember` og `Get-ADComputer`.

**Hvorfor gjorde jeg dette?**

OU-er gjør det enklere å organisere og administrere objekter i Active Directory.

Sikkerhetsgrupper gjør det enklere å administrere rettigheter uten å gi tilgang direkte til hver bruker.

## 5. Fildeling, NTFS og AGDLP

Jeg opprettet en delt filressurs på SERVER01:

**\\SERVER01\Felles**

Filressursen inneholder to mapper:

- Administrasjon
- Support

Jeg brukte AGDLP-prinsippet:

**Account → Global Group → Domain Local Group → Permission**

Jeg opprettet:

- DL-Felles-Administrasjon-RW
- DL-Felles-Support-RW

Jeg la de globale gruppene inn i de riktige domenelokale gruppene.

Deretter konfigurerte jeg Share Permissions og NTFS-rettigheter.

Begge domenelokale gruppene fikk Change på nettverksdelingen og Modify på sin egen avdelingsmappe.

### Testing fra CLIENT01

| Bruker | Administrasjon | Support |
|---|---|---|
| Ola Nordmann | Avvist | Tillatt |
| Kari Hansen | Tillatt | Avvist |

**Resultat:**

Begge brukerne fikk tilgang til sin egen avdeling, men ikke til den andre avdelingens mappe.

Dette bekreftet at den gruppebaserte tilgangsstyringen fungerte som forventet.

## 6. Group Policy – Sentral administrasjon

Jeg opprettet en Group Policy med navnet:

**GPO-Support-Kontrollpanel**

Jeg knyttet policyen til OU-en Support.

Jeg aktiverte innstillingen:

**Prohibit access to Control Panel and PC settings**

Deretter logget jeg inn på CLIENT01 med Ola Nordmann.

Jeg brukte:

- `gpupdate /force`
- `gpresult /scope:user /r`

**Resultat:**

GPO-Support-Kontrollpanel ble brukt på Ola Nordmann.

Da jeg forsøkte å åpne Control Panel, ble operasjonen blokkert av Windows.

Dette viste at Group Policy fungerte.

**Hva lærte jeg?**

Jeg lærte hvordan en IT-administrator kan styre brukerinnstillinger sentralt gjennom Active Directory.

## 7. Sikkerhet og systematisk feilsøking

Jeg undersøkte sikkerhetslogger i Event Viewer og fant hendelser med Event ID 4624.

Jeg kontrollerte også:

- Domenets passordpolicy.
- Medlemskapet i Domain Admins.
- Windows Firewall.

Windows Firewall var aktivert for Domain, Private og Public.

### Praktisk feilsøking – Anne Berg

Jeg gjennomførte en kontrollert feil for å lære systematisk feilsøking.

**Problem:**

Anne Berg mistet tilgang til Support-mappen etter at jeg fjernet henne fra GG-Support.

**Undersøkelse:**

Jeg brukte blant annet:

- `whoami`
- `whoami /groups`
- `Get-ADGroupMember "GG-Support"`

**Funn:**

Etter at jeg la Anne tilbake i GG-Support, var medlemskapet riktig i Active Directory. Tilgangen fungerte likevel ikke i den eksisterende Windows-økten.

**Løsning:**

Jeg logget Anne ut av CLIENT01 og logget inn igjen.

**Resultat:**

Anne fikk tilgang til Support-mappen igjen.

Jeg trengte ikke å endre NTFS eller Share Permissions.

**Hva lærte jeg?**

Jeg lærte at endringer i gruppemedlemskap ikke nødvendigvis får effekt i en eksisterende Windows-økt.

En ny pålogging kan være nødvendig for å oppdatere brukerens sikkerhetstoken.

Jeg brukte denne metoden:

**Symptom → Hypotese → Test → Funn → Løsning → Ny test**

## 8. Kontrollert restart og helsesjekk

Jeg startet SERVER01 kontrollert på nytt.

Etter omstart kontrollerte jeg at nettverket, Active Directory, DNS, filtilgang og Group Policy fortsatt fungerte.

Jeg brukte blant annet:

- `hostname`
- `ipconfig /all`
- `Get-Service DNS,NTDS,DFSR,Netlogon`
- `Get-ADDomain`
- `dcdiag /q`
- `Get-SmbShare -Name Felles`
- `Get-SmbShareAccess -Name Felles`
- `gpresult /r`

**Resultat:**

SERVER01 beholdt IP-adressen 192.168.149.10.

DNS, NTDS, DFSR og Netlogon viste Running.

CLIENT01 kunne bruke domenekontoen, og filtilgangen fungerte.

Group Policy ble også brukt etter omstart.

Testene `dcdiag /test:Advertising /q` og `dcdiag /test:SysVolCheck /q` rapporterte ingen feil.

### Observasjoner

Jeg fant også noen meldinger som bør undersøkes videre:

- `dcdiag /q` rapporterte en SystemLog-feil.
- `nslookup` viste en DNS-timeout i enkelte tester, selv om riktig IP-adresse ble returnert.

Jeg dokumenterte observasjonene uten å gjøre unødvendige endringer.

Dette lærte meg hvorfor det er viktig å kontrollere både funksjoner som virker, og feil som fortsatt er registrert.

## 9. Refleksjon

Dette prosjektet har gitt meg praktisk erfaring med Windows Server og administrasjon av et domenemiljø.

Jeg har lært hvordan nettverk, DNS, Active Directory, brukere, grupper, filtilgang og Group Policy fungerer sammen.

Jeg har også forstått at en installasjon ikke er ferdig før jeg har testet funksjonene.

En viktig erfaring var feilsøkingen med Anne Berg. Jeg lærte å finne årsaken til et problem gjennom testing, i stedet for å endre innstillinger tilfeldig.

I en virkelig bedrift ville jeg også arbeidet videre med sikkerhetskopiering, sterkere passordkrav og videre undersøkelse av registrerte feil.

## 10. Konklusjon

Jeg har bygget et fungerende og isolert Windows Server-miljø for FjordTek AS.

Jeg har gjennomført følgende hovedoppgaver:

- Opprettet et virtuelt nettverk.
- Installert Windows Server og Windows 11 Pro.
- Konfigurert Active Directory og DNS.
- Opprettet OU-er, brukere og sikkerhetsgrupper.
- Konfigurert filtilgang med AGDLP og NTFS.
- Opprettet og testet en Group Policy.
- Gjennomført sikkerhetskontroller.
- Feilsøkt en kontrollert tilgangsfeil.
- Kontrollert systemet etter omstart.

De viktigste funksjonene ble testet og fungerte som forventet.

Prosjektet har gitt meg et godt grunnlag for videre læring innen IT-drift og forberedelse til prøveeksamen i uke 50.
