# n0yd's PKGBUILDs

PKGBUILDs for native PC ports, recompilations and reimplementations of classic games, plus a few related tools. All of them are published on the [AUR](https://aur.archlinux.org/packages?K=n0yd&SeB=m) under the maintainer **n0yd**, and most are also available prebuilt from the [n0yd pacman repository](#pacman-repository).

None of these packages contain game data. Ports that need the original game ask for your own legally obtained disc image or game files on first start.

## Packages

| Package | Version | Description | Upstream | In repo |
|---|---|---|---|---|
| [crazy-diamond-bin](crazy-diamond-bin) | 1.6.1-1 | Native download manager with video, torrents and queues (a Slint/Qt fork of Prism, no web view) | [sxdot/crazy-diamond](https://github.com/sxdot/crazy-diamond) | Yes |
| [decomp-buddy](decomp-buddy) | 0.38.0-1 | Sets up the PC build of a decomp/recomp repo so you only drop in your game (built from source, uses system Electron) | [TanookiStudios/decomp-buddy](https://github.com/TanookiStudios/decomp-buddy) | Yes |
| [gt-mod-manager-bin](gt-mod-manager-bin) | 1.8.0-1 | Desktop mod manager for GT3 Revisited and GT4 Revisited, packaged from the official Linux AppImage | [sxdot/GT-Mod-Manager](https://github.com/sxdot/GT-Mod-Manager) | Yes |
| [gt3-revisited-bin](gt3-revisited-bin) | 0.10.0-1 | Open reimplementation of the Gran Turismo 3 A-Spec engine | [matt-pulsipher/GT3-revisited](https://github.com/matt-pulsipher/GT3-revisited) | Yes |
| [gt3-revisited-git](gt3-revisited-git) | latest commit | Gran Turismo 3 A-Spec reimplementation, built from the latest Git commit | [matt-pulsipher/GT3-revisited](https://github.com/matt-pulsipher/GT3-revisited) | No (AUR only) |
| [gt4-revisited-bin](gt4-revisited-bin) | 0.3.0-1 | Native reimplementation of Gran Turismo 4 using your own disc image | [matt-pulsipher/GT4-revisited](https://github.com/matt-pulsipher/GT4-revisited) | Yes |
| [gt4-revisited-git](gt4-revisited-git) | latest commit | Gran Turismo 4 reimplementation, built from the latest Git commit | [matt-pulsipher/GT4-revisited](https://github.com/matt-pulsipher/GT4-revisited) | No (AUR only) |
| [gt4-rspec-bin](gt4-rspec-bin) | 1.2.0rc1-1 | GT4 R-Spec (formerly GT4 SpecII Revisited, `gt4-specii-revisited-bin`): native reimplementation of Gran Turismo 4 Spec II, using your own disc image | [sxdot/GT4-SpecII-Revisited](https://github.com/sxdot/GT4-SpecII-Revisited) | Yes |
| [jsrf-launcher-bin](jsrf-launcher-bin) | 1:v3k-1 | Launcher for the native recompilation of Jet Set Radio Future (Xbox) | [Miggas/JSRF-Recomp](https://github.com/Miggas/JSRF-Recomp) | Yes |
| [ngbrecomp-bin](ngbrecomp-bin) | 1.2.4-1 | Ninja Gaiden Black Recompiled, packaged from the official Linux AppImage | [gamboozino/ngbrecomp](https://github.com/gamboozino/ngbrecomp) | Yes |
| [nhl-hitz-pro-bin](nhl-hitz-pro-bin) | 1.1.6-1 | Native Linux recompilation of NHL Hitz Pro for the original Xbox | [dalves408/nhlhitzpro-recomp](https://github.com/dalves408/nhlhitzpro-recomp) | Yes |
| [opencmr2-git](opencmr2-git) | latest commit | Open-source native Linux port of Colin McRae Rally 2.0 | [pablocpas/OpenCMR2](https://github.com/pablocpas/OpenCMR2) | No (AUR only) |
| [overbright-bin](overbright-bin) | 0.17.0-1 | Native reimplementation of Need for Speed: Underground 2 in Rust and wgpu (needs the original PC game files) | [j0braun/overbright](https://github.com/j0braun/overbright) | Yes |
| [project-avalanche-bin](project-avalanche-bin) | 0.4.4-2 | Native Linux port of SSX (2012) | [MnkyArts/ProjectAvalanche](https://github.com/MnkyArts/ProjectAvalanche) | Yes |
| [r4ge-bin](r4ge-bin) | 1.0.4-1 | Godot reimplementation of Ridge Racer Type 4 using data from your own US disc image | [snake_p/r4ge](https://gitlab.com/snake_p/r4ge) | Yes |
| [re-amped2](re-amped2) | 0.6.4-1 | Installer for RE-Amped2, a native PC port of Amped 2 | [Nico-D-eu/RE-Amped2](https://github.com/Nico-D-eu/RE-Amped2) | Yes |
| [sbx-pc-bin](sbx-pc-bin) | 0.6.1-2 | Shutoko Battle X PC port (upstream Linux Vulkan build) | [ludusregard/SBX-PC](https://github.com/ludusregard/SBX-PC) | Yes |
| [takedawn-bin](takedawn-bin) | 0.3.1-1 | Native port of Burnout 3: Takedown for the original Xbox (needs your own disc) | [xenophobentx/takedawn](https://github.com/xenophobentx/takedawn) | Yes |
| [thps2x-recompiled-bin](thps2x-recompiled-bin) | 2.0.2-2 | Native static recompilation and launcher for Tony Hawk's Pro Skater 2X (Xbox, USA) | [almost-drowned-rat/THPS2X-Recompiled](https://github.com/almost-drowned-rat/THPS2X-Recompiled) | Yes |
| [tourist-trophy-rspec-bin](tourist-trophy-rspec-bin) | 1.1.0-1 | Native reimplementation of Tourist Trophy with the R-Spec menu and online battles, using your own disc image | [sxdot/Tourist-Trophy-R-Spec](https://github.com/sxdot/Tourist-Trophy-R-Spec) | Yes |
| [windwakerhd-bin](windwakerhd-bin) | 0.6.2-1 | Native PC port of The Legend of Zelda: The Wind Waker HD (needs your own game dump) | [ZeldaWWHDRecomp/ZeldaWWHDRecomp](https://github.com/ZeldaWWHDRecomp/ZeldaWWHDRecomp) | Yes |

Packages marked "AUR only" are `-git` packages, which build from the latest upstream commit, so there is no fixed release to host.

The `-bin` packages repackage official upstream releases; the `-git` packages build from source.

## Installing from the AUR

With an AUR helper such as [paru](https://github.com/Morganamilo/paru) or [yay](https://github.com/Jguer/yay):

```bash
paru -S windwakerhd-bin
```

Or by hand, with `makepkg`:

```bash
git clone https://aur.archlinux.org/windwakerhd-bin.git
cd windwakerhd-bin
makepkg -si
```

You can also build straight from this repository: `cd` into a package's folder and run `makepkg -si`.

## Pacman repository

The packages marked "Yes" above are available prebuilt and signed from **https://n0yd.chickenkiller.com**, so you can install and update them with plain `pacman`, with nothing to build.

### 1. Trust the signing key

Import the repository's signing key from keys.openpgp.org and locally sign it (run once per machine):

```bash
sudo pacman-key --keyserver hkps://keys.openpgp.org --recv-keys 9BBE088B5E3FCF8C0303A6F9C235DB1E2D2951AE
sudo pacman-key --lsign-key 9BBE088B5E3FCF8C0303A6F9C235DB1E2D2951AE
```

If the keyserver can't be reached, import the same key from the repository server instead:

```bash
curl -s https://n0yd.chickenkiller.com/n0yd.asc | sudo pacman-key --add -
sudo pacman-key --lsign-key 9BBE088B5E3FCF8C0303A6F9C235DB1E2D2951AE
```

Either way, check that `pacman-key --finger 9BBE088B5E3FCF8C0303A6F9C235DB1E2D2951AE` shows that exact fingerprint.

### 2. Add the repository

Add this to the end of `/etc/pacman.conf`:

```ini
[n0yd]
SigLevel = Required DatabaseOptional
Server = https://n0yd.chickenkiller.com/$arch
```

### 3. Install

```bash
sudo pacman -Syu windwakerhd-bin
```

From then on, `sudo pacman -Syu` keeps them up to date along with the rest of your system. To see everything the repository offers:

```bash
pacman -Sl n0yd
```

### Removing the repository

Delete the `[n0yd]` section from `/etc/pacman.conf`, then run `sudo pacman -Sy`. Packages you installed stay installed; remove them with `sudo pacman -Rns <package>` if you want them gone.

## Updates

The packages are checked daily for new upstream releases. When one appears, the PKGBUILD is updated, built, and pushed to the AUR, this repository, and the pacman repository.

## Reporting problems

For packaging problems (a missing dependency, a broken build, a wrong desktop entry), open an issue here or comment on the package's AUR page. For problems with the game or program itself, please report them to the upstream project linked in the table.

## License

The PKGBUILDs and supporting files in this repository are released under the [0BSD license](LICENSE). The software they package is covered by its own upstream licenses, which each PKGBUILD lists.
