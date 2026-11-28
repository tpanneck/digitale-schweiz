# EU-Vergleich

Die Schweiz ist **nicht** Teil des EU-/EUDI-Trust-Frameworks, baut aber bewusst auf
denselben offenen Standards. Die EU ist in mehreren Punkten **Vorlage, nicht Konkurrent**.

## Drei Säulen × CH / EU

| Säule | CH — Projekt / Träger / Stand | EU — Pendant |
|---|---|---|
| **Identität** | swiyu / staatliche E-ID · BJ + fedpol · Gesetz angenommen 28.9.2025, Sandbox live, **Produktionsstart offen** (Go-live „ab 2027"); Behörden-Login **AGOV** (BK/DTI, > 2 Mio. Konten) | **EUDI-Wallet** unter **eIDAS 2.0 (VO 2024/1183)**; jeder Mitgliedstaat stellt eine Wallet bereit (ARF) |
| **Handlungsfähigkeit** | **Lücke** — kein durchgängiges Vollmachts-/Mandats-Programm; Bausteine: AGOV-Business-Account (ab 2027), Zefix (papierbasiert), vLEI als Referenz | **„Powers of representation" / Mandates** im EUDI-Rahmen vorgesehen; PoA-Standardisierung offen (Vorbild AT) |
| **Zustellung** | **BEKJ / justitia.swiss** · Körperschaft Bund+Kantone · Gründung seit 1.10.2025, Vollbetrieb **geplant 1.7.2027**; heute **VeÜ-ZSSV** mit IncaMail/PrivaSphere | **(Q)ERDS** unter eIDAS + Baustein **eDelivery** (AS4, SMP/SML, Peppol) |

## Kompatibilität der Identitätsschicht

- **Gleiche Bausteine:** OID4VCI, OID4VP, SD-JWT VC, Token Status List (EU-ARF und swiyu).
- **Bewusste Abweichungen:** Trust-Anker **did:webvh** (CH) vs. **Trusted Lists + OpenID Federation** (EU); **mdoc** ist in der EU Pflichtformat, in CH nur Proximity.
- **Keine gegenseitige Anerkennung (noch):** CH ausserhalb EU/EWR; das E-ID-Gesetz ermächtigt den Bundesrat zu **völkerrechtlichen Anerkennungsverträgen**.
- **Internationale To-dos:** Trust-List-Brücke/Notifizierung, Format-Parität (mdoc), ARF-Konformität, Staatsvertrag.

**Gesamturteil:** teilweise kompatibel — am Protokoll-/Formatlayer interoperabel und
bewusst EU-anschlussfähig; harte Brüche an der Trust-List-/Anerkennungsschicht und beim
Pflichtformat mdoc, lösbar über Profil-Alignment plus bilaterale Notifizierung.

## Zustellung: EU als Vorlage

Für die Adressierung/Föderation über viele Provider bietet die EU eine **übernehmbare
Vorlage** (AS4 + SMP/SML + ETSI EN 319 522 + Trusted Lists) — statt sie neu zu erfinden.
Die **Rechtsvermutung** liefert eIDAS Art. 43 (QERDS), **symmetrisch und privat nutzbar**.

Quellen: [eIDAS Art. 43/44](https://www.legislation.gov.uk/eur/2014/910/article/43/data.html) ·
[DVO (EU) 2025/1944](https://eur-lex.europa.eu/eli/reg_impl/2025/1944) ·
[EU eDelivery](https://ec.europa.eu/digital-building-blocks/sites/spaces/DIGITAL/pages/887379945/eDelivery+Specifications) ·
[Peppol 4-Corner](https://e-rechnung-bund.de/en/faq/peppols-technical-solution-the-four-corner-model/)
