# KB-DE-04 – Neues Handy: Microsoft Authenticator umziehen

| ID | Zielgruppe | Zuletzt geprüft | Verantwortlich |
|---|---|---|---|
| KB-DE-04 | Alle Mitarbeitenden | 2026-11-20 | IT-Service-Desk |

**Gilt für:** Microsoft Authenticator (iPhone / Android) · **Dauer:** ca. 10 Minuten

## Wichtig: Vorher erledigen!
Richten Sie die App auf dem **neuen** Handy ein, **bevor** Sie das alte Handy zurücksetzen oder abgeben. Die Anmeldedaten werden **nicht** automatisch über die Datensicherung übertragen.

## Fall A: Sie haben das alte Handy noch
1. Installieren Sie **Microsoft Authenticator** auf dem neuen Handy.
2. Öffnen Sie am PC die Seite **https://aka.ms/mysecurityinfo** und melden Sie sich an (Bestätigung noch mit dem alten Handy).
3. Klicken Sie auf **+ Anmeldemethode hinzufügen** → **Authenticator-App** → **Hinzufügen**.
4. Scannen Sie den QR-Code mit der App auf dem **neuen** Handy und bestätigen Sie die Testanmeldung.
5. Löschen Sie auf derselben Seite den Eintrag des **alten** Handys (**Löschen** neben dem alten Gerät).
   → Fertig. Ab jetzt bestätigen Sie Anmeldungen mit dem neuen Handy.

## Fall B: Das alte Handy ist weg, defekt oder schon zurückgesetzt
Sie können sich nicht selbst helfen. Das ist Absicht, damit Fremde Ihr Konto nicht übernehmen können.
1. Rufen Sie den Service Desk an: Durchwahl **-200**.
2. Wir **prüfen Ihre Identität** (Rückruf auf Ihre hinterlegte Nummer).
3. Sie erhalten einen **befristeten Zugangscode** (1 Stunde gültig) und richten damit das neue Handy wie in Fall A ab Schritt 2 ein.

## Sicherheitshinweise
- Bestätigen Sie **nie** eine Anmeldung, die Sie nicht selbst gestartet haben, und melden Sie solche Anfragen sofort der IT.
- Geben Sie Codes aus der App niemals am Telefon weiter. Die IT fragt nie danach.

---
*Technician notes:* Entra › user › Authentication methods → delete old method, revoke MFA sessions, issue Temporary Access Pass (one-time, 60 min). Identity check is mandatory, also for VIPs and IT staff. Related: INC-1007.
