# KB-DE-03 – Netzlaufwerk fehlt oder ist rot durchgestrichen

| ID | Zielgruppe | Zuletzt geprüft | Verantwortlich |
|---|---|---|---|
| KB-DE-03 | Alle Mitarbeitenden | 2026-12-19 | IT-Service-Desk |

**Gilt für:** Abteilungslaufwerke S:, A:, W:, P: · **Dauer:** ca. 5 Minuten

## Problem
Im Explorer unter **Dieser PC** fehlt ein Laufwerk, oder es ist mit einem **roten X** markiert. Beim Öffnen erscheint *„Auf … konnte nicht zugegriffen werden"*.

## Lösung 1: Sind Sie im Firmennetz?
Die Laufwerke funktionieren nur **im Büro** oder mit **VPN**.
1. Unten rechts auf das Netzwerksymbol klicken: Sind Sie mit **Northwind-Office** oder per Kabel verbunden?
2. Im Homeoffice: Starten Sie zuerst die **VPN-Verbindung**.

## Lösung 2: Ab- und wieder anmelden
Neue Berechtigungen gelten erst nach einer neuen Anmeldung.
1. **Start** → auf Ihren Namen klicken → **Abmelden**.
2. Wieder anmelden und 1 Minute warten.
   → Das Laufwerk sollte jetzt erscheinen.
3. Fehlt es noch immer, melden Sie sich **ein zweites Mal** ab und wieder an. Windows lädt manche Einstellungen erst bei der zweiten Anmeldung.

## Lösung 3: Laufwerk auf das rote X doppelklicken
Manchmal verbindet sich Windows erst beim Öffnen. Doppelklicken Sie auf das Laufwerk.
→ Wird der Inhalt angezeigt, ist alles in Ordnung (das X verschwindet beim nächsten Neustart).

## Bitte nicht selbst ändern
Ändern Sie keine **Netzwerk- oder DNS-Einstellungen** (z. B. nach Anleitungen aus dem Internet). Dann findet Ihr PC unsere Server nicht mehr.

## Hat es nicht geklappt?
Ticket im IT-Portal oder Durchwahl **-100**. Bitte angeben: welches Laufwerk, seit wann, im Büro oder Homeoffice. Arbeiten Kolleginnen/Kollegen normal?

---
*Technician notes:* `ipconfig /all` (DNS must be 10.10.10.10), `nslookup nw-dc01`, `whoami /groups` (GG_ group present?), `gpresult /r` (U_Drive_Mappings applied?). Related: INC-1004 (manual DNS), INC-1005 (missing group); both reproduced in the lab. Runbook: [RB-AD-02](https://github.com/BigDougCed/02-active-directory-gpo/blob/main/docs/runbooks/RB-AD-02-gpo-not-applying.md). `gpupdate /force` alone does not add new group memberships: the user must sign out.
