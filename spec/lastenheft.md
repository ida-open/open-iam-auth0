# Lastenheft — Open IAM Auth0 Adapter

**Version:** 0.1.0

**Status:** Draft

**Datum:** 2026-12-18

<!--
**Version:** 0.1.0 (`Major.Minor.Patch`). Ab `Accepted` ist der Bump der
Fußabdruck des Change Requests; **welche Stelle** steigt, deklariert dein Repo
in `harness/conventions.md`.
-->

<!--
**Status:** Draft | In Review | Accepted — gilt dem **Dokument**, nicht der
einzelnen Anforderung. Vor `Accepted` frei änderbar, ohne Change Request, ohne
Historie-Zeile; ab `Accepted` ist jede Änderung eine Vertragsänderung.
-->

## 1. Zweck und Geltungsbereich

Open IAM Auth0 Adapter ist eine unabhängig veröffentlichbare Bibliothek zur Provisionierung von
Identitäten, Gruppen und Rollen in Auth0. Open IAM bestimmt Sollzustand, Freigaben, Übernahme und
Verifikation. Der Adapter setzt ausschließlich die freigegebene Zielvorgabe um und implementiert
den öffentlichen Zielvertrag (`ProvisioningTarget`); keine eigene Runtime, keine eigene
Datenbank, keine Änderungen am Kern.

Der Adapter adressiert Auth0 **als Provisionierungsziel** über die Management API v2 (REST).
Auth0 kann in derselben Installation zusätzlich als Identity Provider über den generischen
OIDC-Adapter des Frameworks dienen; Anmeldung, MFA und Single Sign-on sind Aufgabe Auth0s und
**nicht** Gegenstand dieses Lastenhefts.

Bezugsgrundlage: <https://github.com/ida-open/open-iam> (SPEC-137, SPEC-138, SPEC-139, SPEC-140,
SPEC-141, SPEC-150, SPEC-156, ADR-0018; LH-FA-46 Bestandsaufnahme der Zielsysteme und verwaiste
Konten).

**Geltungsbereich im Ziel:**

- Ein Auth0-**Tenant** je Zielbindung. Ein Auth0-Tenant ist kein Open-IAM-Mandant; die Mandanten
  der Open-IAM-Installation gehören zu deren Datenhaltung, welchen ein Auftrag meint, trägt der
  Aufruf.
- Konten werden nur in Verbindungen (Connections) der Positivliste angelegt und verwaltet;
  andere Verbindungen bleiben unberührt.
- Physisches Löschen ist nicht vorgesehen.

## 2. Stakeholder

| Stakeholder                | Erwartung                               |
| -------------------------- | --------------------------------------- |
| Maintainer                 | Unabhängige Releases                    |
| IAM-Betreiber              | Sichere, überprüfbare Provisionierung   |
| Auth0-Administrator        | Delegierte Rechte und geschützte Konten |
| Sicherheitsverantwortliche | Keine unkontrollierte Rechtevergabe     |

## 3. Funktionale Anforderungen

<!--
Regeln dieser Sektion: ID-Schema `LH-FA-<NN>`. Jede Anforderung trägt drei
Pfade — Happy · Boundary · Negative — plus Out-of-Scope. Eine Anforderung,
deren Bedarf ersatzlos entfällt, wird nicht gelöscht, sondern trägt den
Vermerk *zurückgezogen* im Titel; die Nummer bleibt vergeben.
-->

### LH-FA-01 — Einbindung als Provisionierungsziel

**Beschreibung:** Der Adapter implementiert den öffentlichen Zielvertrag ohne Änderungen am Kern.

**Akzeptanzkriterien:**

- **Happy Path:** Given kompatible Komposition, when ein Ziel registriert wird, then ist der
  Zieltyp `auth0` verfügbar.
- **Boundary:** Given mehrere Zielbindungen auf verschiedene Auth0-Tenants, when Aufträge
  ausgeführt werden, then bleiben Sitzungen und Bestände getrennt.
- **Negative:** Given inkompatible Management-API-Version, when die Bindung geprüft wird, then
  wird der Adapter nicht freigegeben.

**Out-of-Scope:** Kernänderungen; ein Auth0-IdP-Verbund über dieses Artefakt.

