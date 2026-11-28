# Identität

**Wer bin ich digital — und wer bestätigt das?** Die Identitätsschicht ist das
Fundament für Handlungsfähigkeit und Zustellung.

## swiyu / staatliche E-ID (CH)

Die staatliche E-ID lebt in der Wallet-App **swiyu** auf einer offenen
**Vertrauensinfrastruktur** mit vier Rollen (Issuer / Holder / Verifier / Registry).
Open Source auf GitHub (`swiyu-admin-ch`), inkl. Generic Issuer und Generic Verifier
zum Selbst-Einbinden.

| Aspekt | Stand (28.11.2026) |
|---|---|
| Rechtsgrundlage | **BGEID an der Urne angenommen am 28.9.2025** (50,39 % Ja) |
| Reifegrad | Public Beta seit März 2025, **seit 3.9.2026 „Sandbox"** (Verteilung nur über GitHub/Direktlink, nicht App-Store); Test-Beta-ID durch fedpol |
| Produktivstart | **offen** — am 30.6.2026 verschoben (Datenschutz/Sicherheit); Go-live laut Roadmap „ab 2027" |
| Trägerschaft | **Programmleitung Bundesamt für Justiz (BJ)**, Ausstellung durch **fedpol**, Betrieb der Vertrauensinfrastruktur durch den Bund |
| Standards | SD-JWT VC, DIDs (did:webvh), OID4VCI / OID4VP, Token Status List, Selective Disclosure |

Quellen: [eid.admin.ch/technology](https://www.eid.admin.ch/en/technology) ·
[Public Beta → Sandbox (3.9.2026)](https://www.eid.admin.ch/en/20260903-public-beta-becomes-sandbox) ·
[swiyu Roadmap](https://swiyu-admin-ch.github.io/roadmap) ·
[bj.admin.ch/staatliche-e-id](https://www.bj.admin.ch/de/staatliche-e-id) ·
[Open-Source-Komponenten](https://swiyu-admin-ch.github.io/open-source-components/)

### Die vier Rollen

```plantuml
@startuml
skinparam backgroundColor #FBFBF8
skinparam shadowing false
skinparam defaultTextAlignment center
actor "Holder\n(Bürgerin)" as H
rectangle "Issuer\n(Aussteller)" as I
rectangle "Verifier\n(Prüfer)" as V
database "Registry\n(Base / Trust / Status)" as R
I --> H : stellt Nachweis aus\n(OID4VCI)
H --> V : weist vor\n(OID4VP)
I ..> R : DID / Status
V ..> R : prüft Vertrauen / Status
@enduml
```

*Abb. 1: Die vier Rollen der swiyu-Vertrauensinfrastruktur — Aussteller, Holder
(Wallet), Prüfer und die staatlichen Registries.*

## AGOV — das Behörden-Login (CH)

Passwortloses **Behörden-Login** (AGOV-Access-App / FIDO-Token), ein Projekt der
**Digitalen Verwaltung Schweiz**, geführt von der **Bundeskanzlei (Bereich DTI)**;
technische Plattform ist **eIAM beim BIT/FOITT**.

- **> 2 Mio. Konten** (Aug. 2026), ~25 000 neue/Woche; in Betrieb seit 2024.
- Genutzt von Bund und 12 Kantonen.
- Die **E-ID soll künftig als zusätzlicher Login-Faktor** hinzukommen — AGOV bleibt der Login-Broker.

!!! warning "AGOV ist Login, nicht Nachweis"
    AGOV authentisiert (LOA3), liefert aber **keine** vom Nutzer kontrollierte,
    weitergebbare Quittung/Attribute und ist als Relying Party nur Behörden bzw.
    Dritten **mit Rechtsgrundlage** offen. Für symmetrische, private Nachweise
    (Bürger↔Bürger) führt nur die **E-ID/swiyu** hin.

Quelle: [agov.admin.ch](https://www.agov.admin.ch/en) · [admin.ch Meldung](https://www.admin.ch/de/nsb?id=99665)

## EU-Pendant: eIDAS 2.0 / EUDI-Wallet

Unter **eIDAS 2.0 (VO (EU) 2024/1183)** stellt jeder Mitgliedstaat mindestens eine
**EUDI-Wallet** bereit (mind. eine zertifizierte Wallet bis Dez. 2026; Pflicht-Akzeptanz
regulierter Privatsektor-RPs ~Dez. 2027). Technik im **Architecture and Reference
Framework (ARF)**; Pflichtformate **SD-JWT VC und ISO mdoc**, Standards **OID4VCI/VP**,
Trust über **eIDAS Trusted Lists + OpenID Federation**.

!!! note "Kompatibilität in einem Satz"
    Protokoll- und Credential-Layer sind deckungsgleich (OID4VCI/VP, SD-JWT VC),
    swiyu ist bewusst EU-anschlussfähig — die Brüche liegen bei **Trust-Anker**
    (did:webvh vs. Trusted Lists), **Pflichtformat mdoc** und der **gegenseitigen
    Anerkennung** (nur per Staatsvertrag). Mehr: [EU-Vergleich](eu-vergleich.md).

Quellen: [European Digital Identity (EC)](https://digital-strategy.ec.europa.eu/en/faqs/qa-digital-identity) ·
[ARF](https://github.com/eu-digital-identity-wallet/eudi-doc-architecture-and-reference-framework)

!!! abstract "Platzhalter für Dein Material"
    Hier passt ergänzend: Vertrauensniveaus (QES/eID-LoA), Batch-Issuance,
    OCA-Kartenbilder, konkrete Aussteller-/Verifier-Beispiele.
