# Samed Zırhlıoğlu

**Computer engineer and game developer from Turkey.**

I've been using computers since 2005 and programming since 2011. I started with desktop apps, then moved on to the web, Android and games, and worked on cybersecurity along the way.

## Projects

### [Silent Spirits](https://store.steampowered.com/app/3790580/Silent_Spirits/)

A first-person co-op game for 1 to 4 players, in development at [Coderator Games](https://coderatorgames.co.uk) and coming to Steam. You run a hidden speakeasy behind a 1920s flower shop: brew in the cellar, serve through the night, and keep your goods away from the police.

- **Multiplayer:** host-authoritative, peer to peer over Steam. Friends can join a running game. If the connection drops, the host plays on offline and the lobby reopens by itself.
- **Architecture:** simulation, networking and Steam are separate layers, and the simulation never depends on Steam directly.
- **Testing:** automated tests play the running game before a build goes out, including a second player over the network.

`C#` `Unity 6` `Mirror` `Steamworks.NET`

### [Watch Mark](https://watchmark.org)

A free, ad-free tracker for TV shows and movies that runs in the browser. One tap marks an episode, and the next one is already waiting.

- **Front end:** a static SvelteKit app. Lists load from the device first and refresh in the background, so it opens right away.
- **Back end:** a small PHP API on MySQL, without a framework.
- **From scratch:** ZIP import, PDF export and encrypted web push, all without libraries.

`TypeScript` `SvelteKit` `PHP` `MySQL`

## Tools

<picture>
  <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?theme=light&perline=8&i=unity%2Ccs%2Cdotnet%2Cts%2Csvelte%2Creact%2Cnextjs%2Ctailwind%2Cphp%2Cmysql%2Cpy%2Ctauri%2Cgit%2Cgithub%2Cvisualstudio%2Cvscode">
  <img src="https://skillicons.dev/icons?theme=dark&perline=8&i=unity,cs,dotnet,ts,svelte,react,nextjs,tailwind,php,mysql,py,tauri,git,github,visualstudio,vscode" alt="Unity, C#, .NET, TypeScript, Svelte, React, Next.js, Tailwind CSS, PHP, MySQL, Python, Tauri, Git, GitHub, Visual Studio, VS Code">
</picture>

## Contact

[LinkedIn](https://www.linkedin.com/in/SamedZirhlioglu) · [YouTube](https://www.youtube.com/SamedZirhlioglu) · [Email](mailto:zirhlioglusamed@gmail.com)

<sub>Also at <a href="https://patatesgames.com">Patates Games</a>.</sub>