### LH-FA-02 — Betreiberbindung, Tenant und Zugang

**Beschreibung:** Zugriffe erfolgen ausschließlich über freigegebene Gegenstellen und delegierte
technische Rechte. Die Zielbindung nennt Tenant-Region und -Domäne sowie die technische
Identität; die technische Identität ist eine eigene Machine-to-Machine-Anwendung mit
Client-Credentials und geringstmöglicher Berechtigung an der Management API; ein Token mit
globalen Rechten ist unzulässig.

**Akzeptanzkriterien:**

- **Happy Path:** Given gültige Bindung, when ein Auftrag ausgeführt wird, then wird nur der
  gebundene Tenant angesprochen.
- **Boundary:** Given ablaufendes Access Token, when es erneuert wird, then erfolgt die Erneuerung
  allein bei der gebundenen Gegenstelle.
- **Negative:** Given ungültige Client-Credentials oder abgelaufenes Token ohne Erneuerung, when
  ein Schreiben verlangt wird, then werden keine Änderungen durchgeführt.

**Out-of-Scope:** Verwaltung der Auth0-Tenant-Administratoren; Verwaltung der
Machine-to-Machine-Anwendung selbst.

### LH-FA-03 — Abbildungsprüfung

**Beschreibung:** Nicht unterstützte Objektarten, Attribute und Zuordnungen werden vor Ausführung
abgelehnt.

**Akzeptanzkriterien:**

- **Happy Path:** Given gültige Benutzerabbildung, when `checkMapping` aufgerufen wird, then wird
  sie ohne Netzwerk geprüft.
- **Boundary:** Given ein Grenzfall, when der Vertrag ausgeführt wird, then bleiben fehlende
  optionale Felder unverändert.
- **Negative:** Given ein Schutzfall, when er erkannt wird, then erzeugen gesperrte Felder
  (Passwort, MFA-Faktoren, Identitäten aus Enterprise- oder Sozialverbünden) Verstöße mit
  Feldpfad.

**Out-of-Scope:** beliebige API-Endpunkte; Actions, Triggers, Rules und Hooks; Connection-Definitionen.

### LH-FA-04 — Istzustand und Kontenidentifikation

**Beschreibung:** Konten werden eindeutig identifiziert; Namenswiederverwendung darf keine
fremden Konten übernehmen. Stabile Kennung ist die `user_id` des Kontos; E-Mail und `username`
sind Abgleichsmerkmale, nicht Identität.

**Akzeptanzkriterien:**

- **Happy Path:** Given verwaltetes Konto, when `readState` aufgerufen wird, then werden
  Kennungen, Zustand und Differenzen geliefert.
- **Boundary:** Given geänderte E-Mail oder geänderter `username`, when der Vorab-Abgleich läuft,
  then wird das Konto über die stabile Kennung erkannt.
- **Negative:** Given mehrdeutige Treffer im Vorab-Abgleich, when geschrieben werden soll, then
  findet kein Schreiben statt.

**Out-of-Scope:** automatische Übernahmeentscheidung.

### LH-FA-05 — Kontenanlage und Attributpflege

**Beschreibung:** Der Adapter legt Konten gemäß Auftrag in einer Connection der Positivliste an
und setzt erlaubte Attribute (E-Mail, Name und weitere freigegebene Profilfelder;
`email_verified` und `user_metadata` bleiben unberührt). Andere Connections bleiben unberührt.

**Akzeptanzkriterien:**

- **Happy Path:** Given freigegebener Anlageauftrag, when `apply` ausgeführt wird, then entsteht
  genau das verlangte Konto in der freigegebenen Connection des gebundenen Tenants.
- **Boundary:** Given erneuter Auftrag für dasselbe Konto, when er erneut ausgeführt wird, then
  entsteht kein zweites Konto.
- **Negative:** Given fehlender Eigentumsnachweis oder Connection außerhalb der Positivliste,
  when ein fremdes Konto betroffen wäre, then verhindert der Adapter die Änderung.

**Out-of-Scope:** Passwortvergabe, MFA-Faktoren, Verifikation von E-Mail-Adressen, Änderung von
Identitäten aus Enterprise- oder Sozialverbünden; die technische Identität des Adapters richtet
die Einrichtung der Zielumgebung ein.

