# Zustellung

**Nachweisbar zustellen — mit Frist, so dass die Gegenseite nicht sagen kann, sie
habe nichts bekommen.** Zwei Teilprobleme: *informieren* (technisch unlösbar,
juristisch über die **Zustellfiktion** aufgefangen) und *nachweisen*.

## CH: BEKJ / justitia.swiss (Justiz-Zustellung)

Das **BEKJ** (Bundesgesetz über die Plattformen für die elektronische Kommunikation
in der Justiz, verabschiedet 20.12.2024) schafft die zentrale Plattform
**justitia.swiss** (Projekt Justitia 4.0).

- Trägerschaft: **öffentlich-rechtliche Körperschaft** von **Bund + Kantonen** (Sitz Bern, mind. 18 Kantone).
- **Gründungsbestimmungen in Kraft seit 1.10.2025**; übrige **voraussichtlich 1.7.2027**; Obligatorium gestaffelt bis ~2032.
- Zuständig: **Bundesamt für Justiz (BJ)**.

Quelle: [bj.admin.ch/elektronische-kommunikation](https://www.bj.admin.ch/de/elektronische-kommunikation-mit-gerichten-und-behoerden)

## CH: VeÜ-ZSSV / anerkannte Zustellplattformen

Die **VeÜ-ZSSV (SR 272.1, Stand 1.4.2025)** regelt die elektronische Übermittlung in
Zivil-/Straf-/SchKG-Verfahren über **anerkannte Zustellplattformen** (Anerkennung durch
das **BJ**). Anerkannt: **IncaMail** (Schweizerische Post) und **PrivaSphere**.

- **Art. 11 Abs. 1:** *„Die Zustellung gilt im Zeitpunkt des Herunterladens … als erfolgt."*
- **Art. 11 Abs. 2:** beim nach persönlicher Identifikation eingerichteten Postfach gilt die Einschreiben-Fiktion **sinngemäss** (→ **7-Tage-Frist aus ZPO 138 Abs. 3 lit. a**).
- **Art. 2 Bst. g:** anerkannte Plattformen müssen **interoperieren** und ein **unentgeltliches Teilnehmerverzeichnis** bereitstellen — das Recht denkt also **mehrere interoperable Provider** bereits mit.
- Mit vollständigem BEKJ-Inkrafttreten **entfällt das bisherige Anerkennungsregime**.

Quellen: [Fedlex SR 272.1](https://www.lexfind.ch/tolv/204887/de) ·
[EJPD Kriterienkatalog](https://www.ejpd.admin.ch/dam/bj/de/data/staat/rechtsinformatik/e-uebermittlung/kriterienkatalog.pdf.download.pdf/kriterienkatalog-d.pdf)

## EU-Pendant: eIDAS (Q)ERDS + eDelivery

- **(Q)ERDS** (eIDAS Art. 3 Nr. 36/37, 43, 44): qualifizierter elektronischer
  Einschreibe-Zustelldienst mit **Rechtsvermutung** (Integrität, Versand, Empfang,
  Zeit) — **symmetrisch und privat nutzbar** (kommerzielle QTSP; Massenbeispiel Italien PEC→REM).
- **eDelivery** (4-Corner-Modell, **AS4**, **SMP/SML**): löst die **Empfänger-Adressierung
  über viele Provider** — lebendes Beispiel **Peppol**. Interop-Norm **ETSI EN 319 522**,
  Akkreditierung über **Trusted Lists** (eIDAS Art. 22).

!!! tip "Lücke und Chance"
    Die **Zustellung an die Wallet / Wallet-Abholauthentisierung** ist auch in der EU
    **nicht standardisiert** — hier kann die Schweiz führen. **swiyu-basierte
    Zustell-Piloten sind öffentlich keine bekannt.**

## Unser Beitrag: verifizierbare Zustellung auf swiyu

Ein eigener Entwurf behandelt genau diese Säule: **verifizierbare Zustellung als
offener, symmetrischer Standard auf der swiyu-Vertrauensschicht** — der Staat behält
seine zentrale Plattform, derselbe Mechanismus öffnet sich (über akkreditierte, aber
offene Provider) für private und kommerzielle Zustellung. „Wie E-Mail, nicht wie AOL."

!!! abstract "Platzhalter für Dein Material"
    Verweis/Einbettung des Konzeptpapiers und der Präsentation, die drei
    Betriebsmodelle (Peer-to-peer / akkreditierter Zeuge / Maschine-zu-Maschine),
    Sequenzdiagramm der Abholung (PlantUML), Stand des Prototyps.
