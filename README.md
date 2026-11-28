# Tevas for Mac — downloads

Tevas is a personal VPN. Pick a country and it creates a small private server there in your own
DigitalOcean (or Vultr) account, connects with WireGuard, and deletes the server when you disconnect.
You pay the cloud provider directly — usually a few cents a month.

This repository only holds the **Mac downloads**. Get the latest `.dmg` from
[Releases](../../releases/latest).

## Install
1. Open the `.dmg` and drag **Tevas** to **Applications**.
2. Open Tevas from Applications and click **Open System Settings** when it asks.
   Under **General → Login Items & Extensions → Network Extensions**, turn on Tevas (only once).
3. In Tevas → Settings, paste a DigitalOcean API token. Create one with **Custom Scopes**:
   droplet (create, read, delete), ssh_key (create, read), regions (read), tag (create),
   account (read) — and set an expiry date.
4. Set a billing alert in your DigitalOcean account.

## Updates
Tevas checks this page once a day and shows a banner when a new version is out.
Disconnect, download the new `.dmg`, and replace Tevas in Applications. Your settings stay.

Every release is signed with Developer ID and notarized by Apple.
