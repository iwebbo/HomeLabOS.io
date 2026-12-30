# Homelab — user guide (plain language)

Homelab is a dashboard for your home: weather, thermostat, cameras, music, calendar, accounts…
It runs on a small server (or a virtual machine) at home, and you open it in a browser
(computer, tablet, phone).

The interface is in French: the French label is shown in *italics* where useful.

## 1. Install

### Option A — Ready-to-use virtual machine (recommended)
1. Get the `homelab-os-<version>.qcow2` file (published by the CI).
2. Create a **UEFI** virtual machine (2 GB of RAM, 2 CPUs) and give it this file as its disk.
   Details for Proxmox, virt-manager and QEMU: [OS_IMAGE.md](OS_IMAGE.md).
3. Start it. On **first boot**, the screen shows:
   `Token d'accès Homelab : <48 characters>` — **write it down**, it is your password.
   (You can read it again later: see "Forgot your password?".)
4. On your computer, open `http://homelab.local:8080` (or `http://<IP-address>:8080`).

### Option B — On an existing Linux (Debian/Ubuntu)
See [DEPLOY.md](DEPLOY.md): `sudo ./deploy/install.sh <version>`. The script generates the token and displays it.

## 2. Sign in
First sign-in: the page asks for the **access token** (48 characters, shown on the machine's console or in
`/etc/homelab/homelab.env`, line `HOMELAB_AUTH_TOKEN=`). It is used **only for this**: it opens the "Create your account"
page (*Créer votre compte*: username + password, 8 characters minimum) for the **administrator** account. After that,
the sign-in page asks for username + password. Sign out: ⏻ button at the bottom of the menu.

**Users** (menu → *Utilisateurs*, under *Réglages*): the administrator adds accounts (username, email, password,
Administrator or User role), changes the email, role or password of an account, and deletes accounts. Everyone manages
their own email and password in "My account" (*Mon compte*). The last administrator cannot be deleted or demoted.

**Show the user on a dashboard**: "User" widget (*Utilisateur*: Add a widget → special widgets), or use the
`{{user}}`, `{{email}}` and `{{role}}` variables in a Note.

*Forgot your password?* Ask an administrator to reset it. If you are the only administrator, run on the machine:
`sudo rm /var/lib/homelab/users.json && sudo systemctl restart homelab-ui`, then sign in again with the token and recreate the account.

**Logos**: each integration has a PNG logo. To change one, drop `<integration name>.png` (e.g. `reolink.png`)
into `/var/lib/homelab/logos/`; `homelab.png` replaces the sign-in page logo. Reload the page.

## 3. Add your devices and services ("integrations")
Left menu → one page per integration. Those not yet set up show "Not configured" (*Non configuré*) and a form:

1. Fill in the requested fields (passwords stay hidden and are never shown again).
2. Click **Save and reload** (*Enregistrer et recharger*): the status changes to "Connected" (*Connecté*), or explains what is missing.

| Integration | What it is for | What you need |
|---|---|---|
| Weather | forecasts | city |
| System | temperature, load, memory, USB sticks | nothing |
| Netatmo | thermostat, sensors | your Netatmo application credentials |
| Reolink | cameras (motion / person / vehicle / animal / visitor detection, read every 3 s and held for 6 s; setting `reolink.hold_secs`) | IP address, credentials |
| Sonos, Bose, DLNA | speakers and players | nothing (automatic discovery) |
| Tuya, Matter, Apple TV | plugs, lights, TV | depends on the device |
| Calendar (CalDAV) | upcoming events (iCloud…) | URL, username, app password |
| Radio | web radios | list of stations |
| Accounting | accounts, invoices, business account | import of your bank statements |
| Email | send alerts by email | see §6 |

When a **new integration** is added to Homelab, it appears in the menu by itself;
its items can then be added to any dashboard.

## 4. Build your dashboards
A dashboard is a **wall panel** made of "widgets" (cards). To edit it:

- **Add a widget**: "+" button → choose a type (sensor, thermostat, camera, weather, note, links,
  camera wall, whole integration…) or a **template** from the gallery.
- **Move / resize**: in edit mode, drag a card or change its size.
- **Configure a widget**: the "⚙" icon on the card (name, icon, options). Close with "Done" (*Terminé*) or Esc.
- **Dashboard sidebar**: placed on the left, right or top, resizable, and you choose
  which blocks it shows (time, weather, badges…).
