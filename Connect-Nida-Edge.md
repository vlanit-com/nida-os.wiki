# Connect Nida Edge to Nida Portal

> Current for Nida OS **1.4.11** (`nida-onboard connect`) · Updated: 2026-12-25

Nida Edge joins Nida Portal from the device screen. The Edge creates its own WireGuard key, asks the portal, and shows **model**, **serial**, and a **code**. A person opens the portal **`/add`** page, signs in, checks those three values, and taps **Connect**. The private key stays on the Edge.

The code lasts 15 minutes and works once. Screenshots below mask every live code as `XXXX XXXX`.

Nida Portal: [https://portal.nida.ae/](https://portal.nida.ae/)  
Add page: [https://portal.nida.ae/add](https://portal.nida.ae/add)

The older enrol path (portal code, box name, MAC) stays available as a fallback. See [Fallback: old enrol](#fallback-old-enrol).

Lab portal screenshots in this page come from the English `/add` UI. Field devices use the production portal address above.

## What you need

- Installed Nida OS with the portal client (`nida-onboard` on Debian ISO and Alpine ISO).
- The Edge console, or SSH with `sudo`.
- A person at Nida Portal who can sign in and tap **Connect**.
- Network path from the Edge to the portal.

On first boot, if the installer left portal setup for later, `nida-onboard-connect` starts the same wait and shows the code.

If the installer skipped the portal, clear the skip marker, then start connect:

```bash
sudo nida-onboard unskip
sudo nida-onboard connect
```

A custom portal address:

```bash
sudo nida-onboard connect --portal-url https://portal.example
```

The default address is `https://portal.nida.ae/`. The installer can also store it in `/etc/nida/onboard/portal-url`.

## 1. Read the Edge screen

Leave the Edge on. The console shows model, serial, and the code:

```text
NIDA EDGE

Connect this edge
Model: …
Serial: …
Code: XXXX XXXX
Open https://portal.nida.ae/add and type the code
```

![Edge console: model, serial, and masked code](images/onboard-connect-en/00-edge-connect-screen.png)

Keep this screen in view. The person at the portal compares model, serial, and code before tapping **Connect**.

If the code expires, the Edge prints a new one. Wait for the new code and use that.

## 2. Open `/add` and enter the code

On a phone or laptop open [https://portal.nida.ae/add](https://portal.nida.ae/add).

Scan the QR on the Edge screen, or type the code and tap **Continue**.

![Portal /add: type or scan the Edge code](images/onboard-connect-en/01-portal-add.png)

## 3. Sign in

Sign in to Nida Portal. The code stays with the page, and you return here after sign-in.

![Sign in to connect the edge; code masked](images/onboard-connect-en/02-portal-signin.png)

Use your own account. Keep the password and the authenticator code out of chat, tickets, and photos.

## 4. Check the Edge and tap Connect

The portal shows:

- the code from the Edge screen
- the Edge model
- the end of the serial number

Compare those values with the Edge in front of you. Tap **Connect** only when they match.

If this is the wrong device, tap **This is not my edge**. The Edge then asks the portal again.

After **Connect**, the Edge brings up `wg-box` and continues first-boot setup. The portal page follows the Edge until the phone system is ready.

## 5. Check the Edge after Connect

```bash
sudo nida-doctor
sudo nida-onboard day2
ip -br link show wg-box
# Debian
systemctl is-enabled nida-onboard-bootstrap nida-onboard-day2
# Alpine
rc-update show default | grep nida-onboard
```

![Checks after the Edge is connected](images/onboard-connect-en/07-ready.png)

If first-boot setup stopped:

```bash
sudo nida-onboard bootstrap
```

## Fallback: old enrol

Use this path while a site still connects with a portal-issued enrol code.

1. On the Edge, read the MAC:

```bash
sudo nida-onboard mac
```

![nida-onboard mac](images/onboard-connect-en/04-mac.png)

2. In Nida Portal open **Box monitoring** → **Connect a box**, enter that MAC, and take the one-time enrol code and the box name the portal shows. Copy the name as-is.

3. On the Edge:

```bash
sudo nida-onboard unskip
sudo nida-onboard enrol --box-name NAME --code XXXX-XXXX-XXXX
```

`NAME` is the name from the portal screen.

![Old enrol commands; code masked](images/onboard-connect-en/06-enrol-cli.png)

The HTML enrol screen is English by default (`NIDA_ONBOARD_LANG=ru` for Russian):

![English enrol screen; code masked](images/onboard-connect-en/05-enrol-ui-en.png)

Success:

```text
nida-onboard: enrolled nidaq01 and bootstrap-ready
```

## If connect does not finish

| What you see | What to do |
|---|---|
| Installer skipped the portal | `sudo nida-onboard unskip`, then `sudo nida-onboard connect` |
| Code on the Edge expired | Wait: the Edge shows a new code |
| `/add` says no Edge is asking | Read the code again from the current Edge screen |
| Portal asks you to sign in | Sign in, then return to `/add` |
| Model or serial does not match | Tap **This is not my edge** and check the device in front of you |
| No `wg-box` after connect | `sudo nida-onboard bootstrap` |
| Old enrol rejected the MAC | Compare the portal MAC with the first line of `sudo nida-onboard mac` |
| Old enrol rejected the name | Use the box name from the portal screen |

Keep codes, passwords, authenticator seeds, and tokens out of chat and logs.
