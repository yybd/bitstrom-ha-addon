# Bitstrom

Your radio, podcasts and music library, played bit-perfect on the players in
your home.

## How it works

The add-on runs the Bitstrom server. Its web app (the **Open web UI**
button, or `http://<home-assistant>:17770`) is the full Bitstrom app: your
library, Search (radio directories, podcasts, streaming services, media
servers, music folders), and the player bar for whichever player you choose.

Players are controlled over your network; audio goes from the source straight
to the player, never converted. Music from folders is served to players by
the add-on's file server on port 17771.

## Configuration

| Option | Default | |
| --- | --- | --- |
| `library_dir` | `/share/bitstrom` | The folder holding `bitstrom-library.json` and `bitstrom-settings.json`. |
| `log_level` | `info` | How much the **Log** tab says: `debug`, `info`, `warn` or `error`. |

**Sharing with your other devices.** The phone and desktop apps keep the
library in a folder you choose. Make it the same folder everywhere and every
device shares one library and one set of settings (players, media servers,
Search sources), kept in step continuously. With Home Assistant, a folder
under `/share` that is synced with your other devices works well (for
example with the Samba share add-on, Syncthing or Nextcloud). Passwords and
keys stay where they were entered.

**Music folders.** Folders under `/media` (read-only) and `/share` can be
added in the app under Search → Add or edit sources → Music folders.

## Opening Bitstrom

- **In Home Assistant:** the **Bitstrom** item in the sidebar, or **Open
  web UI** on the add-on's page. This works wherever Home Assistant does —
  over https and Nabu Casa too — and needs a Home Assistant administrator.
- **On the dashboard:** the [Bitstrom card](https://github.com/yybd/bitstrom-card)
  (HACS) finds the add-on by itself; it can show the whole app, or the player
  bar alone.
- **On the home network:** `http://<home-assistant>:17770`, and the Bitstrom
  phone and desktop apps find the add-on by themselves.

## Network

The add-on uses the host network: players and media servers are found by
multicast (SSDP / mDNS), and players must reach the file server. Ports:
`17770` (app and API — also what the sidebar opens) and `17771` (file
server).

## When something does not work

The add-on's **Log** tab says, at start, the version, each music folder and
whether it can be read, and the players and media servers saved; and while
it runs, which player was connected to, what was asked to play, an error a
player reports and a file that could not be served, with the reason. Set
`log_level` to `debug` for every request and each command sent to a player,
and back to `info` afterwards.

In the app, **Settings → Copy diagnostics** puts the server's set-up and its
last log lines on the clipboard, with no password, token or key in it —
ready to paste into an issue.

## Support

Issues and questions: https://github.com/yybd/bitstrom-ha-addon/issues
