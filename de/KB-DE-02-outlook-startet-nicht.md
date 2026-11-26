# KB-DE-02 – Outlook startet nicht oder stürzt ab

| ID | Zielgruppe | Zuletzt geprüft | Verantwortlich |
|---|---|---|---|
| KB-DE-02 | Alle Mitarbeitenden | 2026-11-20 | IT-Service-Desk |

**Gilt für:** Outlook (Microsoft 365) unter Windows 11 · **Dauer:** 5–15 Minuten

## Problem
Outlook öffnet sich kurz und schließt sich wieder, bleibt bei „Profil wird geladen" hängen oder zeigt *„Microsoft Outlook kann nicht gestartet werden"*.

## Sofort weiterarbeiten
Ihre E-Mails liegen sicher in der Cloud. Öffnen Sie im Browser **outlook.office.com** und melden Sie sich wie gewohnt an. Dort sehen Sie alle E-Mails und Termine.

## Lösung 1: Neustart
1. Speichern Sie Ihre Arbeit und starten Sie den PC über **Start › Ein/Aus › Neu starten** neu.
2. Öffnen Sie Outlook erneut.

## Lösung 2: Outlook im abgesicherten Modus starten
1. Drücken Sie **Windows-Taste + R**.
2. Geben Sie `outlook.exe /safe` ein und klicken Sie auf **OK**.
   → Startet Outlook jetzt? Dann stört vermutlich ein Add-In. Bitte melden Sie sich beim Service Desk, wir deaktivieren es für Sie.

## Lösung 3: Neues Outlook-Profil anlegen
1. Schließen Sie Outlook.
2. Drücken Sie **Windows-Taste**, tippen Sie **Systemsteuerung** und öffnen Sie sie.
3. Stellen Sie oben rechts **Anzeige: Kleine Symbole** ein und klicken Sie auf **Mail (Microsoft Outlook)**.
4. Klicken Sie auf **Profile anzeigen…** → **Hinzufügen…**, Name: z. B. `Neu`.
   → Outlook erkennt Ihr Konto automatisch. Bestätigen Sie mit **Fertig stellen**.
5. Wählen Sie unten **Immer dieses Profil verwenden: Neu** → **OK**.
6. Starten Sie Outlook. Beim ersten Start werden Ihre E-Mails heruntergeladen (5–20 Minuten).

> Ihre E-Mails gehen dabei **nicht verloren**. Ihre **Signatur** müssen Sie eventuell neu einfügen (Datei › Optionen › E-Mail › Signaturen).

## Hat es nicht geklappt?
Ticket im IT-Portal oder Durchwahl **-200**. Bitte nennen Sie die genaue Fehlermeldung (Screenshot: **Windows-Taste + Umschalt + S**).

---
*Technician notes:* check Application event log (ID 1000, OUTLOOK.EXE), COM add-ins, OST size. Escalation: 2nd-Level M365 & Endpoint. Related: INC-1002.
