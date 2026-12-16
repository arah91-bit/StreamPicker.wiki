# From a fresh container to your first stream

You need **one source** and a player that accepts addon URLs, such as Nuvio or Stremio. If you already have a Jellyfin library, you can use that for the whole walkthrough. Stream Picker includes no accounts or media.

The pictures use a demonstration account, example network addresses and blank password fields. Use your own details. **Keep your install links private.** Anyone with a working link can use your addon.

## 1. Start Stream Picker

Already running? Go straight to **step 2**. For a fresh installation, choose one of the following methods. Either way, you can finish in the browser.

### With a Docker container manager

Create a container from the image below. The field names may vary slightly between apps.

| Field | What to enter |
| --- | --- |
| Image | `ghcr.io/arah91-bit/streampicker:latest` |
| Container name | `stream-picker` |
| TCP port | Host `8011` → container `8000` |
| Storage | Create a persistent volume and mount it at `/data`, read/write |
| Environment | Add `ADDON_SECRET` and generate a unique random value in a password manager, e.g. 48 random letters and digits |
| Restart policy | **Unless stopped** so the dashboard can restart the service |
| Init process | Enable it if the option is available |

Start the container. Keep its port on your trusted home network. Save your addon secret and back up the volume, including hidden files. This installation creates its encryption key at `/data/.config-encryption.key` when you first save a sensitive setting.

<details>
<summary><strong>With Docker Compose instead</strong> · click to show the commands</summary>

For a new installation, use Bash with Docker Compose, curl and OpenSSL. This downloads the Compose file, generates both secrets and starts the service. It stops if the installation folder already exists.

```bash
(
  set -eu
  umask 077
  mkdir stream-picker
  cd stream-picker
  curl -fsSLO https://raw.githubusercontent.com/arah91-bit/StreamPicker/main/docker-compose.yml
  secret=$(openssl rand -hex 24)
  printf 'ADDON_SECRET=%s\n' "$secret" > .env
  mkdir secrets
  openssl rand -out secrets/stream-picker-config.key 32
  chmod 400 secrets/stream-picker-config.key
  docker compose up -d
)
```

For later commands, enter the directory with `cd stream-picker`. Check `docker compose ps` for a healthy service. Back up `.env` and `data/` and keep a secure separate copy of `secrets/stream-picker-config.key`. This installation mounts that key read-only. Retain the original key when upgrading.

</details>

## 2. Create your dashboard account

Open `http://192.168.1.50:8011/` in a browser on your home network. Replace `192.168.1.50` with the IP address of your Docker host. You can usually find it in your router’s connected devices or the server’s network settings.

Choose a username and a new password of at least 12 characters. Type the password twice and click **Create account**. The dashboard password is separate from the addon secret.

