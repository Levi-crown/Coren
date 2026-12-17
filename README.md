<p align="center">
  <img src="assets/banner.webp" width="100%" alt="Coren home page showing the headline Postgres on your Pi, Managed from any browser, and the floating table editor preview">
</p>

<h1 align="center">Coren</h1>

<p align="center">
  <b>Build your own unlimited PostgreSQL hosting using a Raspberry Pi. Ongoing project, not finished yet.</b><br>
  <sub>Create and manage as many databases as your drive can hold with Coren Local on your Pi, or use Coren Cloud if you don't have a Pi yet.</sub>
</p>

> [!NOTE]
> Coren is still in development and is not finished yet. This repository only holds the overview and public tour while the dashboard and Pi agent workflow are still being refined. Source code and public releases are not published here yet.

<br>

<table>
  <tr>
    <td align="center"><img src="assets/screenshots/home.jpg" width="400" alt="Coren home page with the headline, Start your project and Read the setup guide buttons"></td>
    <td align="center"><img src="assets/screenshots/preview.jpg" width="400" alt="Landing page preview of the Coren table editor with tables, orders rows and query timing"></td>
  </tr>
  <tr>
    <td align="center"><sub>Home</sub></td>
    <td align="center"><sub>Table editor preview</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/screenshots/tables.jpg" width="400" alt="Row editing overview showing the spreadsheet view and side editor drawer"></td>
    <td align="center"><img src="assets/screenshots/sql.jpg" width="400" alt="SQL editor overview with a sample query and results table underneath"></td>
  </tr>
  <tr>
    <td align="center"><sub>Row editing</sub></td>
    <td align="center"><sub>SQL editor</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/screenshots/security.jpg" width="400" alt="Diagram explaining how the Coren agent on a Raspberry Pi connects out over TLS without opening router ports"></td>
    <td align="center"><img src="assets/screenshots/guide.jpg" width="400" alt="The step-by-step Raspberry Pi setup guide page"></td>
  </tr>
  <tr>
    <td align="center"><sub>How the Pi connects</sub></td>
    <td align="center"><sub>Raspberry Pi setup guide</sub></td>
  </tr>
</table>

## Take the tour

<table>
  <tr>
    <td align="center"><img src="assets/tour/landing.webp" width="400" alt="Scrolling through the Coren landing page from the hero through the table editor, SQL editor and security overview"></td>
    <td align="center"><img src="assets/tour/guide.webp" width="400" alt="Walking through the step-by-step Raspberry Pi setup guide"></td>
  </tr>
  <tr>
    <td align="center"><sub>Landing page walkthrough</sub></td>
    <td align="center"><sub>Step-by-step Pi setup guide</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/tour/auth.webp" width="400" alt="The Coren sign-up and sign-in pages"></td>
    <td align="center"><img src="assets/tour/mobile.webp" width="190" alt="The Coren home page on a phone"></td>
  </tr>
  <tr>
    <td align="center"><sub>Sign up and sign in</sub></td>
    <td align="center"><sub>On your phone</sub></td>
  </tr>
</table>

## About

Coren lets you turn a Raspberry Pi into your own PostgreSQL database server, managed straight from the browser. Plug in a Pi with a USB SSD or hard drive at home, run one command, and spin up as many project databases as your drive can hold, complete with a spreadsheet-style table editor and a SQL editor.

Most cloud database services cap how many projects you can create, pause your database after a few quiet days, or charge monthly as soon as a side project grows. With Coren, your Raspberry Pi becomes your own database host with no storage paywalls, no paused projects and no monthly bill.

Like Hostora, Coren is built around two editions. **Coren Local** runs completely on your own Raspberry Pi at home with no limits and no monthly fees, keeping every database and every row on your own drive. **Coren Cloud** is for anyone who does not have a Pi yet, or who wants to link a Pi over a secure outbound connection and manage tables and SQL from any browser without opening ports on their router.

I am building Coren in the Philippines, and it is still a work in progress. The dashboard, Local edition and Cloud setup are not finished yet, so this page only shows the public site and setup guide for now.

## How it works

```text
browser ──https──▶ Coren website ◀──wss (outbound)── coren-agent ──localhost──▶ PostgreSQL
                   (accounts, list of Pis)            └──────── user's Raspberry Pi ────────┘
```

1. Flash Raspberry Pi OS Lite (64-bit) onto a USB SSD or hard drive with SSH and Wi-Fi enabled.
2. SSH into the Pi and run the setup script. It installs PostgreSQL, Node.js and the `coren-agent` systemd service, then prints a one-time pairing code.
3. Enter the pairing code on Coren to link your Pi and start creating Postgres databases on it.

## What it does

### Tables and rows

- Opens any table in a spreadsheet view with column sorting, search across columns and 50 rows per page.
- Lets you click any row to edit it in a side panel, setting fields to a value, `NULL` or `DEFAULT`.
- Shows columns, types and keys in the Structure tab.

### SQL editor

- Runs single queries or multi-statement migrations with `Ctrl + Enter` and prints results underneath.
- Stops queries after 30 seconds so a stray query cannot hang the Pi.
- Keeps your query draft in the browser between visits.

### Security and privacy

- PostgreSQL stays bound to `localhost` on the Pi, and no inbound ports need to be opened on your router.
- Each project gets its own database and non-superuser login role, with `CONNECT` revoked from `PUBLIC` so projects stay isolated from one another.
- Passwords are hashed with `scrypt`, sessions use HMAC-signed `httpOnly` cookies, and sign-in supports GitHub and Google via OAuth.
- The site loads nothing from outside CDNs: no external web fonts and no analytics.

### Still in progress

- Polishing the logged-in dashboard, table editor and SQL views.
- Finishing Coren Local for standalone Raspberry Pi setups alongside Coren Cloud.
- Testing pairing and long-running WebSocket reconnects on real Raspberry Pi hardware.
- Preparing the hosted deployment and final open-source release.

## Built with

<p>
  <a href="https://svelte.dev"><img src="https://img.shields.io/badge/SvelteKit-FF3E00?style=for-the-badge&logo=svelte&logoColor=white" alt="SvelteKit"></a>
  <a href="https://www.typescriptlang.org"><img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"></a>
  <a href="https://vite.dev"><img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite"></a>
  <a href="https://nodejs.org"><img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js"></a>
  <a href="https://www.postgresql.org"><img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL"></a>
  <a href="https://www.raspberrypi.com"><img src="https://img.shields.io/badge/Raspberry_Pi-A22846?style=for-the-badge&logo=raspberrypi&logoColor=white" alt="Raspberry Pi"></a>
</p>

Coren is built with SvelteKit and Svelte 5 in TypeScript, backed by Node.js, `postgres.js`, `ws` and `arctic` for OAuth. A bundled Node agent runs under `systemd` on the Raspberry Pi beside PostgreSQL.

## Contact

Have a question or want to follow progress on Coren? Message me on Telegram.

<a href="https://t.me/levicrown"><img src="https://img.shields.io/badge/Telegram-@levicrown-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Message @levicrown on Telegram"></a>

## Support

If you like my projects, you can buy me a coffee.

<a href="https://buymeacoffee.com/LevNotFound"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" height="44" alt="Buy me a coffee"></a>

<br>
<br>

<p align="center">
  <sub>Made in the Philippines by <a href="https://github.com/Levi-crown">Levi Crown</a></sub>
</p>
