## v14.63.4

- **Share dialog:** folders and connections are one tree, sorted by name. Open the folder you need and choose all of it, a subfolder or single connections (#209).

## v14.63.3

**Tried on real servers.** WRM was run against OpenLDAP, Active Directory, S3, Vault, syslog, RDP, VNC and others, and this is now repeated every week. What that showed is fixed: saving at the same moment, or during a flood of audit entries, no longer ends with "database is locked", a directory that is down is not a wrong password, `@` and `€` arrive in remote desktops, and large Git updates work. Dialogs keep what you typed, imports are complete or not stored at all, self-signed certificates renew themselves, and assistants ask before a lookup that could carry data out. It also closes a gap in the AI guard: `find -- …` could change a server in read-only mode. With LDAP, read [Upgrading](https://github.com/vedranius/web-browser-RDM-public/blob/main/docs/UPGRADING.md) first.

## v14.63.1

**The second part of the review.** When you edit a command before you approve it, the edited one runs, checked by the same rules. Installing the service again keeps its settings, key and database. A failed FTP upload leaves the existing file alone, a planned restart waits for its Git update, and linking an account to LDAP cannot lock out an administrator. More secrets are hidden from assistants, and a small Excel file can no longer fill the memory. Details: [changelog](https://github.com/vedranius/web-browser-RDM-public/blob/main/CHANGELOG.md).

## v14.63.0

**Passkeys.** Sign in with your fingerprint, your face or a security key: Windows Hello, Touch ID, Face ID, Android, a phone next to the computer or a password manager. A passkey can replace the password, be the second step after it, unlock the screen lock and confirm sensitive actions. Fingerprint, face and PIN never leave your device, a PIN alone never signs in, and a fake page cannot use your passkey. Administrators choose what passkeys may do. Needs HTTPS on a host name.

## v14.62.0

**Reports for audits.** *Admin → Reports* gives administrators and security auditors three reports: an inventory of accounts and who can open which server, the activity of one user, and everything recorded about chosen servers for an incident. Print them, save them as PDF or download each table as CSV. They never contain passwords or keys.

Older versions: [docs/WHATS-NEW.md](https://github.com/vedranius/web-browser-RDM-public/blob/main/docs/WHATS-NEW.md) · [CHANGELOG.md](https://github.com/vedranius/web-browser-RDM-public/blob/main/CHANGELOG.md)