- **Appearance**: name, accent colour, card style, **background** (13 backgrounds or your own image by URL).
- **Actions**: you can act directly on cards (thermostat −/+, modes, scene buttons);
  clickable badges trigger their action.

### Tablet mode
For a screen mounted on the wall: **Tablet** button (*Tablette*: full screen, menus hidden).
**Rotation** between dashboards is **off by default**; turn it on with "Rotation: yes" (*Rotation : oui*).
It only switches dashboard after **45 seconds without touching the screen**.

## 5. Alerts
**Alerts** page (*Alertes*), two tabs:
- **Alerts**: current and past alerts, *Acknowledge* button (*Acquitter*; badge in the menu).
- **Rules** (*Règles*): *+ New rule* (*+ Nouvelle règle*, or a quick template), then the guided form:
  1. **Name** and **severity**;
  2. **When?** — a device changes state or is in a given state, a value crosses a threshold (with a return margin and a minimum duration), an integration is disconnected/degraded, or a given time (chosen days);
  3. **What to do?** — notify through *In Homelab*, *Webhook*, *ntfy*, *Email* (unconfigured channels are flagged, see Settings) and, optionally, control a device.

Each rule can be enabled/disabled, edited or deleted. *Test notifications* (*Tester les notifications*) sends a test message on the configured channels.
Without a rule, no alert is generated. The **Alert examples…** button (*Exemples d'alertes…*) offers 9 ready-to-adjust templates (integration disconnected or degraded, temperature too high, frost risk, low battery, door open too long, device on at night, state change, daily reminder).

**Events** (*Événements*, under *Alerts* in the menu): live log of everything that happens — state changes, integration health, executed actions. *Entities / Health / Actions* filters, search, *Pause* (freezes the display) and *Clear* (*Effacer*). The last 200 events are reloaded on opening; 500 lines are kept in browser memory.

## 6. Receive alerts by email (Gmail)
1. In your Google account: turn on **2-Step Verification**, then create an **app password**
   (Google Account → Security → App passwords).
2. In Homelab → **Email** integration (*E-mail*), fill in:
   - `mail.smtp_user`: your Gmail address,
   - `mail.smtp_password`: the app password (spaces are ignored),
   - `mail.email_to`: the address that receives the alerts.

   The other fields are **optional** (`mail.smtp_security`: leave empty for Gmail).
3. **Save and reload**: the integration changes to "Connected" and the **Send a test** button (*Envoyer un test*) appears.
   Click it: you should receive an email (check your spam folder).

If the test fails, the integration's status message gives the missing setting or the reason for the refusal
(wrong app password, 2-Step Verification not enabled…).

## 7. Check that everything works
- Home page: each integration is listed with its status (green = connected).
- Full diagnostics: `curl -H "Authorization: Bearer <token>" http://<host>:8080/api/v1/diagnostics`
  → `"status": "ok"` if events are flowing normally.

## 8. Security, in short
- Everything (pages and API) is protected by the access token. Do not share it, and do not expose port 8080 to the Internet
  (use a VPN or an HTTPS reverse proxy).
- Stored passwords (email, Netatmo…) are **masked** in the interface and in the API.
- The virtual machine's `root` password is initially `homelab`: change it at first access (`passwd`).
  SSH refuses `root` password logins (key only).

## 9. Updates and backup
- **Backup**: everything that belongs to you is in `/var/lib/homelab` (settings, history, accounting)
  and `/etc/homelab/homelab.env`. Copy these two locations, or take a VM snapshot.
- **Update**: on Linux, run `install.sh <new-version>` again; for the VM, use the new image
  and reattach your data disk (or restore the backup).

## 10. Troubleshooting
| Symptom | What to check |
|---|---|
| Blank page / "502" | services are still starting (the first launch installs the Python modules: a few minutes) |
| "Not configured" | a required setting is missing: read the message on the integration page |
| No email | §6; check `mail.smtp_password` (app password) and `mail.email_to` |
| Tablet keeps switching dashboards | rotation: "Rotation: no" button (*Rotation : non*) |
| Sign-in keeps being refused | wrong username/password: use the token ("Lost password" block, *Mot de passe perdu*) or read `/etc/homelab/homelab.env` again |
| Nothing shows after a network outage | wait: the state resynchronises by itself |