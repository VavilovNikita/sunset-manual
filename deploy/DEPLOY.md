# Deploying the manual on the VPS

Commands are shown with `sudo`; when logged in as root (as on the hotel VPS), leave it out.

The manual is served at `https://sunsetsamui.com/manual/` by the nginx that already runs on the host. Anyone signed in to the admin as staff can open it; anyone else is sent to the staff sign-in page and back.
The check is the web app's `GET /api/session/staff-check` (sunset-beach), so that has to be deployed first.
Nothing else on the server changes.

## One time

```
cd ~
git clone git@github.com:VavilovNikita/sunset-manual.git   # or https, same as the other repos
cd ~/sunset-manual
./deploy/publish.sh                                         # copies site/ to /var/www/sunset-manual
```

Create the parent folder of the auth cache once (nginx creates only the last folder of a `proxy_cache_path`, and this server has no `/var/cache/nginx`):

```
sudo mkdir -p /var/cache/nginx && sudo chmod 755 /var/cache/nginx
```

Then edit `/etc/nginx/sites-available/sunsetsamui` (keep a dated copy first): put the `proxy_cache_path` line from `deploy/nginx-manual.conf` at the top, outside the server blocks, and the `location` blocks inside the `server { listen 443 ... }` block.

```
sudo nginx -t && sudo systemctl reload nginx
```

Check it works:

- `curl -sI https://sunsetsamui.com/manual/` answers `302` to `/login?callbackUrl=/manual/`.
- In a browser: sign in at `/login` and open `/manual/`, the manual opens. Sign out and reload, you are back on the sign-in page.
- `curl -sI https://sunsetsamui.com/` and `https://sunsetsamui.com/api/actuator/health` are unchanged.

## Every update

Nothing to do on the server: a push to `main` publishes by itself (`.github/workflows/deploy.yml`, also startable by hand from the Actions tab, *Run workflow*).

1. `check` builds `site/` from `src/` and fails with *site/ is not rebuilt from src/, run the build and commit* if the committed `site/` differs. Nothing is deployed then.
2. `deploy` signs in to the server, runs `git pull --ff-only` and `./deploy/publish.sh` in `~/sunset-manual`, then expects `https://sunsetsamui.com/manual/` to answer `302` (if Cloudflare challenges the server's own request, it compares the published `updates.json` with the clone's instead).

It publishes nothing if the clone on the server has any change, untracked file or commit of its own, or if `main` has moved past the checked commit (the run for the newer commit publishes it). Never edit files in that clone.

The repository needs three Actions secrets (Settings → Secrets and variables → Actions), with the same values as in sunset-beach: `VPS_HOST`, `VPS_USER`, `VPS_SSH_KEY`. `VPS_USER` is root, or a user who can `sudo` without a password.

By hand, if Actions is not available:

```
cd ~/sunset-manual && git pull --ff-only && ./deploy/publish.sh
```

## From the shared password (October 2026) to the staff login

The first version used nginx basic auth. Create `/var/cache/nginx` as above, replace its two `location` blocks with the ones above, and add the `proxy_cache_path` line. After the reload, `/etc/nginx/sunset-manual.htpasswd` is no longer read and can be deleted.
