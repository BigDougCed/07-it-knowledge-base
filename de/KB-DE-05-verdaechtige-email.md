# KB-DE-05 – Verdächtige E-Mail erhalten: Was tun?

| ID | Zielgruppe | Zuletzt geprüft | Verantwortlich |
|---|---|---|---|
| KB-DE-05 | Alle Mitarbeitenden | 2026-11-20 | IT-Service-Desk |

**Dauer:** 1 Minute. Melden ist immer richtig!

## Woran erkenne ich Phishing?
| Warnzeichen | Beispiel |
|---|---|
| Druck und Zeitnot | „Ihr Konto wird in 24 Stunden gesperrt" |
| Absender passt nicht | „DHL" schreibt von `info@dhl-zustellung-24.top` |
| Link führt woanders hin | Mit der Maus über den Link fahren (**nicht klicken**): Unten links erscheint die echte Adresse |
| Unerwarteter Anhang | Rechnung als `.zip`, `.html` oder Office-Datei mit „Inhalt aktivieren" |
| Gelbes Banner in Outlook | **„ACHTUNG: Diese E-Mail kommt von außerhalb…"** und der Absender gibt sich als Kollegin/Kollege aus |

## Ich habe NICHT geklickt
1. Klicken Sie in Outlook auf **Melden › Phishing melden**.
   → Die E-Mail wird an die IT gemeldet und aus Ihrem Postfach entfernt. Fertig!

## Ich HABE geklickt oder Daten eingegeben
Kein Grund zur Scham: Das kann jedem passieren. **Schnell melden ist das Wichtigste.**
1. Rufen Sie **sofort** den Service Desk an: Durchwahl **-200** (außerhalb der Geschäftszeiten: IT-Notfallnummer auf der Intranet-Startseite).
2. Sagen Sie uns: Was haben Sie angeklickt? Haben Sie ein Kennwort eingegeben? Wurde eine Datei geöffnet?
3. Ziehen Sie bei einer geöffneten Datei das **Netzwerkkabel** bzw. schalten Sie **WLAN aus**, aber den PC **nicht ausschalten**.
4. Wir setzen Ihr Kennwort zurück und prüfen Ihr Konto.

## Nie tun
- Nicht auf die E-Mail antworten
- Nicht an Kolleginnen/Kollegen weiterleiten („Ist das echt?"); stattdessen melden
- Keine Kennwörter oder Codes per E-Mail oder Telefon herausgeben, auch nicht an „die IT"

---
*Technician notes:* treat entered credentials as compromised → password reset, `Revoke-MgUserSignInSession`, sign-in logs, inbox rules/forwarding check, message trace + purge for all recipients, block sender/URL. Priority P2. Related: INC-1008.
