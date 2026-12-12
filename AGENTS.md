# Notes for this fork (for any AI or person working on it)

This is mmassaro7's fork of [wesbos/photo-frame-dashboard](https://github.com/wesbos/photo-frame-dashboard). Apart from
this file, `main` follows Wes's project.

**The owner's family dashboard is not here.** The `dashboard/` folder is Wes's dashboard.

| If you want to change... | Work in |
|---|---|
| The screens on the owner's frame (calendar, shopping, weather and so on) | `mmassaro7/photoframe` (private), in its `family-frame/` folder. Read `AGENTS.md` there first. |
| The public copy of that dashboard | `mmassaro7/family-frame` |
| The Home HQ kiosk app that shows the dashboard on the frame | `dashboard/kiosk` here. It is built and installed from a PC over USB, not by a deploy. |

- **"404 Not Found" on `mmassaro7/photoframe`** means you aren't signed in with access to it. It does exist.
- The branch `family-frame-community-build` holds documentation changes and a kiosk build script change meant for Wes's
  project. Leave this file out of anything sent to Wes.
