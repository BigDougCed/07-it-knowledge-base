<p align="center"><img src="assets/banner.svg" alt="IT Knowledge Base" width="100%"></p>

<p align="center"><img src="https://img.shields.io/badge/Docs-000000?style=flat-square&logo=markdown&logoColor=white" alt="Docs"> <img src="https://img.shields.io/badge/ITIL_4-4B2C83?style=flat-square" alt="ITIL 4"> <img src="https://img.shields.io/badge/Deutsch-000000?style=flat-square" alt="Deutsch"> <img src="https://img.shields.io/badge/English-012169?style=flat-square" alt="English"></p>

> [!IMPORTANT]
> **Status: built in my lab (19 Dec 2026).** All 10 articles are live in the Zammad knowledge base *Northwind IT-Hilfe* and used in ticket replies; see [Lab evidence](#lab-evidence).
> *DE: Im Lab umgesetzt – alle 10 Artikel in der Zammad-Wissensdatenbank.*

> [!NOTE]
> **Kurzfassung (DE):** Eine Wissensdatenbank für die fiktive *Northwind Handel GmbH*: **7 Anleitungen für Anwenderinnen und Anwender auf Deutsch** (einfache Sprache, Schritt für Schritt) und **3 technische Runbooks auf Englisch** für den Service Desk. Jeder Artikel ist aus einem echten Ticketmuster aus [Projekt 06](https://github.com/BigDougCed/06-helpdesk-ticketing-zammad) entstanden und folgt einer festen Vorlage.

## Why a knowledge base?
Good documentation means fewer repeat tickets (users can help themselves) and faster, consistent fixes (every agent follows the same steps). Writing clearly for non-technical people is one of the most important service desk skills.

## End-user guides (German)
| ID | Article | From ticket |
|---|---|---|
| KB-DE-01 | [Erste Schritte: Ihr erster Arbeitstag](de/KB-DE-01-erste-schritte.md) | REQ-1006 |
| KB-DE-02 | [Outlook startet nicht oder stürzt ab](de/KB-DE-02-outlook-startet-nicht.md) | INC-1002 |
| KB-DE-03 | [Netzlaufwerk fehlt oder ist rot durchgestrichen](de/KB-DE-03-netzlaufwerk.md) | INC-1004, INC-1005 |
| KB-DE-04 | [Neues Handy: Microsoft Authenticator umziehen](de/KB-DE-04-authenticator-neues-handy.md) | INC-1007 |
| KB-DE-05 | [Verdächtige E-Mail erhalten: Was tun?](de/KB-DE-05-verdaechtige-email.md) | INC-1008 |
| KB-DE-06 | [Kein Ton oder Mikrofon in Teams](de/KB-DE-06-teams-ton.md) | INC-1011 |
| KB-DE-07 | [Beamer oder Bildschirm verbinden](de/KB-DE-07-beamer-verbinden.md) | INC-1015 |

## Technician runbooks (English)
| ID | Article | From ticket |
|---|---|---|
| KB-EN-01 | [Finding the source of an AD account lockout](en/KB-EN-01-account-lockout-source.md) | INC-1001 |
| KB-EN-02 | [Clearing a stuck print queue](en/KB-EN-02-stuck-print-queue.md) | INC-1003 |
| KB-EN-03 | [BitLocker recovery key lookup (with identity check)](en/KB-EN-03-bitlocker-recovery.md) | INC-1013 |

## Using the knowledge base in Zammad
| What | How |
|---|---|
| Structure | One knowledge base, two categories; visibility is set **per answer** (public, internal, draft), not per category |
| Import | Rendered article copied from GitHub into the answer editor (keeps lists, bold and tables); technician notes left out of public articles |
| In a ticket | Type `??` + a search word in the reply editor and pick the answer (text modules use `::`) |
| One phone number | Service desk extension **-100** in every article, the same as on the [company wallpaper](https://github.com/BigDougCed/02-active-directory-gpo#lab-evidence) |

## Writing rules I follow
| Rule | Example |
|---|---|
| One task per article, title = the user's problem | „Outlook startet nicht" instead of "OST corruption" |
| Formal "Sie" for end users, short sentences | „Klicken Sie auf **Start**." |
| Numbered steps, one action per step, UI names in **bold** | 3. Klicken Sie auf **Profile anzeigen**. |
| Say what the user should see after a step | „Es öffnet sich ein Fenster ‚Mail'." |
| Always end with "Hat es nicht geklappt?" and how to reach IT | Ticket portal, phone extension |
| Runbooks: prerequisites, commands to copy, expected output, escalation | |
| Metadata: ID, audience, last reviewed, owner | Reviewed every 6 months |

Template: [`templates/kb-template.md`](templates/kb-template.md)

## Lab evidence
- [x] Knowledge base *Northwind IT-Hilfe* in Zammad with two categories: **Hilfe für Mitarbeitende** (7 articles, public) and **Service-Desk-Runbooks (intern)** (3 articles, internal) → [screenshot](screenshots/zammad-kb.png) · [runbook category](screenshots/zammad-kb-internal.png)
- [x] Visibility tested: a visitor (private window, not logged in) sees only *Hilfe für Mitarbeitende* → [screenshot](screenshots/zammad-kb-public.png). Agents see the runbooks, marked *INTERN / UNSICHTBAR: not visible to the public* → [screenshot](screenshots/zammad-kb-agent-view.png). First test looked wrong because the private window was still logged in: test as a real visitor, by typing the `/help/de-de` address in a fresh private window
- [x] Ticket #21026 (Sabine Weiß, *Laufwerk A: fehlt*): KB-DE-03 inserted into the public reply with the `??` shortcut instead of typing the steps again → [screenshot](screenshots/kb-in-ticket.png)

## Skills shown
Technical writing in German and English · end-user communication · runbooks · knowledge management (ITIL) · Zammad knowledge base

---

<p align="center"><sub><a href="https://github.com/BigDougCed/06-helpdesk-ticketing-zammad">06 Help desk</a> &nbsp;·&nbsp; <a href="https://github.com/BigDougCed">Portfolio</a> &nbsp;·&nbsp; <a href="https://github.com/BigDougCed/08-network-lab-packet-tracer">08 Network lab</a></sub></p>