![First visit with fields for username, password and confirmation](https://raw.githubusercontent.com/wiki/arah91-bit/StreamPicker/images/01-account.png)

Click **Continue to dashboard**. When the browser asks you to sign in, enter the account you just created.

![Account created with the Continue to dashboard button](https://raw.githubusercontent.com/wiki/arah91-bit/StreamPicker/images/02-continue.png)

## 3. Choose one source

On **Set up your streams**, a gray switch means off. Click a switch to make it green and reveal the fields. Leave everything you don’t use off. Scroll past **Debrid services** for Usenet, Jellyfin and other addons.

![The setup page with the four debrid switches off](https://raw.githubusercontent.com/wiki/arah91-bit/StreamPicker/images/03-wizard.png)

### A. I have a debrid account

Turn on your provider. Follow **where is my key?**, sign in to your provider and copy the API key into the field. One key is enough.

![TorBox enabled with a link to find the API key and an empty key field](https://raw.githubusercontent.com/wiki/arah91-bit/StreamPicker/images/04-debrid.png)

Stream Picker uses your key to configure Comet and StremThru. Use servers you trust. If you run your own, enter their addresses in **Advanced** before submitting. Continue to **step 4**.

### B. I have a Usenet provider and a Newznab indexer

This route requires two cards. First set up your provider in InfiniDysk. Then turn on **Usenet indexers** in Stream Picker. Enter a name, the indexer’s API endpoint (often ending in `/api`) and its API key. **Add indexer** creates another row.

![Usenet indexer row with name, API URL and API key](https://raw.githubusercontent.com/wiki/arah91-bit/StreamPicker/images/05-indexer.png)

Scroll to **Usenet mount & automation**. Turn on **InfiniDysk** and enter the base URL the container can reach, plus the WebDAV username and password. Its optional API key lets the dashboard show the queue. The indexer finds releases and the mount supplies the bytes for playback.

![InfiniDysk connection with WebDAV user, password and optional queue key](https://raw.githubusercontent.com/wiki/arah91-bit/StreamPicker/images/06-mount.png)

Continue to **step 4**. If you use **Easynews** on its own, open **Connect → Sources → Easynews** instead. Enter the login, choose **Test**, then **Save sources**. Set the player address under **Tune → Addon identity**, save and restart. Continue at **step 6**.

### C. I have a Jellyfin library

Turn on **Jellyfin library**. Use your Jellyfin server’s base address, such as `http://192.168.1.60:8096`, and a dedicated non-admin account with playback access to the library. Inside the Stream Picker container, `localhost` points back to Stream Picker itself.

![Jellyfin card with an example server and playback account](https://raw.githubusercontent.com/wiki/arah91-bit/StreamPicker/images/07-library.png)

### D. I have another addon

Under **More sources of streams**, turn on **Another Nuvio/Stremio addon**. Give it a name and paste its full manifest URL. The addon needs to return playable streams. For other options, see the [detailed setup reference](https://github.com/arah91-bit/StreamPicker/blob/main/SETUP.md) or [private tracker guide](https://github.com/arah91-bit/StreamPicker/blob/main/PRIVATE_TRACKERS.md).

## 4. Tell the player where to connect

Scroll to **Player address**. Type the address of **Stream Picker** in **Server URL**. Leave off `/setup` and any secret. At home, this is usually the same address you opened in step 2. A TV interprets `localhost` as the TV itself. For remote viewing use your own HTTPS address.

![Player address with an example home network URL and Test address button](https://raw.githubusercontent.com/wiki/arah91-bit/StreamPicker/images/08-address.png)

Choose **Test address**. It checks the route from the container back to this server. Also make sure your player can reach that address. If your router cannot reach its own public name from inside your home, check local DNS or try the LAN address first.

## 5. Test your source and finish

Click **Set up my streams** once. Leave the page open while the checks run.

![The Set up my streams button at the bottom of the wizard](https://raw.githubusercontent.com/wiki/arah91-bit/StreamPicker/images/09-setup.png)

**If you see red**, read the message beside the service. In this example an incorrect Jellyfin path returned HTTP 404. Correct the URL and click **Set up my streams** again. If a different source has passed, you can choose **Edit and retry** to fix the failed one before continuing.

![Example of a failed Jellyfin check with a retry prompt](https://raw.githubusercontent.com/wiki/arah91-bit/StreamPicker/images/10-retry.png)

**When your source has a green check**, click **Finish →**. The service restarts and takes you to Home. If the page does not return, check the container’s restart policy and open the dashboard again.

![Successful Jellyfin check and the Finish button](https://raw.githubusercontent.com/wiki/arah91-bit/StreamPicker/images/11-finish.png)

## 6. Add the fast and best-quality pickers

On **Home**, find **Add to Nuvio/Stremio**. The first link is the fast picker.

1. Click **Copy manifest URL**. In your player’s addons screen, choose the option to add an addon by URL, paste the link and confirm. On a device with a compatible app, you can also try **Open in Nuvio/Stremio**.
2. Expand **Mobile & slow-picker variants**. Copy **Auto Stream (Best Quality)** and install it the same way. This picker spends longer checking results. You can keep both installed.
3. For a phone or tablet, the mobile versions are available in the same list.

![Home with the fast picker link and the best quality and mobile versions expanded. YOUR-SECRET replaces the real secret.](https://raw.githubusercontent.com/wiki/arah91-bit/StreamPicker/images/12-install.png)

Use the links from **your own dashboard**. The picture uses `YOUR-SECRET` as a placeholder. Never post a real manifest URL in an issue or screenshot.

## 7. Check playback

Open a title you know your source has. Start the fast result, listen for the expected audio track and seek ahead. Repeat with the best-quality picker. If you use Jellyfin, try a title that the dedicated account can already play.

| What you see | What to check |
| --- | --- |
| No results | Retest the account under **Connect** and check the source switches. **Health** shows recent failures. |
| The addon installs but video won’t start | Check **Tune → Addon identity → Player address** from the player’s network. After changing it, save, restart and copy fresh install links. |
| Playback stalls | In **Tune → Stream path**, try **Cache on disk** with enough free disk space. Read-ahead can cover brief interruptions. A slow source can still exhaust the buffer. |
| Wrong language | Check the audio tracks in the player. Adding a TMDB key helps identify the original language. Untagged tracks can remain uncertain. |
| A change has no effect | Choose **Save changes** or **Save sources**, then **Restart addon**. For an edited Compose environment, recreate the container with `docker compose up -d`. |

Return to `/setup` to repeat the wizard. For automated installs see [AGENTS.md](https://github.com/arah91-bit/StreamPicker/blob/main/AGENTS.md).
