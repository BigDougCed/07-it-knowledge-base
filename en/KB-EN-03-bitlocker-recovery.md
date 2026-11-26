# KB-EN-03 – BitLocker recovery key lookup (with identity check)

| ID | Audience | Last reviewed | Owner |
|---|---|---|---|
| KB-EN-03 | Service desk (1st/2nd level) | 2026-11-20 | IT Service Desk |

**Applies to:** Intune-managed Windows 11 devices (keys escrowed to Entra ID) · **Rights:** Helpdesk Administrator or Intune role with "Read BitLocker keys" · **Time:** 5 min

## Why this matters
The recovery key unlocks the **entire disk**. Giving it to the wrong person = data breach. Identity verification is **mandatory**, including for managers and IT colleagues.

## Steps
1. **Calm the user:** data is safe, this is a protection feature.
2. **Verify identity:** call back on the phone number stored in HR/Entra (not a number the caller gives you), or confirmation by their manager. Document how you verified.
3. Ask for the **Key ID** shown on the recovery screen (first 8 characters, e.g. `4F2A9C1B`) and the device name if visible.
4. Look up the key:
   - Intune admin center › *Devices › Windows › <device> › Recovery keys*, or
   - Entra admin center › *Devices › BitLocker keys* → search by Key ID
5. **Match the Key ID.** If it doesn't match, it's the wrong device or a data drive; don't read out any key.
6. Read the 48-digit key in **groups of 6 digits**; the user types it and presses Enter.
7. After boot, find out **what triggered recovery** (ask the user + Event Viewer › *Microsoft-Windows-BitLocker/BitLocker-Management*):
   | Common trigger | Prevention |
   |---|---|
   | BIOS/firmware update | Suspend BitLocker before updates (`Suspend-BitLocker -MountPoint C: -RebootCount 1`), deploy firmware via Intune |
   | Secure Boot / TPM change, docking station boot order | Standardise BIOS settings |
   | Many wrong PINs | User training |
8. **Rotate the key**, because it was disclosed: Intune › device › *BitLocker key rotation*. Confirm a new key ID appears.
9. Ticket: document Key ID (not the key!), verification method, trigger, rotation.

## Escalate to 2nd-Level M365 & Endpoint if
- No key is stored for the device (escrow failed) → the data may be unrecoverable; check backups/OneDrive
- Recovery repeats after every boot

Related ticket: INC-1013 · Config: [project 05](https://github.com/BigDougCed/05-intune-endpoint-management)
