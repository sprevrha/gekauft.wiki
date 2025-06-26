# Anforderungen an die Systemarchitektur – Umfrage-Webseite (MVP)

Dieses Dokument beschreibt die funktionalen und nicht-funktionalen Anforderungen an eine einfache Umfrage-Webanwendung, die als MVP realisiert werden soll.

---

## 1. Funktionale Anforderungen

| ID  | Beschreibung                                                                 | Status   | Verlinktes Issue |
|-----|------------------------------------------------------------------------------|----------|------------------|
| F1  | Die Webseite zeigt dem Nutzer eine Liste von Umfragefragen an.              | offen    | –                |
| F2  | Der Nutzer kann seine Antworten absenden.                                    | offen    | –                |
| F3  | Antworten werden serverseitig gespeichert.                                   | offen    | –                |
| F4  | Mehrfachteilnahme wird verhindert (z. B. per Cookie, IP oder reCAPTCHA).     | offen    | –                |
| F5  | Optional: Ergebnisse sind im CSV-Format exportierbar.                        | geplant  | –                |
| F6  | Optional: Ein Admin-Login erlaubt das Erstellen und Bearbeiten von Fragen.   | geplant  | –                |

---

## 2. Nicht-funktionale Anforderungen

| ID   | Beschreibung                                                                                      | Kategorie      | Status   | Verlinktes Issue |
|------|---------------------------------------------------------------------------------------------------|----------------|----------|------------------|
| NF1  | Die Antwortzeit pro Anfrage soll unter 1 Sekunde liegen.                                          | Performance    | offen    | –                |
| NF2  | Das System soll 10 gleichzeitige Nutzer problemlos bedienen können.                               | Skalierbarkeit | offen    | –                |
| NF3  | Die Anwendung muss über HTTPS erreichbar sein.                                                    | Sicherheit     | offen    | –                |
| NF4  | Es sollen Sicherheitsmaßnahmen gegen XSS und SQL-Injection vorhanden sein.                        | Sicherheit     | offen    | –                |
| NF5  | Die Nutzer sollen über die Datenspeicherung informiert werden und ihr Einverständnis geben.       | Datenschutz    | offen    | –                |
| NF6  | Das System soll modular aufgebaut und einfach erweiterbar sein.                                   | Wartbarkeit    | offen    | –                |
| NF7  | Die Ergebnisse sollen regelmäßig gesichert werden (Backups).                                      | Verfügbarkeit  | geplant  | –                |

---

## 3. Technologische Anforderungen

| ID   | Beschreibung                                                                 | Kategorie     | Status   | Verlinktes Issue |
|------|------------------------------------------------------------------------------|---------------|----------|------------------|
| T1   | Die App soll in HTML/CSS/JS oder mit einem Framework wie React umgesetzt werden. | Frontend      | geplant  | –                |
| T2   | Backend soll leichtgewichtig sein (Node.js, Flask, PHP).                    | Backend       | geplant  | –                |
| T3   | SQLite als initiale Datenbank, später auf PostgreSQL erweiterbar.           | Datenbank     | geplant  | –                |
| T4   | Einsatz von Google reCAPTCHA oder HCaptcha zur Botabwehr.                   | Sicherheit     | geplant  | –                |
| T5   | Admin-Login mit einfachem Passwortschutz.                                   | Authentifizierung | geplant | –              |

---

## 4. Rechtliche Anforderungen

| ID   | Beschreibung                                                                 | Kategorie        | Status   | Verlinktes Issue |
|------|------------------------------------------------------------------------------|------------------|----------|------------------|
| R1   | Datenschutzerklärung muss vorhanden und verlinkt sein.                      | DSGVO            | offen    | –                |
| R2   | Impressum muss auf der Webseite erreichbar sein.                            | Rechtliches      | offen    | –                |
| R3   | Erhobene Daten dürfen nicht länger als notwendig gespeichert werden.        | Datenminimierung | geplant  | –                |

---

## 5. UX/UI-Anforderungen (optional)

| ID   | Beschreibung                                                                 | Kategorie       | Status   | Verlinktes Issue |
|------|------------------------------------------------------------------------------|-----------------|----------|------------------|
| UX1  | Die Seite soll auf mobilen Geräten gut nutzbar sein (responsive design).     | Responsivität   | geplant  | –                |
| UX2  | Bei mehrseitiger Umfrage soll ein Fortschrittsbalken sichtbar sein.         | Usability       | geplant  | –                |
| UX3  | Die Seite soll grundlegende Barrierefreiheit gewährleisten.                 | Barrierefreiheit| geplant  | –                |

---

> Hinweis: Bitte Issues erstellen und hier verlinken, sobald Aufgaben daraus entstehen.
