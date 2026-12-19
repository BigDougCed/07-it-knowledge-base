# KB-EN-01 – Finding the source of an AD account lockout

| ID | Audience | Last reviewed | Owner |
|---|---|---|---|
| KB-EN-01 | Service desk (1st/2nd level) | 2026-12-19 | IT Service Desk |

**Applies to:** on-prem Active Directory (`corp.northwind.internal`) · **Rights:** read access to the Security log on DCs (Event Log Readers) · **Time:** 10–20 min

## When to use
A user is locked out **repeatedly** (several times a day or every morning). Unlocking alone only treats the symptom.

## Steps
1. **Verify identity**, then check status and unlock:
   ```powershell
   .\Reset-HelpdeskPassword.ps1 -SamAccountName <user> -TicketNumber INC-xxxx -UnlockOnly
   ```
   Note `LastBadPassword` time and `BadLogonCount`.

2. **Find the DC holding the PDC emulator role.** Lockouts are always forwarded there:
   ```powershell
   (Get-ADDomain).PDCEmulator
   ```

3. **Search event 4740** (account locked out) on the PDC emulator:
   ```powershell
   $pdc = (Get-ADDomain).PDCEmulator
   Get-WinEvent -ComputerName $pdc -FilterHashtable @{ LogName = 'Security'; Id = 4740; StartTime = (Get-Date).AddDays(-2) } |
     Where-Object { $_.Properties[0].Value -eq '<user>' } |
     Select-Object TimeCreated, @{ n = 'CallerComputer'; e = { $_.Properties[1].Value } }
   ```
   → `CallerComputer` = the machine sending the wrong password.

4. If the caller is a **DC or server**, check event **4625** (failed logon) on that machine for the source IP / process.

5. **Typical sources and fixes on the caller machine**
   | Source | Fix |
   |---|---|
   | Saved Windows credential | `cmdkey /list` → `cmdkey /delete:<target>` or Credential Manager |
   | Mapped drive with old password | `net use` → `net use X: /delete`, remap |
   | Phone / tablet mail app (Exchange ActiveSync) | Update the password on the device or remove the account |
   | Scheduled task or service running as the user | `Get-ScheduledTask` / `services.msc` → change to a service account |
   | Disconnected RDP session with old credentials | Log the session off (`query user /server:<srv>`, `logoff <id>`) |

6. Unlock again and check the next day that no new 4740 events appear.

## Expected result
No further lockouts; ticket documents the source machine and the stale credential.

## Escalate to 2nd-Level Systems if
- `CallerComputer` is empty or an unknown host (possible password-spraying attack → also a security incident)
- Many accounts are locked at the same time

Related ticket: [INC-1001](https://github.com/BigDougCed/06-helpdesk-ticketing-zammad/blob/main/tickets/INC-1001-account-locked.md) (reproduced in the lab on 2026-12-16: event 4740 pointed to NW-WS-001, cause a stale `cmdkey` entry) · Script: [project 03](https://github.com/BigDougCed/03-powershell-ad-automation) · Full runbook: [RB-AD-01](https://github.com/BigDougCed/02-active-directory-gpo/blob/main/docs/runbooks/RB-AD-01-account-lockout.md)
