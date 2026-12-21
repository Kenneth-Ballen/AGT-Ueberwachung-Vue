> **Status: inaktiv.** Letzte inhaltliche Änderung: 07.07.2025.

# Atemschutzüberwachung (Vue)

Entwurf einer Web-Oberfläche zur Atemschutzüberwachung bei der Feuerwehr. Nicht für echte Einsätze geprüft.

Laut Code kann die Oberfläche:

- Einsatz anlegen (Bearbeiter, Einsatzort, Notizen)
- Trupps erfassen: Truppführer, Truppmann 1 und optional Truppmann 2, jeweils mit Funkrufname
- Anfangsdruck und weitere Druckwerte eintragen und als Verlauf anzeigen
- Einsatzzeit je Trupp mitlaufen lassen, Status setzen (bereit, im Einsatz, Rückzug, beendet)

## Was fehlt

- Der Export-Knopf zeigt nur einen Hinweis.
- Alle Daten liegen im Arbeitsspeicher des Browsers und sind nach dem Neuladen weg.
- Das Backend ist die unveränderte ASP.NET-Vorlage (`/weatherforecast`), das Frontend ruft es nicht auf.
- Die Oberfläche nutzt Tailwind-Klassen, Tailwind selbst ist im Projekt aber nicht eingebunden.

## Aufbau

- `frontend/`: Vue 3, TypeScript, Vite, Pinia
- `backend/`: ASP.NET Core, .NET 9
- `AgtUeberwachung.sln`: Projektmappe

## Starten (ungeprüft)

```sh
cd frontend
npm install
npm run dev
```

Das Backend wird dafür nicht gebraucht. Es startet mit `dotnet run` im Ordner `backend`.

## Verwandtes Projekt

[AGTUeberwachug](https://github.com/Kenneth-Ballen/AGTUeberwachug) ist eine frühere Windows-Fassung zum selben Thema (VB.NET, 2022), ebenfalls inaktiv.
