<div align="center">

<img src="assets/header.svg" width="100%" alt="joe@arch ~ whoami"/>

<a href="https://josephcreasy.co.uk"><img src="https://img.shields.io/badge/josephcreasy.co.uk-1d2021?style=for-the-badge&logo=gnometerminal&logoColor=fabd2f" alt="website"/></a>
<a href="https://redfoxss.co.uk"><img src="https://img.shields.io/badge/RedFox-1d2021?style=for-the-badge&logo=firefoxbrowser&logoColor=fb4934" alt="RedFox"/></a>
<a href="https://cratess.com"><img src="https://img.shields.io/badge/play_Cratess-1d2021?style=for-the-badge&logo=itchdotio&logoColor=fe8019" alt="Cratess"/></a>

<br/><br/>

<img src="assets/numbers.svg" width="100%" alt="50k+ lines shipped · 28k lines of Rust in one game · 138,639 neurons simulated · 30+ sites on one CMS · 0 asset files"/>

</div>

<br/>

> I build the whole thing: the product, the server it runs on, and the business around it.
> Founder of **RedFox**, maker of **Cratess**. Right now I'm building my own Android OS and a hardened Linux
> distribution, alongside games, simulators and tools.

## ▸ currently building

<table>
<tr>
<td width="50%" valign="top">

### Sparrow OS
**A privacy-first Android OS for the Pixel 9 Pro XL, built on GrapheneOS.** Signed with my own
keys and the bootloader relocked, so verified boot and GrapheneOS's security model stay intact.
On top: its own design language, system UI restyled through overlays and patches, signed
over-the-air updates, and **ten first-party apps** (home screen, phone, Android Auto,
photos, notes, clock, weather, a network-security toolkit and an on-device-AI benchmark for the
Tensor TPU). It's my daily phone.

`AOSP` `GrapheneOS` `Java` `Kotlin` `Soong` `Verified boot`

</td>
<td width="50%" valign="top">