### LH-FA-06 — Aktivierung und Deaktivierung

**Beschreibung:** Der Adapter setzt den verlangten Kontenzustand über das `blocked`-Kennzeichen
um; der Lebenszyklus (Eintritt, Sperre, Austritt) bleibt Sache von Open IAM.

**Akzeptanzkriterien:**

- **Happy Path:** Given verwaltetes aktives Konto, when `DISABLED` verlangt wird, then wird es
  gesperrt.
- **Boundary:** Given bereits gesperrtes Konto, when derselbe Auftrag wiederholt wird, then
  erfolgt kein unnötiger Schreibzugriff.
- **Negative:** Given geschütztes Konto, when es nicht auf der Positivliste geführt wird, then
  wird es nicht geändert.

**Out-of-Scope:** physisches Löschen; sofortige Beendigung bestehender Sitzungen, Token und
Refresh-Token.

### LH-FA-07 — Gruppenzuordnungen

**Beschreibung:** Direkte Benutzerzuordnungen zu bestehenden freigegebenen Gruppen werden
abgeglichen (Gruppen-API).

**Akzeptanzkriterien:**

- **Happy Path:** Given freigegebene Gruppe, when eine Zuordnung verlangt wird, then wird die
  direkte Mitgliedschaft hergestellt.
- **Boundary:** Given nicht verwaltete Gruppen, when der Abgleich läuft, then bleiben sie
  unverändert.
- **Negative:** Given privilegierte oder nicht freigegebene Gruppe, when sie betroffen wäre, then
  wird sie nicht verändert.

**Out-of-Scope:** Anlage und Pflege von Gruppen selbst, soweit nicht freigegeben; Ableitung
indirekter Rechte aus verschachtelten Gruppen.

### LH-FA-08 — Rollen-Zuweisung

**Beschreibung:** Dem Konto freigegebene Rollen werden über die Rollen-API gesetzt (Zuweisung
und Entzug). Rollen und deren Permissions stehen in der Positivliste; Permissions selbst werden
nicht verändert.

**Akzeptanzkriterien:**

- **Happy Path:** Given freigegebene Rolle, when die Zuweisung verlangt wird, then erhält das
  Konto genau diese Rolle.
- **Boundary:** Given bereits konforme Zuweisung, when derselbe Auftrag wiederholt wird, then
  erfolgt kein unnötiger Schreibzugriff.
- **Negative:** Given Rolle außerhalb der Positivliste oder fremde Rolle, when sie verlangt
  wird, then wird der Auftrag abgewiesen.

**Out-of-Scope:** Anlegen und Ändern von Rollen, Permissions und APIs im Ziel.

### LH-FA-09 — Bestandsaufnahme

**Beschreibung:** Konten und Gruppen im vereinbarten Geltungsbereich werden vollständig und ohne
Schreibzugriff aufgezählt; verwaiste Konten sind erkennbar.

**Akzeptanzkriterien:**

- **Happy Path:** Given mehrere Konten, when `listAccounts` aufgerufen wird, then werden alle
  Konten gemäß Seitenvertrag geliefert (Auth0-Paginierung).
- **Boundary:** Given leerer Bestand, when er aufgezählt wird, then wird er von einem Fehler
  unterschieden.
- **Negative:** Given abgeschnittenes Suchergebnis, when es erkannt wird, then wird es nicht als
  vollständig ausgegeben.

**Out-of-Scope:** Inventarisierung von Actions, Triggers, Connections, Anwendungen und APIs.

### LH-FA-10 — Sichere Auftragsausführung

**Beschreibung:** Jeder Schreibschritt respektiert die Freigabe und Sperren der ApplySession.

**Akzeptanzkriterien:**

- **Happy Path:** Given freigegebener Auftrag, when ein Schreibschritt ansteht, then wird die
  Sitzung vor dem Schreiben geprüft.
- **Boundary:** Given STOP nach Teilerfolg, when die Sitzung unterbrochen wird, then werden keine
  weiteren Änderungen ausgeführt.
- **Negative:** Given unbekannter Ausgang, when er eintritt, then führt er nicht zu blindem
  Wiederholen.

**Out-of-Scope:** eigene Auftragswarteschlange.

