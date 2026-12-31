# BTS Staff List Template

A template for hosting the staff list a VRChat world reads with [Brutus Tag System](https://github.com/PupBrutus/BrutusTagSystem) (BTS) and [AccessTXL](https://vrctxl.github.io/VPM/). Click **Use this template** to make your own copy, edit the files, and GitHub Pages publishes them for your world.

It publishes, at `https://<your-name>.github.io/<your-repo>/`:

| File | Read by | What it's for |
|---|---|---|
| `staff` | AccessTXL `AccessControlRemoteUserList` | Who is staff: staff-only areas, the BTS staff auto tag (`btsAccessTagSource`) and the staff board |
| `board.txt` | BTS `btsStaffBoard` | Board rows: name, title, picture cell (built from `board.tsv`) |
| `atlas.png` | BTS `btsStaffBoard` | Every staff picture in one image (one download instead of one per person) |

VRChat loads text and images from hosts on its allowlist for every player; other hosts only load for players who turned on **Allow Untrusted URLs**. `*.github.io` is on the list; `raw.githubusercontent.com` is not, so always use the Pages URLs. VRChat loads one text file and one image every 5 seconds per world, so downloads queue behind each other.

## Setting it up

1. **Use this template** > Create a new repository. Make it public (Pages on a free account needs a public repo).
2. In your new repo: **Settings > Pages > Build and deployment > Source: GitHub Actions**. The first push to `main` (or **Actions > Publish site > Run workflow**) publishes the site.
3. Your site's address is shown under **Settings > Pages** once it's published: `https://<your-name>.github.io/<your-repo>/`, where `<your-name>` is your GitHub user or organisation name and `<your-repo>` is the repository name. The world URLs below all start with it.
4. Edit the files below and commit to `main`; each commit republishes the site. Players get changes within about 10 minutes (Pages caching), the next time they join.

| File | Edit it to |
|---|---|
| `staff` | One VRChat display name per line, exactly as VRChat shows it. This is the list that counts: only people on it get the staff tag and appear on the board. |
| `board.tsv` | Give staff a title and a picture (instructions at the top of the file). Columns are separated by a TAB. Anyone in `staff` without a row still appears, with no title and the default picture. |
| `title-order.txt` | Rank titles, top first. Staff are sorted by title, then name; in the world, staff who are in the instance move to the top. |
| `photos/` | Pictures named in `board.tsv`, plus `Default_pfp.png` for anyone without one. Any size; they are cropped square and shrunk to 128 px. Up to 63 pictures. |

The example names, titles and pictures are placeholders: replace them. (`doggobrutus` is in the example list so the BTS demo world shows one staff member "in this instance" when tested in ClientSim.)

To check a change before committing (needs Python 3): `pip install pillow`, then `python tools/build_site.py` and look in `_site/`. Problems with pictures are printed and skipped; they never stop the lists from publishing.

## In your world

Needs [BTS](https://github.com/PupBrutus/BrutusTagSystem) 3.1.0 or later, with TXL - CommonTXL 2.1.1+ and TXL - AccessTXL 1.3.0+. In the VCC, add both listings (`https://pupbrutus.github.io/BrutusTagSystem/index.json` and Texelsaur's `https://vrctxl.github.io/VPM/index.json`) and add *Brutus Tag System*: the VCC installs CommonTXL and AccessTXL with it.

1. **Staff list.**
   1. From `Packages/TXL - AccessTXL/Runtime/Prefabs/User Lists/`, drag **Remote Whitelist** (an `AccessControlRemoteUserList`) into your scene. Set its URL to `https://<your-name>.github.io/<your-repo>/staff` and leave the list format on one name per line (the default).
   2. Also drag in **Static Whitelist** (an `AccessControlUserList`) and type in a few names: it's the fallback for when the download fails.
   3. Optional: for staff-only areas, add both lists as user sources of an AccessTXL `AccessControl` (see AccessTXL's own docs).
2. **Staff tag** (a "Staff" tag that appears above staff members' heads automatically; they don't pick it from the menu).
   1. Find your Staff tag's **tag id**: its position in your BTS tag config's *Tag Sprites* list, counting from 0. BTS's example config already ends with `Staff.png` as tag **31**. If you use your own config, append a Staff image and bake (**Tools > Brutus Tag System > Bake Tag Meshes**). Don't make a menu button for it.
   2. In your scene, create an empty GameObject that stays active (for example `Staff Tag Source`) and add the **btsAccessTagSource** component (Add Component > search "btsAccessTagSource").
   3. In its *Lists* field, set the size to 2 and drag in the Remote Whitelist and the Static Whitelist from step 1.
   4. Select `btsTagDisplay` (under `BTS` in your scene). Drag `Staff Tag Source` into *Auto Tag Source*, and type the tag id into *Auto Tag Id* (for example `31`).
   5. To test, put your own VRChat display name in `staff` (and the Static Whitelist), then Build & Test: the Staff tag shows on top of your own tags. The downloaded list arrives a few seconds after you join.

   Never put a keypad list (`AccessControlDynamicUserList`) in *Lists*: anyone who learns the code would get a tag that tells everyone they're staff. BTS removes one if you try. Full details: the BTS README, "Auto tag".
3. **Staff board** (optional: a panel listing your staff, who is in the instance, and where).
   1. Create an empty GameObject that stays active (for example `Staff Board Data`) and add the **btsStaffBoard** component.
   2. Set *Board Url* to `https://<your-name>.github.io/<your-repo>/board.txt` and *Atlas Url* to `https://<your-name>.github.io/<your-repo>/atlas.png`.
   3. Build the display itself: UI rows with a **btsStaffBoardView**, added to the board's *Views*. The BTS README, "Staff board", explains the rows step by step, and the BTS demo scene (`Demo/TagSetupScene`, *Staff Board (wall)*) has a finished one you can copy. The board shows as many people as its *Max Staff* and your rows allow; anyone past that isn't shown.

Who appears where is decided on each player's own client from the downloaded list, so a modded client can't make itself look like staff to others. The board is display only; the tag and the access lists are what count.

## Adding another list

To publish another plain list (for example `hosts` for an event-host area), add the file to the repo root and its name to `LISTS` at the top of `tools/build_site.py`. Point another `AccessControlRemoteUserList` at `https://<your-name>.github.io/<your-repo>/hosts`.

## Licence

MIT. Use it however you like.
