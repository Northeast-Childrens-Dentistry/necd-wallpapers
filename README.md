# NECD Wallpapers

Desktop wallpapers for Northeast Children's Dentistry PCs, both necdos and Windows.

```
1920x1080/   full HD screens
3840x2160/   4K screens
```

Each folder has the same 25 files, named after the art: `NECD-Desktop.png`,
`NECD-Doodle-Cream-Color.png`, `NECD-Super-Kid.png`, and so on.

Every file has a fixed web address you can download it from:

```
https://raw.githubusercontent.com/Northeast-Childrens-Dentistry/necd-wallpapers/main/<size>/<name>.png
```

## Cheat sheet

```bash
cd ~/Documents/Dev/Distro\ Creation/necd-wallpapers && git pull

# One-time setup (Arch)
sudo pacman -S chromium python-pillow python-numpy python-scipy ffmpeg

# New wallpaper: a background colour plus any image (saved as NECD-<Name>)
python3 make-wallpapers.py add Wemby --bg black --art ~/Downloads/wemby.png
python3 make-wallpapers.py add Wemby --bg "#0b1f3a" --art ~/Downloads/wemby.png --no-logos  # change it
xdg-open 1920x1080/NECD-Wemby.png                                                        # check it
python3 make-wallpapers.py remove Wemby                                                  # delete it

# Re-render the brand set after changing art in src/ (then look at contact-sheet.png)
python3 make-wallpapers.py

# Publish: Windows PCs can download it as soon as you push. necdos needs a release:
git add -A && git commit -m "Add NECD-Wemby" && git push
gh release list --limit 1                      # find the last tag, then go one higher
gh release create v1.1.0 --generate-notes
```

**After a release:** Renovate opens a PR in necdos that changes `NECD_WALLPAPERS=` in
`build_files/build.sh`. It merges itself when the build passes, and PCs pick it up at the
next update. If no PR shows up within a day, change that line to the new tag yourself
and open the PR.

