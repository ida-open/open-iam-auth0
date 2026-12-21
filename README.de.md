# Open IAM Auth0 Adapter

**Sprache:** [English](README.md)

## Was ist Open IAM Auth0 Adapter?

Der Open IAM Auth0 Adapter soll eine unabhängig veröffentlichbare Bibliothek
zur Provisionierung von Identitäten, Gruppen und Rollen in Auth0 über die
Management API v2 (REST) werden. Open IAM bestimmt Sollzustand, Freigaben,
Übernahme und Verifikation; der Adapter soll den öffentlichen Zielvertrag
`ProvisioningTarget` implementieren, ohne eigene Runtime, eigene Datenbank
oder Änderungen am Open-IAM-Kern. Anmeldung, MFA und Single Sign-on bleiben
Aufgabe von Auth0 und sind nicht Gegenstand dieses Adapters.

## Was kann ich heute tun?

Regeln dieser Sektion: ehrlicher Ist-Stand — was **jetzt** läuft, nicht was
geplant ist. Keine Erfolgsmeldung ohne lauffähigen Beleg.

Aktueller Stand: Das Lastenheft ist als Draft vorhanden; Adapter-Code,
ausgefüllte Technik- und Architektursichten sowie ADRs fehlen noch. Vorhanden
sind die Harness-Kommandos:

- `make help` listet die vorhandenen Make-Targets.
- `make baseline-verify` prüft die vendored Baseline `v7.2.0` netzlos auf
  Integrität und Vollständigkeit.
- `make environment-check` prüft die deklarierten Host-Werkzeuge gegen
  `tools/harness/environment-inventory.txt`.
- `make docs-check-host` prüft Doku-Referenzen, sobald `d-check` durch
  `make dcheck-fetch` bereitgestellt wurde.

## Warum Open IAM Auth0 Adapter?

Auth0 kann selbst Identity Provider sein; die Provisionierung aus Open IAM ist
davon unabhängig. Dieser Adapter soll Identitäten, Gruppen und Rollen über die
Management API v2 verwalten, ohne Anmeldung, MFA oder Single Sign-on zu
replizieren. Nicht freigegebene Connections, Gruppen und Rollen bleiben
unverändert.

## Kerngedanke

Open IAM bleibt führend für Sollzustand, Freigaben und Lebenszyklus; der
Adapter setzt ausschließlich die freigegebene Zielvorgabe um. Verwaltete Konten
werden über einen festen Schlüssel in `app_metadata` gekennzeichnet;
`user_metadata` bleibt unverändert, und Namensgleichheit allein führt nicht zur
Übernahme fremder Konten.

## Was macht es vertrauenswürdig?

- **Prozess:** [`AGENTS.md`](AGENTS.md) (Hard Rules), [`harness/README.md`](harness/README.md) (Source Precedence, Gates).
- **Verträge:** [`spec/lastenheft.md`](spec/lastenheft.md) (`LH-*`-IDs mit Akzeptanzkriterien); die technischen und architektonischen Sichten liegen in [`spec/specification.md`](spec/specification.md) und [`spec/architecture.md`](spec/architecture.md).
- **Gates:** `make baseline-verify` (Baseline-Integrität), `make environment-check` (Host-Werkzeuge), `make docs-check-host` (Doku-Referenzen) und `make gates` (Gesamtlauf); die Targets und ihre Voraussetzungen zeigt `make help`.
- **Auditierbarkeit:** Entscheidungen in `docs/plan/adr/`, Planung in `docs/plan/planning/`.
