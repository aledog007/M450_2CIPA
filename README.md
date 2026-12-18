# M450_2CIPA – IPA Criteria Calculator

Webapplikation zum Nachführen der erfüllten Anforderungen pro IPA-Kriterium (Kriterienkatalog QV BiVo2021 v1.4).
Aus den abgehakten Anforderungen berechnet das Backend die **Gütestufe (0–3)** pro Kriterium und daraus die **mutmassliche Note** für Teil 1 und Teil 2.

> Projekt im Rahmen von **Modul 450 (Testen)** und **Modul 324 (DevOps)**.

---

## Inhalt

- [Technologien](#technologien)
- [Architektur](#architektur)
- [Funktionalität](#funktionalität)
- [Authentifizierung](#authentifizierung)
- [Datenmodell](#datenmodell)
- [Kriterien als JSON](#kriterien-als-json)
- [Notenberechnung](#notenberechnung)
- [REST-API](#rest-api)
- [Projektstruktur](#projektstruktur)
- [Setup & Start](#setup--start)
- [Tests (M450)](#tests-m450)
- [CI/CD (M324)](#cicd-m324)
- [Team](#team)

---

## Technologien

| Schicht        | Technologie                                                        |
|----------------|--------------------------------------------------------------------|
| Frontend       | **Next.js** (React, TypeScript)                                    |
| Backend        | **Java 21, Spring Boot 3** (Spring Web, Spring Security, Validation) |
| Persistenz     | **Hibernate / Spring Data JPA** – keine handgeschriebenen SQL-Queries |
| Datenbank      | **PostgreSQL**                                                     |
| Auth           | **JWT** (Login mit Benutzername/Passwort, Passwort-Hash mit BCrypt) |
| Build          | Maven (Backend), npm (Frontend)                                    |
| Container      | Docker / Docker Compose                                            |
| CI             | GitHub Actions                                                     |

Datenbankzugriffe laufen ausschliesslich über JPA-Entities und Spring-Data-Repositories (abgeleitete Query-Methoden wie `findByUserId(...)`). Das Schema wird von Hibernate erzeugt (`ddl-auto=update` in der Entwicklung).

## Architektur

```
┌──────────────┐   HTTP/JSON + JWT   ┌──────────────────┐   JPA/Hibernate   ┌──────────────┐
│   Browser    │ ──────────────────▶ │  Spring Boot API │ ────────────────▶ │  PostgreSQL  │
│  (Next.js)   │ ◀────────────────── │  :8080           │ ◀──────────────── │  :5432       │
└──────────────┘                     └──────────────────┘                   └──────────────┘
   :3000                               liest criteria/*.json
```

- **Frontend** zeigt Kriterien an, Anforderungen abhaken, Notizen erfassen, Auswertung anzeigen.
- **Backend** liefert die Kriterien aus der JSON-Datei, speichert den Fortschritt in der DB und berechnet Gütestufen und Noten.
- **Datenbank** speichert Benutzer, Personendaten und Fortschritt.

## Funktionalität

1. **Login / Registrierung** – einfacher Benutzer-Login (JWT).
2. **Personendaten erfassen** – Name, Vorname, Thema der Arbeit, Abgabedatum (in der DB gespeichert).
3. **Kriterien anzeigen** – das Frontend holt die Kriterien (ID, Titel, Leitfrage, Anforderungen, Gütestufen) vom Backend.
4. **Fortschritt erfassen** – Anforderungen pro Kriterium abhaken und eine Notiz hinterlegen (z. B. «was noch fehlt»). Wird über das Backend in der DB gespeichert.
5. **Auswertung** – das Backend berechnet:
   - die Gütestufe (0–3) pro Kriterium
   - die mutmassliche Note für **Teil 1** und **Teil 2**
   - die gewichtete mutmassliche Gesamtnote

## Authentifizierung

Wir nutzen **JWT** (stateless), weil das gut zur Trennung Frontend/Backend passt:

1. `POST /api/auth/register` – Benutzer anlegen (Passwort wird mit BCrypt gehasht).
2. `POST /api/auth/login` – liefert ein signiertes JWT (z. B. 8 h gültig).
3. Das Frontend sendet das Token bei jedem Request im Header `Authorization: Bearer <token>`.
4. Ein Spring-Security-Filter validiert das Token; jeder Benutzer sieht nur **seine eigenen** Daten.

Der JWT-Secret-Key kommt aus der Umgebungsvariable `JWT_SECRET` und wird **nicht** ins Repo committet.

## Datenmodell

```
User (1) ───── (1) Candidate (1) ───── (n) CriterionProgress (1) ───── (n) RequirementCheck
```

| Entity                | Felder                                                                |
|-----------------------|-----------------------------------------------------------------------|
| `User`                | id, username (unique), passwordHash                                   |
| `Candidate`           | id, firstName, lastName, topic, dueDate, user                         |
| `CriterionProgress`   | id, criterionId (z. B. `C02`), note, candidate                        |
| `RequirementCheck`    | id, requirementNumber, fulfilled, criterionProgress                   |

Die Kriterien selbst liegen **nicht** in der DB, sondern als JSON im Backend (`criteria/criteria.json`). Die DB speichert nur die Referenz (`criterionId`) und den Fortschritt.

## Kriterien als JSON

Die Kriterien werden ausserhalb der Applikation aus dem PDF in JSON übertragen. Gestartet wird mit **3 Kriterien** (je eines aus A, aus B/C/G/H und aus Doc).

Da die Regeln für die Gütestufen je nach Kriterium unterschiedlich sind (z. B. «4 oder 5 Punkte», «nur 3 Punkte», «Punkt 2 und drei weitere»), steht pro Gütestufe die Mindestanzahl erfüllter Anforderungen und optional Pflichtpunkte im JSON:

```json
{
  "id": "C02",
  "part": 1,
  "title": "Datenmodelle entwickeln",
  "guidingQuestion": "Wie wird ein Datenmodell entwickelt?",
  "requirements": [
    { "number": 1, "text": "Es wurde eine geeignete Datenmodellierungsmethodik gewählt, die Wahl wurde sinnvoll begründet." },
    { "number": 2, "text": "In der Umsetzung des Datenmodells wurden die spezifischen Geschäftsanforderungen korrekt widerspiegelt." },
    { "number": 3, "text": "Die Grundsätze der Normalisierung wurden sinnvoll angewandt." },
    { "number": 4, "text": "Das Datenmodell ist flexibel und skalierbar." },
    { "number": 5, "text": "Das Datenmodell ist ausreichend dokumentiert." },
    { "number": 6, "text": "Die Performanceanforderungen sind dokumentiert und es wurde ihnen entsprochen." }
  ],
  "qualityLevels": [
    { "level": 3, "minFulfilled": 6, "description": "Alle Punkte sind erfüllt." },
    { "level": 2, "minFulfilled": 4, "description": "Vier oder fünf Punkte sind erfüllt." },
    { "level": 1, "minFulfilled": 2, "description": "Zwei oder drei Punkte sind erfüllt." },
    { "level": 0, "minFulfilled": 0, "description": "Weniger als zwei Punkte sind erfüllt." }
  ]
}
```

Optional: `"requiredRequirements": [2]` bei einer Gütestufe, wenn ein bestimmter Punkt zwingend erfüllt sein muss.

## Notenberechnung

**Gütestufe pro Kriterium:** die höchste Stufe, deren `minFulfilled` (und allfällige Pflichtpunkte) erfüllt ist.

**Note pro Teil** (Schweizer Notenskala 1–6):

```
Note = (erreichte Punkte / maximale Punkte) × 5 + 1      → gerundet auf 0.1
```

- erreichte Punkte = Summe der Gütestufen aller Kriterien des Teils
- maximale Punkte = Anzahl Kriterien × 3

| Teil   | Kriterien                                       | Gewicht |
|--------|-------------------------------------------------|---------|
| Teil 1 | Ausführung und Resultat (HKB A–H)               | 50 %    |
| Teil 2 | Dokumentation (Doc)                             | 20 %    |
| –      | Präsentation & Fachgespräch (F&P) – nicht Teil dieses Projekts | 30 % |

**Mutmassliche Gesamtnote** (ohne F&P): `(Teil1 × 50 + Teil2 × 20) / 70`

Beispiel: Teil 1 = 32 / 48 Punkte → 32/48 × 5 + 1 = **4.3**

## REST-API

Alle Endpunkte ausser `/api/auth/**` benötigen ein gültiges JWT.

| Methode | Pfad                                   | Beschreibung                                 |
|---------|----------------------------------------|----------------------------------------------|
| POST    | `/api/auth/register`                   | Benutzer registrieren                        |
| POST    | `/api/auth/login`                      | Login, liefert JWT                           |
| GET     | `/api/candidate`                       | Eigene Personendaten lesen                   |
| PUT     | `/api/candidate`                       | Personendaten erfassen / ändern              |
| GET     | `/api/criteria`                        | Alle Kriterien (aus JSON)                    |
| GET     | `/api/progress`                        | Eigener Fortschritt aller Kriterien          |
| PUT     | `/api/progress/{criterionId}`          | Abgehakte Anforderungen + Notiz speichern    |
| GET     | `/api/evaluation`                      | Gütestufen pro Kriterium + Noten Teil 1/2    |

Beispiel-Antwort `GET /api/evaluation`:

```json
{
  "criteria": [
    { "criterionId": "A01", "part": 1, "fulfilled": 4, "total": 5, "qualityLevel": 2 },
    { "criterionId": "C02", "part": 1, "fulfilled": 6, "total": 6, "qualityLevel": 3 },
    { "criterionId": "Doc01", "part": 2, "fulfilled": 2, "total": 4, "qualityLevel": 1 }
  ],
  "part1": { "points": 5, "maxPoints": 6, "grade": 5.2 },
  "part2": { "points": 1, "maxPoints": 3, "grade": 2.7 },
  "estimatedGrade": 4.5
}
```

## Projektstruktur

```
.
├── backend/                     # Spring Boot (Maven)
│   ├── src/main/java/.../
│   │   ├── auth/                # JWT-Filter, SecurityConfig, AuthController
│   │   ├── candidate/           # Entity, Repository, Service, Controller
│   │   ├── criteria/            # Laden der JSON-Kriterien
│   │   ├── progress/            # Fortschritt (Entities, Repository, Controller)
│   │   └── evaluation/          # Gütestufen- und Notenberechnung
│   ├── src/main/resources/
│   │   ├── application.yml
│   │   └── criteria/criteria.json
│   └── src/test/java/...        # Unit- & Integrationstests
├── frontend/                    # Next.js
│   ├── app/                     # Seiten: login, profil, kriterien, auswertung
│   ├── components/
│   └── lib/api.ts               # API-Client mit JWT
├── docs/
│   ├── board/                   # tägliche Screenshots des Storyboards
│   └── KI-Nutzung.md            # Dokumentation der KI-Nutzung
├── docker-compose.yml
└── .github/workflows/ci.yml
```

## Setup & Start

### Voraussetzungen

- Java 21, Maven
- Node.js 20+
- Docker

### 1. Datenbank starten

```bash
docker compose up -d db
```

### 2. Backend

```bash
cd backend
export DB_URL=jdbc:postgresql://localhost:5432/ipa
export DB_USER=ipa
export DB_PASSWORD=ipa
export JWT_SECRET=<mind. 32 Zeichen langer Secret>
./mvnw spring-boot:run
```

Läuft auf `http://localhost:8080`.

### 3. Frontend

```bash
cd frontend
npm install
echo "NEXT_PUBLIC_API_URL=http://localhost:8080" > .env.local
npm run dev
```

Läuft auf `http://localhost:3000`.

### Alles mit Docker

```bash
docker compose up --build
```

## Tests (M450)

| Ebene                | Werkzeug                                   | Was wird getestet                                  |
|----------------------|--------------------------------------------|----------------------------------------------------|
| Unit (Backend)       | JUnit 5, Mockito                           | Gütestufen- und Notenberechnung, Services          |
| Integration (Backend)| Spring Boot Test, MockMvc, Testcontainers (PostgreSQL) | Controller, Repositories, JWT-Security   |
| Unit (Frontend)      | Vitest / Jest, React Testing Library       | Komponenten (Checkbox-Liste, Auswertung)           |
| End-to-End           | TestCafe                                   | Login → Anforderung abhaken → Note wird angezeigt  |

Fokus: Die Berechnungslogik (`evaluation`) wird mit Grenzwerten getestet (z. B. 0 / 1 / 2 / alle Punkte erfüllt, Pflichtpunkte, leere Kriterienliste).

```bash
cd backend && ./mvnw test        # Unit- & Integrationstests Backend
cd frontend && npm test          # Unit-Tests Frontend
cd frontend && npm run test:e2e  # E2E mit TestCafe (App muss laufen)
```

## CI/CD (M324)

GitHub Actions Pipeline (`.github/workflows/ci.yml`), läuft bei jedem Push und Pull Request:

| # | Job              | Inhalt                                                                                   |
|---|------------------|------------------------------------------------------------------------------------------|
| 1 | **Unit-Tests**   | Backend: `./mvnw verify` (JUnit, Mockito, Testcontainers) · Frontend: `npm ci && npm run lint && npm test` |
| 2 | **Security-Check** | Abhängigkeiten und Code prüfen: `npm audit`, Trivy-Scan (Dateisystem + Docker-Images), keine Secrets im Code |
| 3 | **Build**        | Docker-Images für Backend und Frontend bauen                                             |
| 4 | **E2E-Tests**    | App mit `docker compose` starten und TestCafe-Tests (Headless Chrome) gegen die laufende App ausführen |
| 5 | **Push zu GHCR** | Nur auf `main`: Images nach `ghcr.io/<owner>/m450_2cipa-backend` und `-frontend` pushen (Tags: `latest` und Commit-SHA) |

Schlägt ein Job fehl, laufen die folgenden Jobs nicht. Der Push auf die GitHub Container Registry (GHCR) nutzt das eingebaute `GITHUB_TOKEN` (Berechtigung `packages: write`), es braucht kein zusätzliches Secret.

`main` ist geschützt; Änderungen laufen über Feature-Branches und Pull Requests.

## Team

| Name      |
|-----------|
| Alessio   |
| Samuel    |
| Sebastian |