**On a Windows PC:** paste the PowerShell block under
[Windows PowerShell](#windows-powershell) below, with the wallpaper name changed.

**Where things live**

| Path | What it is |
|---|---|
| `make-wallpapers.py` | the generator: layouts in `SCENES`, colour names in `COLORS` |
| `src/` | approved brand art; `src/custom/` holds the images for one-off wallpapers |
| `custom.json` | list of one-off wallpapers, so a full re-render rebuilds them |
| `1920x1080/`, `3840x2160/` | flat PNG files for Windows and direct download (generated) |
| `share/` | what necdos copies into `/usr/share` (generated) |
| necdos `build_files/build.sh` | `NECD_WALLPAPERS=vX.Y.Z` picks which release goes into the image |

## Linux / macOS terminal

Download one wallpaper:

```bash
curl -fL --progress-bar -o ~/Pictures/NECD-Desktop.png \
  https://raw.githubusercontent.com/Northeast-Childrens-Dentistry/necd-wallpapers/main/1920x1080/NECD-Desktop.png
```

Download all of them (about 50 MB) into `~/Pictures/necd-wallpapers`:

```bash
curl -fL --progress-bar -o /tmp/necd-wallpapers.zip \
  https://github.com/Northeast-Childrens-Dentistry/necd-wallpapers/archive/refs/heads/main.zip
unzip -oq /tmp/necd-wallpapers.zip -d /tmp && rm -rf ~/Pictures/necd-wallpapers \
  && mv /tmp/necd-wallpapers-main ~/Pictures/necd-wallpapers
```

Or, if you have git (you can get updates later with `git pull`):

```bash
git clone --depth 1 https://github.com/Northeast-Childrens-Dentistry/necd-wallpapers.git ~/Pictures/necd-wallpapers
```

## Windows PowerShell

Download one wallpaper and make it the desktop background:

```powershell
$file = "$env:USERPROFILE\Pictures\NECD-Desktop.png"
Invoke-WebRequest -UseBasicParsing -OutFile $file `
  https://raw.githubusercontent.com/Northeast-Childrens-Dentistry/necd-wallpapers/main/1920x1080/NECD-Desktop.png

Add-Type -Namespace Win32 -Name Wall -MemberDefinition '[DllImport("user32.dll", CharSet=CharSet.Unicode)] public static extern int SystemParametersInfo(int a, int b, string c, int d);'
[Win32.Wall]::SystemParametersInfo(20, 0, $file, 3) | Out-Null   # 20 = set wallpaper, 3 = save + apply now
```

Download all of them into `Pictures\necd-wallpapers`:

```powershell
$zip = "$env:TEMP\necd-wallpapers.zip"
Invoke-WebRequest -UseBasicParsing -OutFile $zip `
  https://github.com/Northeast-Childrens-Dentistry/necd-wallpapers/archive/refs/heads/main.zip
Expand-Archive $zip -DestinationPath $env:TEMP -Force
Remove-Item "$env:USERPROFILE\Pictures\necd-wallpapers" -Recurse -Force -ErrorAction SilentlyContinue
Move-Item "$env:TEMP\necd-wallpapers-main" "$env:USERPROFILE\Pictures\necd-wallpapers"
```

Then open **Settings → Personalization → Background → Browse photos** and pick one.
To make Windows rotate through them, choose **Slideshow** and select that folder.

## Making a wallpaper

Needs Chrome or Chromium, `python-pillow`, `python-numpy`, `python-scipy` and `ffmpeg` with
libjxl (Arch: `sudo pacman -S chromium python-pillow python-numpy python-scipy ffmpeg`).

**A one-off wallpaper with any background colour and any image:**

```bash
python3 make-wallpapers.py add Wemby --bg black --art ~/Downloads/wemby.png
```

This copies the image into `src/custom/`, records it in `custom.json`, and writes
`NECD-Wemby` everywhere it needs to go: `1920x1080/`, `3840x2160/` and `share/wallpapers/`.

- `--bg` accepts `black`, `white`, `cream`, `ink`, the brand colours (`coral`, `blue`,
  `green`, `yellow`, `pink`, `brown`) or any CSS colour, such as `#0b1f3a`.
- `--art` accepts SVG, PNG, JPG or WebP. The image is scaled to fit, never cropped. A
  transparent PNG or an SVG looks best.
- The NECD wordmark and logo sit on the left in cream boxes. Add `--no-logos` to centre
  the art on its own.
- Run the same command again to change a wallpaper. To delete one, run
  `python3 make-wallpapers.py remove Wemby`.

This repo is public, so only add images NECD is allowed to publish.

**The brand wallpapers:** `src/` holds the approved art from the Official NECD Brand Toolkit
in Figma (file `YKCWBzQgEF2IBO5SmVTwbv`). When the art changes in Figma, copy the new SVG
over the old one (keep the same file name) and re-render everything:

```bash
python3 make-wallpapers.py            # everything, plus contact-sheet.png for review
python3 make-wallpapers.py default    # only the Doodles, NECD-Desktop and Aurora
```

New scenes and layout changes go in `SCENES` at the top of the script.

| Wallpaper | Art |
|---|---|
| NECD-Super-Kid, -Astronaut-Girl, -Three-Kids-Standing, -Kids-on-Toothpaste, -Girl-Walking-Dog, -Reading-Boy (each also `-Inverse`) | the matching SVG in `src/` |
| NECD-Planet, -Dentist-Chair | `planet.svg`, `dentist-chair.svg` |
| NECD-Logo-Cream, -Logo-Multicolor (lock and login screens) | `bubble-color.svg` |
| NECD-Doodle-* (8 colours) | Figma Doodle exports in `src/doodles/`. Cream-Color is also `NECD-Desktop` (the desktop default) and `Aurora` (first-boot screens) |

`share/` mirrors `/usr/share` on necdos: KDE wallpaper packages with one image for each screen
shape (16:9, 16:10, 4:3, 5:4), plus `backgrounds/default*.jxl`.

## Shipping to necdos

necdos copies `share/` from a tagged release of this repo into the image when the image
is built. To release your changes:

```bash
git push
gh release create v1.1.0 --generate-notes
```

Renovate then opens a PR in necdos that bumps to the new tag. Windows downloads come from
`main` and update as soon as you push.

## Font

Generating wallpapers needs `src/macan-regular.woff2`, which is licensed and kept in the private `necd-fonts` repo. Fetch it once:

```
gh api -H "Accept: application/vnd.github.raw" repos/Northeast-Childrens-Dentistry/necd-fonts/contents/web/macan-regular.woff2 > src/macan-regular.woff2
```