### LH-FA-11 — Fehler, Ratenlimits und Schutzgrenzen

**Beschreibung:** Fehler werden vertragsgemäß klassifiziert; geschützte Konten, Gruppen und
Rollen bleiben unberührt. HTTP-Statuscodes und Auth0-Fehlermeldungen werden auf die Fehlercodes
des Vertrags abgebildet, ohne Secrets oder interne Angaben weiterzugeben. Rate-Limits der
Management API werden erkannt (Status 429 mit Reset-Angabe), die Antwort wirkt im Auftrag als
vorübergehender Fehler; eigenmächtige Endlos-Wiederholungen sind unzulässig.

**Akzeptanzkriterien:**

- **Happy Path:** Given HTTP-Fehler, when eine Antwort ausgewertet wird, then wird ein bereinigter
  Vertragsfehler geliefert.
- **Boundary:** Given Teilerfolg eines Auftrags, when er gemeldet wird, then wird er nicht als
  vollständiger Erfolg gemeldet.
- **Negative:** Given Timeout nach dem Schreiben oder 429 mitten im Auftrag, when es eintritt,
  then wird es als vorübergehender oder unbekannter Ausgang behandelt, nie als stiller Verlust.

**Out-of-Scope:** eigene Freigabe- oder Lebenszykluslogik; eigene Ratenlimit-Strategie des
Kerns.

### LH-FA-12 — Metadaten und Ownership-Kennzeichnung

**Beschreibung:** Der Adapter kennzeichnet von Open IAM verwaltete Konten über einen festen
Schlüssel im `app_metadata`, damit der Eigentumsnachweis (LH-FA-05) und der Bestandsabgleich ohne
Annahmen über Namensräume funktionieren. Der Schlüssel ist fest, die Werte stammen aus dem
Auftrag; `user_metadata` bleibt unberührt. Gruppen und Rollen tragen keine eigene Kennzeichnung;
ihre Zugehörigkeit zu Open IAM ergibt sich aus der Positivliste der Zielbindung.

**Akzeptanzkriterien:**

- **Happy Path:** Given verwaltetes Konto, when es angelegt wird, then trägt es die
  Eigentums-Merkmale.
- **Boundary:** Given Konto ohne Merkmale mit gleichem Namen, when der Vorab-Abgleich läuft,
  then wird es als fremd behandelt.
- **Negative:** Given widersprüchliche oder fremde Merkmale, when sie gelesen werden, then führt
  das Schreiben nicht zur Übernahme.

**Out-of-Scope:** beliebige, vom Kunden frei konfigurierbare Metadatenfelder im Ziel.

## 4. Nichtfunktionale Anforderungen und Randbedingungen

### LH-QA-01 — Sicherheit

**Anforderung:** TLS mit Hostprüfung; delegierte Rechte, keine globalen Admin-Zugangsdaten.

**Nachweis:** Negativtests für Zertifikat, fremde Gegenstelle und geschützte Objekte.

### LH-QA-02 — Mandantentrennung

**Anforderung:** Keine gemeinsam genutzten Sitzungen oder personenbezogenen Logs.

**Nachweis:** Zwei Bindungen und Logprüfung.

### LH-QA-03 — Ressourcenlimits und Ratenlimits

**Anforderung:** Begrenzte Antwortgrößen, Laufzeiten und Bestände; Rate-Limits der Management
API werden respektiert und gemeldet.

**Nachweis:** Grenztests mit 429-Antworten; konkrete Abnahmewerte vor Freigabe festlegen.

### LH-QA-04 — Vertragskompatibilität

**Anforderung:** Öffentliche API und Ziel-Port-Contract-Testkit (`open-iam-testing`) verwenden.

**Nachweis:** Alle anwendbaren TGT-CT-Fälle der Vertrags- und Isolationsfälle bestehen.

### LH-QA-05 — Reale Integrationstests

**Anforderung:** Reproduzierbare Tests gegen einen dedizierten Auth0-Test-Tenant mit synthetischen
Konten; Anlage, Sperre, Gruppen, Rollen und Wiederholung gegen den echten Tenant prüfen, analog
`make keycloak-e2e-embedded`. Zugangsdaten des Test-Tenants ausschließlich über den Secret-Port.

