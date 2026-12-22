<p align="center">
  <img src="ciq-viewer.svg" width="112" alt="CIQ View">
</p>

<h1 align="center">CIQ View</h1>

<p align="center">Test chart photos measured by ciq-worker: MTF, colour, noise, vignetting, the sensor; reports</p>

The web front end of [ciq-worker](https://github.com/ArkadiuszRaj/ciq-worker-project), the camera
image quality analysis of test chart photos: started from a folder of images, it shows them in
the browser (or in a window of its own), lets you draw regions and patch grids on a reduced
preview, runs the analysis modules (MTF, colour, noise, vignetting, the sensor and dark series)
with their options, shows the results as tables, curves and written files, keeps the run
history and builds HTML reports and portal pages. Nothing leaves the machine: the server binds
to `127.0.0.1` and only touches the folder it serves.

It was `ciq-gui`, the `frontend/` of ciq-worker's repository (its history is kept here).
ciq-worker comes from a release of CIQ (`ciq-worker-project`, the tag in `ciq.version`): `make ciq`
and the packages download its archive of each system (`tools/ciq.sh`, gh: the repository is
private) and check its SHA-256, nothing of it is compiled here; as for Photo View: the two
TypeScript applications share the one backend. A newer ciq-worker: a release of CIQ, then its tag
in `ciq.version` (and its `tests/golden` copied into `test-data/ciq/golden`).

## Installing

The packages are on the [latest release](https://github.com/ArkadiuszRaj/CIQ-View-release/releases/latest); the SHA-256 of every file is in its notes.

| system | file | how |
|--------|------|-----|
| Windows 10/11 | `ciq-viewer-<version>-win64-setup.exe` | run it: installed for you, no administrator rights; the Start menu. Not signed: SmartScreen asks once, **More info → Run anyway** |
| Windows, portable | `ciq-viewer-<version>-win64.zip` | unzip anywhere, run `ciq-viewer.exe` |
| Debian, Ubuntu | `ciq-viewer_<version>_amd64.deb` | `sudo apt install ./ciq-viewer_<version>_amd64.deb`; the menu entry, `ciq-viewer` on the command line |
| any Linux | `ciq-viewer-<version>-x86_64.AppImage` | `chmod +x` and run it |
| macOS (Apple silicon) | `ciq-viewer-<version>-macos-arm64.zip` | CIQ View.app: drag it into Applications; not signed by Apple, so the first time System Settings › Privacy & Security › Open Anyway. For the Terminal: `…-macos-arm64.tar.gz` with `./install.sh` |

The manual as PDF:
[CIQ-View-manual.pdf](https://github.com/ArkadiuszRaj/CIQ-View-release/releases/latest/download/CIQ-View-manual.pdf),
[CIQ-View-podrecznik.pdf](https://github.com/ArkadiuszRaj/CIQ-View-release/releases/latest/download/CIQ-View-podrecznik.pdf).

## Updates

CIQ View looks for a newer release by itself and offers it at the bottom right: **Upgrade** fetches it, checks it against the SHA-256 of the release and installs it, **Start the new version** opens the same files in it. **Later** and **Skip this version** keep it as it is. The server fetches it, not the browser (it is not in the browser's downloads). On Windows the installer can replace the files only once the application is closed, so right after the fetch it closes (its other windows too, asked if open), runs `setup.exe /S` and opens the new version; its steps in `%LOCALAPPDATA%\ciq-viewer\ciq-viewer-upgrade.log`.

## Running it

```sh
ciq-viewer                       # the current folder, in the browser
ciq-viewer --app ~/shots/mtf     # in a window of its own (Edge, Chrome, Chromium)
ciq-viewer ~/shots --port 5000 --no-open
```

## Using it

The manual is in the window: **Help › Manual** (F1) opens it in a window of its own, in Polish
(docs/podrecznik.md) or English (docs/manual.md), with
its screenshots. The window is the one of the whole family of Start View (its interface
manifest): a menu bar (File, Edit, View, Analysis, Help), a toolbar, the files and modules on
the left, the photo with its palette of tools or the results, the panels Module, Export and Help
on the rail at the right, a status bar; it works with a mouse and by touch.

The shared code of the window (`src/view-shell/shell/`) and of the update
(`src/view-shell/upgrade/`) is the git submodule `src/view-shell` (the View-Shell repository)
and is not changed here: fixes and additions go to View-Shell, then the submodule is moved
(`git -C src/view-shell pull && git add src/view-shell`; its `*.test.ts` run with `npm test`);
after a clone `git submodule update --init` (make does it). The interface manifest is there
too, `src/view-shell/docs/manifest-interfejsu.md`.

<img src="img/window.png" alt="The window of CIQ View" width="800">

The modules and their results are described by ciq-worker, served by CIQ View under **Help ›
Recipes of ciq-worker** (step by step with screenshots) and **Help › User manual of
ciq-worker**: [docs/frontend.md](https://github.com/ArkadiuszRaj/ciq-worker-project/blob/develop/docs/frontend.md),
`recipes.md`, `user-manual.md`.

ciq-worker is looked for as: `--worker PATH`, `$CIQ`, the one of the package
(`lib/ciq-viewer/ciq/ciq-worker`; from the sources `ciq/ciq-worker` of `make ciq`), the `bin/` of
an installation of ciq, then `PATH`. The Help (`ciq/docs`, `$CIQ_DOCS`) and the templates of the
portal pages (`ciq/templates`, `$CIQ_TEMPLATES_DIR`) come with it the same way. gnuplot (the graphs of the
sensor series) is found on `PATH`, `C:\Program Files\gnuplot\bin` or as `$GNUPLOT`.

The settings (recent folders) are in `~/.config/ciq-viewer` (Windows `%APPDATA%\ciq-viewer`),
the cache (projects of read-only folders, the profile of the app window) in
`~/.cache/ciq-viewer` (`%LOCALAPPDATA%\ciq-viewer`).

## Licence

Copyright © 2024–2026 Arkadiusz Raj. Freeware: free to use, also commercially, and to pass on
unmodified; no warranty. The full text: [LICENSE](LICENSE); the components of other authors in
a package and their licences (Node.js, fastify, React; ciq-worker's OpenCV, giflib,
nlohmann/json and LibRaw, used under the CDDL-1.0): its THIRD-PARTY-NOTICES.

