# Push-Up Buddy Tracker (PWA)

Diese App ist eine einfache Progressive Web App für täglichen Push-Up-Tracking mit Freund*innen.

## Funktionen

- Registrierung/Login mit E-Mail + Passwort via Firebase Authentication
- E-Mail-Bestätigung erforderlich
- Optionales 2FA mit Google Authenticator (TOTP)
- Tageswert per Plus/Minus erfassen
- Täglicher Fortschritt (heute vs. gestern)
- Cloud-Speicherung via Firestore
- Gemeinsame Ansicht aller Nutzer pro Tag
- Export als Excel (.xlsx)
- Teilen via SMS & WhatsApp

## Einrichtung

1. Firebase-Projekt erstellen.
2. In Firebase aktivieren:
   - Authentication (E-Mail/Passwort)
   - Firestore Database
3. In `index.html` den Block `firebaseConfig` mit echten Werten füllen.
4. Lokal starten, z. B.:

```bash
python3 -m http.server 8080
```

Dann im Browser öffnen: `http://localhost:8080`

## Firestore-Regeln (Startpunkt, anpassen!)

```txt
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{uid} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
    match /entries/{entryId} {
      allow read: if request.auth != null;
      allow write: if request.auth != null && request.resource.data.uid == request.auth.uid;
    }
  }
}
```

> Hinweis: Diese Demo speichert den TOTP-Secret in Firestore, damit die Funktion clientseitig läuft.
> Für Produktion sollte das Secret serverseitig gesichert und niemals im Klartext clientseitig verfügbar sein.