### Rampart
**A hardened Arch Linux distribution, built for my university dissertation.** Signed packages
from top to bottom with its own keyring, a stripped live ISO (384 packages, down from 574), an
encrypted installer, and online updates from a [signed package repo](https://github.com/Jammore1203/rampart-packages).
It boots and installs on real hardware, with automated install-and-boot tests run in a VM over
the serial console. Kernel, boot, module and firewall hardening are built and measured; network
privacy is next.

`archiso` `Bash` `pacman` `QEMU` `nftables`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Getaway (working title)
**A wheel-first driving game in Unreal Engine 5, set in late-1990s Germany.** The driving physics
is my own C++20 simulation core, kept outside Unreal and validated against real-car figures, with
force feedback tuned on a Logitech G920. Cars are generated from my design sheets through a
Blender pipeline.

`C++20` `Unreal Engine 5` `Blender` `Python`

</td>
<td width="50%" valign="top">

### Kestrel
**A space horror game in Godot where the ship itself is the enemy.** A derelict freighter
designed around dread rather than jumpscares: a seeded procedural deck generator, a modular ship
kit built in Blender, a CRT suit HUD, and sound effects synthesised in code. The first chapter is playable.

`Godot 4` `GDScript` `Blender` `procedural generation`

</td>
</tr>
</table>

## ▸ in production

<table>
<tr>
<td width="50%" valign="top">

<a href="https://redfoxss.co.uk"><img src="assets/redfox.jpg" alt="RedFox website"/></a>

### [RedFox](https://redfoxss.co.uk)
**My web agency, running on a CMS I wrote.** A multi-tenant, Shopify-style platform:
one PHP codebase serves every client site with its own theme, blocks, admin, shop,
bookings and contact forms, plus per-tenant CSP, rate limiting and CSRF.
**30+ sites** built on it. I run the hosting and mail myself.

`PHP` `MariaDB` `Docker` `Apache` `self-hosted mail`

</td>
<td width="50%" valign="top">

<a href="https://cratess.com"><img src="assets/cratess-market.jpg" alt="Cratess market"/></a>

### [Cratess](https://cratess.com)
**A free browser stock-market game, with rubber ducks.** A real **order-book market**
(bids, asks, spreads) with NPC market makers, crates across **7 rarity tiers**, fusion,
auctions, clans, gifting, friends/chat, daily streaks, arcade mini-games and Stripe
payments. Live now, [go play it](https://cratess.com).

`PHP MVC` `MariaDB` `Stripe` `cron-driven NPC traders`

</td>
</tr>
</table>

## ▸ earlier projects

<table>
<tr>
<td width="33%" valign="top">

### [hardpoint](https://github.com/Jammore1203/hardpoint)
A 2002-console-style multiplayer arena FPS in **28k lines of Rust**. 12 maps, 5 modes,
25 weapons, bots that play the objective, authoritative UDP netcode.
**Every texture, mesh, sound and music track is generated in code.** No asset folder.

</td>
<td width="33%" valign="top">

### [flybrain-trader](https://github.com/Jammore1203/flybrain-trader)
A **complete fruit-fly brain** (FlyWire: 138,639 neurons, 15M synapses) simulated
on the GPU, rewarded with dopamine for good trades. A population **evolves** on a year
of BTC history, and the champion trades live.

</td>
<td width="33%" valign="top">

### [jarvis](https://github.com/Jammore1203/jarvis)
My personal AI agent on the **Claude Agent SDK** (now retired). It lived in Telegram, talked
back with local TTS, read mail, calendar and location, and kept an Obsidian vault as memory.
It also **rewrote its own self-model**.

</td>
</tr>
<tr>
<td width="33%" valign="top">

### [git-autosync](https://github.com/Jammore1203/git-autosync)
Hourly commit+push on a systemd timer, which **refuses to leak**: secret scanning,
per-repo denylists, size caps, desktop alerts.

</td>
<td width="33%" valign="top">

### [dotfiles](https://github.com/Jammore1203/dotfiles)
Gruvbox everything on Arch + Plasma. kitty, starship, a hand-tuned EQ for my
headphones, and K95 G-key macros.

</td>
<td width="33%" valign="top">

### [pacman](https://github.com/Jammore1203/pacman)
Pac-Man, but with guns. Generated maps, a hotbar and a leaderboard, in vanilla JS.

</td>
</tr>
</table>

## ▸ small tools, unusual languages

Each one is a small, useful command-line tool with tests and CI, written in a language people rarely pick.

<table>
<tr>
<td width="33%" valign="top">

**[fstat](https://github.com/Jammore1203/fstat)** · `Fortran`<br/>
Mean, percentiles, stddev and a histogram for any column of numbers. Welford variance, merge sort.

</td>
<td width="33%" valign="top">

**[cronnext](https://github.com/Jammore1203/cronnext)** · `Ada`<br/>
Explains a cron expression and lists its next run times. Pure calendar maths, no time-zone traps.

</td>
<td width="33%" valign="top">

**[hexview](https://github.com/Jammore1203/hexview)** · `Pascal`<br/>
<code>hexdump -C</code>-identical dumps plus streaming byte-pattern search with <code>??</code> wildcards.

</td>
</tr>
<tr>
<td width="33%" valign="top">

**[dupefind](https://github.com/Jammore1203/dupefind)** · `Zig`<br/>
Duplicate-file finder: size, then first-4K BLAKE3, then full hash. Knows hard links aren't dupes.

</td>
<td width="33%" valign="top">

**[csvq](https://github.com/Jammore1203/csvq)** · `Haskell`<br/>
<code>csvq sales.csv where region = North sort revenue desc</code>. Hand-written RFC 4180 parser.

</td>
<td width="33%" valign="top">

**[linkcheck](https://github.com/Jammore1203/linkcheck)** · `Elixir`<br/>
Dead-link checker for Markdown. Concurrent with <code>Task.async_stream</code>, CI-friendly exit codes.

</td>
</tr>
<tr>
<td width="33%" valign="top">

**[pkgsolve](https://github.com/Jammore1203/pkgsolve)** · `Prolog`<br/>
Semver dependency resolver. Backtracking does the search, and it explains the conflict when nothing fits.

</td>
<td width="33%" valign="top">

**[rpncalc](https://github.com/Jammore1203/rpncalc)** · `Forth`<br/>
Programmer's RPN calculator: every result in dec/hex/oct/bin, bit ops, byte swaps, units.

</td>
<td width="33%" valign="top">

**[questlog](https://github.com/Jammore1203/Cobol)** · `COBOL`<br/>
Batch job that replays a LARP battle log, enforces the rules and prints the chronicle.

</td>
</tr>
</table>

## ▸ about

- **Based in** the UK.
- **Run** RedFox Software Solutions and Cratess.
- **Currently** shipping Sparrow and Rampart, and growing RedFox's client base.
- **Work mostly in** Rust, Python, PHP, C++, Java/Kotlin, C#, JavaScript, Bash and SQL.
- **Rule of thumb:** if it doesn't run in production, it doesn't count.

## ▸ stack

<div align="center">

![Rust](https://img.shields.io/badge/Rust-1d2021?style=flat-square&logo=rust&logoColor=fe8019)
![Python](https://img.shields.io/badge/Python-1d2021?style=flat-square&logo=python&logoColor=fabd2f)
![C++](https://img.shields.io/badge/C%2B%2B-1d2021?style=flat-square&logo=cplusplus&logoColor=83a598)
![PHP](https://img.shields.io/badge/PHP-1d2021?style=flat-square&logo=php&logoColor=83a598)
![Kotlin](https://img.shields.io/badge/Kotlin-1d2021?style=flat-square&logo=kotlin&logoColor=d3869b)
![Java](https://img.shields.io/badge/Java-1d2021?style=flat-square&logo=openjdk&logoColor=fe8019)
![C#](https://img.shields.io/badge/C%23-1d2021?style=flat-square&logo=dotnet&logoColor=d3869b)
![JavaScript](https://img.shields.io/badge/JavaScript-1d2021?style=flat-square&logo=javascript&logoColor=fabd2f)
<br/>
![Android](https://img.shields.io/badge/Android-1d2021?style=flat-square&logo=android&logoColor=b8bb26)
![Arch Linux](https://img.shields.io/badge/Arch_Linux-1d2021?style=flat-square&logo=archlinux&logoColor=83a598)
![Unreal Engine](https://img.shields.io/badge/Unreal_Engine-1d2021?style=flat-square&logo=unrealengine&logoColor=ebdbb2)
![Godot](https://img.shields.io/badge/Godot-1d2021?style=flat-square&logo=godotengine&logoColor=83a598)
![Blender](https://img.shields.io/badge/Blender-1d2021?style=flat-square&logo=blender&logoColor=fe8019)
![PyTorch](https://img.shields.io/badge/PyTorch-1d2021?style=flat-square&logo=pytorch&logoColor=fb4934)
![Claude Agent SDK](https://img.shields.io/badge/Claude_Agent_SDK-1d2021?style=flat-square&logo=anthropic&logoColor=fe8019)
<br/>
![MariaDB](https://img.shields.io/badge/MariaDB-1d2021?style=flat-square&logo=mariadb&logoColor=ebdbb2)
![Docker](https://img.shields.io/badge/Docker-1d2021?style=flat-square&logo=docker&logoColor=83a598)
![Apache](https://img.shields.io/badge/Apache-1d2021?style=flat-square&logo=apache&logoColor=fb4934)
![Stripe](https://img.shields.io/badge/Stripe-1d2021?style=flat-square&logo=stripe&logoColor=d3869b)
![QEMU](https://img.shields.io/badge/QEMU-1d2021?style=flat-square&logo=qemu&logoColor=fb4934)
![Neovim](https://img.shields.io/badge/Neovim-1d2021?style=flat-square&logo=neovim&logoColor=b8bb26)

</div>

## ▸ numbers

<div align="center">

<br/>
<img src="https://streak-stats.demolab.com?user=Jammore1203&theme=gruvbox&hide_border=true&background=1d2021" />
</div>

## ▸ lately

<!--START_SECTION:activity-->
1. ❗ Opened issue [#16](https://github.com/x86sim/x86sim/issues/16) in [x86sim/x86sim](https://github.com/x86sim/x86sim)
2. 🎉 Merged PR [#1](https://github.com/Jammore1203/larpcity/pull/1) in [Jammore1203/larpcity](https://github.com/Jammore1203/larpcity)
3. 💪 Opened PR [#1](https://github.com/Jammore1203/larpcity/pull/1) in [Jammore1203/larpcity](https://github.com/Jammore1203/larpcity)
<!--END_SECTION:activity-->

<div align="center">

<sub><code>:wq</code></sub>

</div>
