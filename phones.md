# Use them on your phones

The apps [install on a phone](words.md#web-app) from the browser, like an app from a store, and send
notifications. Phones only allow that over **[HTTPS](words.md#https)**, so each app needs an `https://`
address. Plain `http://192.168.x.x:8090` works in a browser at home, but not for those two.

Pick one of these.

## Tailscale (recommended)

> ### Tailscale is a VPN, but not that kind
>
> [Tailscale](words.md#tailscale) is a [VPN](words.md#vpn), but here that only means a private link between your
> own devices. It doesn't hide or reroute your web browsing like the VPN apps sold for
> privacy or streaming: your phone uses the internet exactly as before. (Tailscale has an
> option called "exit node" that would send your browsing through home, but you don't need
> it.)
>
> - **It is free for personal use.** The free plan has room for a household: at the time of
>   writing, up to six people with as many devices as they like.
> - **A phone runs one VPN at a time.** If you use a paid VPN app, the two take turns: turn
>   the paid one off when you want to open the apps, and back on afterwards.
> - **Everyone who uses the apps needs the Tailscale app** on their phone, signed in to your
>   account or to their own free one that you share the `selfhostit` machine with (see
>   *Keep your tailnet private* below).
> - **Battery and data use are small.** It waits quietly in the background and uses data
>   mostly when you open the apps.

[Tailscale](https://tailscale.com) is a free private network between your own devices. The
apps get an `https://` address with a real certificate that only your devices can reach, at
home and away, and you don't open anything in your router.

**With the installer.** Say yes when [the installer](README.md#quick-start) asks to set up
Tailscale (run it again if you skipped it). It then:

1. Shows a link: open it, and sign in to Tailscale or make a free account. The machine
   joins your Tailscale network as `selfhostit`.
2. The first time, shows a second link that turns on HTTPS for your Tailscale network: open
   it and allow it.
3. Lists every app's address, such as `https://selfhostit.your-tailnet.ts.net:8090` for
   Splitwiz. The [port](words.md#port) is the same as the app's port on the machine.

Then, on each phone, install the Tailscale app, sign in with the same account, and
[install the apps](#install-the-app-on-the-phone). The sign-in and the addresses stay after a
restart, and apps you add later get an address when you run the installer for them.

To sign in without the link, for example on a machine without a browser nearby, set an
[auth key](https://login.tailscale.com/admin/settings/keys):
`curl -fsSL .../install.sh | TS_AUTHKEY=tskey-... sh`.

**By hand**, if Tailscale already runs on the machine:

1. In the [admin console](https://login.tailscale.com/admin/dns), turn on **MagicDNS** and
   **HTTPS Certificates**.
2. Give each app an HTTPS port on the machine's Tailscale address:

   ```sh
   sudo tailscale serve --bg --https=8090 http://127.0.0.1:8090   # Splitwiz
   sudo tailscale serve --bg --https=8091 http://127.0.0.1:8091   # should-we
   sudo tailscale serve --bg --https=8092 http://127.0.0.1:8092   # Flowy
   sudo tailscale serve --bg --https=8093 http://127.0.0.1:8093   # Troye
   sudo tailscale serve --bg --https=8094 http://127.0.0.1:8094   # Shoppa
   sudo tailscale serve --bg --https=8095 http://127.0.0.1:8095   # Calio
   sudo tailscale serve --bg --https=8096 http://127.0.0.1:8096   # Reckon
   sudo tailscale serve --bg --https=8097 http://127.0.0.1:8097   # Pusere
   ```

   `tailscale serve status` shows the addresses. They stay after a restart.

Flowy, Troye, Shoppa, Calio, Reckon and Pusere can also join Tailscale on their own, each with its own name such as
`https://flowy.your-tailnet.ts.net`, when you install them with their own installer: see
their `docs/deploy.md`. Then each app is a separate Tailscale machine, with no port in its
address, and you share each one on its own: someone you share Flowy with can't open Calio
until you share Calio too. This page's installer instead puts every app on the one
`selfhostit` machine, so one share covers them all. Either works; pick one way per app.

Everyone who uses the apps needs to be on your tailnet. That suits a household; to share a
should-we decision with friends, use a public address instead.

**Keep your tailnet private.** Whoever gets into your Tailscale account can reach every app,
so:

- Turn on two-factor sign-in for the account you sign in to Tailscale with (Google, GitHub,
  Microsoft or Apple).
- Remove phones and computers you no longer use from the
  [machines page](https://login.tailscale.com/admin/machines), straight away for a lost one.
- Share the `selfhostit` machine with someone else's account (**Share** on the machines page)
  instead of inviting them into your tailnet, so they reach the apps and nothing else of yours.

## Your own domain with a reverse proxy

**Not for Pusere:** it holds where you are and have been, so reach it only through Tailscale.

For public addresses such as `https://splitwiz.example.com`:

- **A [NAS](words.md#nas):** its built-in [reverse proxy](words.md#reverse-proxy) with a free certificate. On a Synology, see the
  [Splitwiz Synology guide](https://github.com/selfhostit/splitwiz/blob/main/docs/synology.md).
- **A [Linux](words.md#linux) machine:** [Caddy](https://caddyserver.com) gets certificates by itself. Point a
  DNS record for each name at your home or server address, [forward port 443](words.md#port-forwarding) to the machine,
  and use a `Caddyfile` like this:

  ```
  (no-admin) {
      # keep the admin UI off the internet; open it through Tailscale or on the machine
      respond /_/* 404
      respond /api/collections/_superusers/* 404
  }
  splitwiz.example.com {
      import no-admin
      reverse_proxy 127.0.0.1:8090
  }
  should-we.example.com {
      import no-admin
      reverse_proxy 127.0.0.1:8091
  }
  flowy.example.com {
      import no-admin
      reverse_proxy 127.0.0.1:8092
  }
  ```

- **Without opening your router:** a Cloudflare Tunnel does the same from the inside.

Forward only port 443, and only to the reverse proxy. Never forward an app's own port (8090
to 8097) in your router: that serves the app over plain `http://`, so passwords cross the
internet unencrypted, and it skips the proxy. Turn off **UPnP** in the router too, so no
device on your network can open a port by itself.

**Keep the admin UI private.** Each app's [admin UI](words.md#admin-page) (`/_/`) can see and change all of its
data, and its only protection is the [owner](words.md#owner-and-member)'s password and a limit of 10 tries a minute. On a
public address, block it at the proxy as in the `Caddyfile` above, and open it through
Tailscale or on the machine itself when you need it (for example
`ssh -L 8092:127.0.0.1:8092 yourserver`, then `http://localhost:8092/_/`). A proxy that can't
block a path, such as DSM's, leaves it reachable: then use Tailscale instead, or at least a
long, unique owner password. See [Can I put the apps on the internet?](security.md#can-i-put-the-apps-on-the-internet)

## Install the app on the phone

Open the app's `https://` address on the phone and sign in. Then:

- **Android, Chrome:** ⋮ > **Install app**.
- **iPhone, Safari:** Share > **Add to Home Screen**. Notifications need iOS 16.4 or newer.

Turn on notifications in the app's settings if it has them.
