# After you install

The installer ends with a list like this:

```
Done.
  flowy      https://selfhostit.your-tailnet.ts.net:8092
             setup code: K7QM-4XRP
```

Here is what to do next, and what to try when something doesn't open.

## 1. Make your account

Open the app's address and type its [setup code](words.md#setup-code). The code is there so nobody else who finds a
fresh install can claim it, and it is only needed once. Then create your account: you become
the app's **[owner](words.md#owner-and-member)**, who can add people and open the [admin page](words.md#admin-page) (`/_/`) with the same email
and password.

Lost the code? If you have the [selfhostit command](updates-and-backups.md#one-command-selfhostit-update),
it shows the code until the first account exists, with the app's addresses:

```sh
selfhostit info flowy
```

Without it, the code is in the app's folder:

```sh
sudo cat ~/selfhostit/flowy/pb_data/setup_code   # your folder and app
```

## 2. Add your household

Nobody can sign themselves up, so the owner adds everyone else:

| App | How |
|---|---|
| Splitwiz | The setup screen asks for both people at once. That's all. |
| should-we | No accounts. Start a decision, tap **Share** and send the link. |
| Flowy, Troye, Shoppa, Calio, Reckon | Open the admin page, the app's address with `/_/` at the end, and sign in as the owner. Then **users** > **New record**: their email, a password and the role `member`. Send them the address and the password. |
| Pusere | In the app, open **People** (under **Settings**, or at the bottom of the page in 0.1), add their name and email, and send them the message it shows. |

Each person only sees their own data in Flowy, Troye and Reckon. In Shoppa and Calio the household
shares one list and one calendar. In Pusere you see each other's live location unless one of
you pauses, and a day of the other's history only when they share it.

## 3. Put it on your phones

On each phone, install the [Tailscale](words.md#tailscale) app and sign in with your Tailscale account (for someone
else's phone, [share the machine](phones.md#tailscale-recommended) with their account). Then open the app's [`https://`](words.md#https) address, sign in and add it
to the home screen: [how, on Android and iPhone](phones.md#install-the-app-on-the-phone).
Turn on notifications in the app's settings if it has them.

**Pusere** needs one more app on each phone, OwnTracks, to report the location. In Pusere,
tap **Add a phone** (under **Settings**, or further down the page in 0.1): it goes through the
steps.

## 4. Keep it safe and current

- **Update:** run the installer again, or `selfhostit update all` with the
  [selfhostit command](updates-and-backups.md#one-command-selfhostit-update).
- **Backups:** each app keeps a [backup](words.md#backup) of its database every night. Copy them somewhere
  else too: [updates and backups](updates-and-backups.md).
- **Check:** `selfhostit check` looks for common mistakes, such as an app open to your network.

Want another app later? Run the installer again and pick it, or name it:
`curl -fsSL https://github.com/selfhostit/docs/releases/latest/download/install.sh | sh -s -- calio`.
The apps you already have keep their settings and data.

## When something doesn't open

**`http://localhost:8092` doesn't open from my laptop or phone.** That [address](words.md#localhost) only works on
the machine the apps run on: the apps answer nowhere else, on purpose. Run the installer
again and say yes to Tailscale, or follow [phones](phones.md) for a [reverse proxy](words.md#reverse-proxy). To look
once from your laptop without either, forward the [port](words.md#port) over [SSH](words.md#ssh):
`ssh -L 8092:127.0.0.1:8092 you@homeserver.local`, then open `http://localhost:8092` on the laptop.

**The Tailscale address says "connection refused" or doesn't load.** Check that:

- it starts with `https://`, not `http://`;
- the phone or laptop has the Tailscale app on and is signed in to the same account, or the
  `selfhostit` machine is shared with its account;
- the installer finished its Tailscale step. If it stopped at "HTTPS is not on for your
  tailnet yet", allow HTTPS with the link it showed and run it again.

**"Port is already allocated" or another app opens instead.** Run the installer again: it moves
an app to the next free port and lists the new address. To pick a port yourself, change it in
the app's `.env` and run the installer again.

**"permission denied" talking to Docker.** Run the installer with `sudo` in front of `sh`
(`... | sudo sh`), or sign out and in again after [Docker](words.md#docker) was installed, so your account is in
the `docker` group.

**An app stopped or keeps restarting.** See what it says: `cd ~/selfhostit/flowy && docker compose logs --tail 50`
(your folder and app). On a Synology, Container Manager > Project > the app > Log shows the same.

**Still stuck?** Open an issue in the app's repository with what you ran and what it printed,
or write to kalfasyan@pm.me.