**Nachweis:** E2E-Lauf gegen den gepinnten Test-Tenant mit dokumentierter Kontenbasis.

### LH-QA-06 — Dokumentation

**Anforderung:** Bindung, Rechte, API-Versionen, Grenzen, Ratenlimit-Verhalten und Wiederanlauf
dokumentieren.

**Nachweis:** Integration anhand Anleitung nachvollziehen.

### LH-QA-07 — Redaction und Bedrohungsregister

**Anforderung:** Kein Secret, Token oder interne Fehlermeldung des Ziels in Logs, Audit oder
Berichten; Eintrag im Bedrohungsregister der Provisionierungsziele mit den Risiken von
Client-Credentials, Tenant-Grenzen, Ratenlimit-Erschöpfung und Metadaten-Spoofing.

**Nachweis:** Log- und Auditprüfung; Register-Sicht.

### LH-RB-01 — Library-First

**Anforderung:** Keine eigene Runtime, Datenbank oder Kernänderung.

**Nachweis:** Abhängigkeitsprüfung.

### LH-RB-02 — Lizenz

**Anforderung:** MIT für eigenständigen Adapter vorgesehen.

**Nachweis:** Lizenzprüfung aller Abhängigkeiten.

### LH-RB-03 — Schnittstelle

**Anforderung:** Auth0 Management API v2 (REST) als Kandidat; Authentisierung über
Client-Credentials der Machine-to-Machine-Anwendung; Zugangsdaten ausschließlich über den
Secret-Port, nie aus Quelltext oder Repository.

**Nachweis:** API-Vertrag und unterstützte Auth0-API-Version vor Freigabe bestätigen.

### LH-RB-04 — Rechte im Ziel

**Anforderung:** Die Machine-to-Machine-Anwendung erhält nur die geringstmöglichen Berechtigungen
für Benutzer-, Gruppen- und Rollenverwaltung; die Positivliste für Connections, Rollen, Gruppen
und Konten ist Bestandteil der Zielbindung.

**Nachweis:** Prüfung der erteilten Berechtigungen gegen die Positivliste; Negativtest mit
überhöhten Rechten.

### LH-RB-05 — Abgrenzung SCIM und Provisionierungs-API

**Anforderung:** Nutzt die Komposition einen SCIM- oder Auth0-Provisionierungs-Zugang gegen
denselben Tenant, dürfen beide Zielbindungen dasselbe Ziel nicht gleichzeitig für dieselbe
Objektart führen.

**Nachweis:** Doppelbindung im Test abgewiesen.

## 5. Globale Out-of-Scope-Punkte

Anmeldung, MFA und Single Sign-on in Auth0 (IdP-Rolle; der generische OIDC-Adapter des
Frameworks prüft nur Token), Passwortvergabe, Verwaltung von Actions, Triggers, Rules, Hooks,
Connections, Anwendungen, APIs und Tenant-Einstellungen, Branding, Auditing auf Auth0-Seite,
Benutzeroberflächen, physisches Löschen, Quelladapter.

## 6. Glossar

- **Auth0:** Identitätsplattform (SaaS) mit Tenants, Verbindungen, Rollen und Gruppen.
- **ProvisioningTarget:** Öffentlicher Driven Port von Open IAM.
- **Tenant:** Auth0-Verwaltungseinheit; kein Open-IAM-Mandant.
- **Connection:** Auth0-Verbindung (Datenbank, Enterprise, Sozialverbund), die ein Konto führt.
- **`user_id`:** stabile Kennung eines Kontos im Tenant.
- **`app_metadata`:** vom Besitzer verwaltetes Metadatenfeld eines Kontos; `user_metadata` ist
  dagegen benutzerverwaltet und bleibt unberührt.
- **Machine-to-Machine-Anwendung:** technische Identität mit Client-Credentials.
- **Positivliste:** Ausschließlich durch die Abbildung verwaltete Zuordnungen.

## 7. Historie

<!--
Ab Status `Accepted` ist jede Änderung an diesem Dokument eine Vertragsänderung;
sie entsteht nur aus einem Change Request. Fußabdruck pro angenommenem CR:
Version-Bump oben plus eine Zeile hier, mit dem CR unter „Verweis".
-->

