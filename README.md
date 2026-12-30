# BTS Staff List Template

A template for hosting the staff list a VRChat world reads with [Brutus Tag System](https://github.com/PupBrutus/BrutusTagSystem) (BTS) and [AccessTXL](https://vrctxl.github.io/VPM/). Click **Use this template** to make your own copy, edit the files, and GitHub Pages publishes them for your world.

It publishes, at `https://<your-name>.github.io/<your-repo>/`:

| File | Read by | What it's for |
|---|---|---|
| `staff` | AccessTXL `AccessControlRemoteUserList` | Who is staff: staff-only areas, the BTS staff auto tag (`btsAccessTagSource`) and the staff board |
| `board.txt` | BTS `btsStaffBoard` | Board rows: name, title, picture cell (built from `board.tsv`) |
| `atlas.png` | BTS `btsStaffBoard` | Every staff picture in one image (one download instead of one per person) |

VRChat only loads text and images from allowlisted hosts. `*.github.io` is one; `raw.githubusercontent.com` is not, so always use the Pages URLs. Players must have **Allow Untrusted URLs** on to see downloaded lists.

## Setting it up

1. **Use this template** > Create a new repository. Make it public (Pages on a free account needs a public repo).
2. In your new repo: **Settings > Pages > Build and deployment > Source: GitHub Actions**. The first push to `main` (or **Actions > Publish site > Run workflow**) publishes the site.
3. Edit the files below and commit to `main`. Players get changes within about 10 minutes (Pages caching), the next time they join.

| File | Edit it to |
|---|---|
| `staff` | One VRChat display name per line, exactly as VRChat shows it. Only people on this list reach the board. |
| `board.tsv` | Give staff a title and a picture (instructions at the top of the file). Columns are separated by a TAB. |
| `title-order.txt` | Rank titles, top first. Staff are sorted by title, then name. |
| `photos/` | Pictures named in `board.tsv`, plus `Default_pfp.png` for anyone without one. Any size; they are cropped square and shrunk to 128 px. Up to 63 pictures. |

The example names, titles and pictures are placeholders: replace them. (`doggobrutus` is in the example list so the BTS demo world shows one staff member "in this instance" when tested in ClientSim.)

To check a change locally: `pip install pillow`, then `python tools/build_site.py` and look in `_site/`.

## In your world

Needs BTS 3.1.0 or later, with CommonTXL and AccessTXL (the VCC installs them with BTS).

1. **Staff list.** Add an AccessTXL `AccessControlRemoteUserList` and set its URL to `https://<your-name>.github.io/<your-repo>/staff`. Add an `AccessControlUserList` with a few names as a fallback for when the download fails. Use both as sources of your staff `AccessControl` for staff-only areas.
2. **Staff tag.** Add `btsAccessTagSource` and put the two lists above in *Lists*. On `btsTagDisplay`, set *Auto Tag Source* to it and *Auto Tag Id* to your Staff tag. Never add a keypad (`AccessControlDynamicUserList`) list: anyone who learns the code would get a tag that tells everyone they're staff. BTS removes one if you try.
3. **Staff board.** On `btsStaffBoard`, set *Board Url* to `https://<your-name>.github.io/<your-repo>/board.txt` and *Atlas Url* to `.../atlas.png`. See the BTS README, "Staff board", for the displays.

Who appears where is decided on each player's own client from the downloaded list, so a modded client can't make itself look like staff to others. The board is display only; the tag and the access lists are what count.

## Adding another list

To publish another plain list (for example `hosts` for an event-host area), add the file to the repo root and its name to `LISTS` at the top of `tools/build_site.py`. Point another `AccessControlRemoteUserList` at `https://<your-name>.github.io/<your-repo>/hosts`.

## Licence

MIT. Use it however you like.
