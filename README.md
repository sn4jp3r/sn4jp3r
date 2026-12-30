<p><picture>
  <source media="(max-width: 600px) and (prefers-color-scheme:dark)" srcset="img/map-narrow-dark.svg">
  <source media="(max-width: 600px)" srcset="img/map-narrow-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="img/map-wide-dark.svg">
  <img src="img/map-wide-light.svg" width="100%" alt="SN4JP3R. I build tools for people who run Arma servers. A map of an island called Localhost, with a route that leads through the HRU platform, HRU TFAR, the North Sector website and the VALKYRIE website up to VALKYRIE on the summit.">
</picture></p>

Hi, I'm Bartek, a developer from Poland. My best ideas for tools come in the middle of a game, usually when I have to leave it to fix something on the server. So I write the tool: a desktop program, a website, or a mod for the game itself.

I'm a co-founder of North Sector Studios and one of the people behind High Readiness Unit, a Polish Arma 3 community. Everything on the map above belongs to one of the two.

<br>

<a href="https://northsectorstudios.com"><img src="img/nss-header.webp" width="100%" alt="North Sector Studios"></a>

**Redefining the Virtual Battlefield.** An independent studio that I founded with [ShadOw](https://github.com/IShadOwc). We make software, mods and server tools for Arma.

### VALKYRIE

A server manager for Arma 3, and the biggest thing I have built. It takes a dedicated server from an empty folder to a running mission, without editing files by hand. It is a single `.exe` for Windows, with no installer.

- **Sets everything up.** Installs the server through SteamCMD, writes `server.cfg` and `basic.cfg`, and runs any number of servers with their headless clients.
- **Takes care of mods.** Add them by Workshop link, by collection or from a launcher preset. It links them into the server folder, copies their keys and tells you when one is missing or out of date.
- **Keeps watch.** Shows players, CPU, RAM and the live log. It can start a server again after a crash and report it on your Discord.
- **Is careful.** Updates install only when you click and only with a valid signature. Passwords stay in Windows Credential Manager.

It speaks 10 languages and will be free software under GPL-3.0. **Version 1.0.0 is on its way.**

<a href="https://valkyrie.northsectorstudios.com"><img src="img/valkyrie.webp" width="100%" alt="The VALKYRIE dashboard: one server running with 7 players, four more ready to start"></a>

### Websites

| [North Sector](https://northsectorstudios.com) | [VALKYRIE](https://valkyrie.northsectorstudios.com) |
| :-- | :-- |
| <a href="https://northsectorstudios.com"><img src="img/site-studio.webp" width="400" alt="The website of North Sector Studios, with an island drawn in contour lines"></a> | <a href="https://valkyrie.northsectorstudios.com"><img src="img/site-valkyrie.webp" width="400" alt="The website of VALKYRIE, with a sample of the program window"></a> |
| The home of the studio. The island is drawn live in WebGL: you can turn it and mark a place on it. | The home of VALKYRIE, with a sample window you can click through, a live `server.cfg` preview and the [documentation](https://valkyrie.northsectorstudios.com/docs/). |

Both are plain files made with React, Tailwind CSS and Vite. No tracking, and nothing loaded from other servers.

<br>

<img src="img/hru-header.webp" width="100%" alt="High Readiness Unit, milsim community">

A Polish Arma 3 community that plays military simulation. I write software for it, from the web platform to the radios.

### HRU platform

One web application for the whole unit, in Polish and English. I'm still working on it.

- **For visitors:** news, a photo gallery, and what the unit does.
- **For recruits:** an application form and its status.
- **For members:** sign-up for missions, trainings, the structure of the unit, announcements and support tickets.
- **For the staff:** an admin panel with roles and permissions.

The server is written in TypeScript with Fastify and MySQL, and the site in React. Accounts have two-factor sign-in, and passwords are hashed with Argon2id.

### HRU TFAR

A radio add-on for Arma 3, built on [Task Force Arrowhead Radio](https://github.com/michail-nikolaev/task-force-arma-3-radio), with a small Windows app that connects it to TeamSpeak 6. You press the radio key in the game, and the app picks the TeamSpeak shortcut that fits the band and the frequency set on your radio. The add-on is in SQF and the app in C#. It is an early test version, 0.1.0.

<br>

## Technologies

<p>
<img src="img/tech/rust.svg" width="44" alt="Rust">&nbsp;
<img src="img/tech/typescript.svg" width="44" alt="TypeScript">&nbsp;
<img src="img/tech/react.svg" width="44" alt="React">&nbsp;
<img src="img/tech/tailwindcss.svg" width="44" alt="Tailwind CSS">&nbsp;
<img src="img/tech/nodejs.svg" width="44" alt="Node.js">&nbsp;
<img src="img/tech/csharp.svg" width="44" alt="C#">&nbsp;
<img src="img/tech/git.svg" width="44" alt="Git">&nbsp;
<img src="img/tech/photoshop.svg" width="44" alt="Photoshop">
</p>

| For | I use | You can see it in |
| :-- | :-- | :-- |
| Desktop programs | Rust, egui, wgpu, Windows API | VALKYRIE |
| Websites | TypeScript, JavaScript, React, Tailwind CSS, Vite, WebGL | HRU platform, both studio websites |
| Servers and data | Node.js, Fastify, MySQL, Sequelize, Zod | HRU platform |
| Arma 3 | SQF, C# | HRU TFAR |
| Everyday work | Git, GitHub Actions, Photoshop | everywhere |

## Say hello

Write to me on X: [@SN4JP3R_](https://x.com/SN4JP3R_). The studio is at [northsectorstudios.com](https://northsectorstudios.com).
