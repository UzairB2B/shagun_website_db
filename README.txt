# ZARIYANOOR by THS: enquiry store on GitHub Pages + Google Sheets

| File | What it is |
|---|---|
| `index.html` | Public store: shop, product, Google sign-in for customers, enquiry, My orders (chat + tracking) |
| `admin.html` | Admin panel: username + password login |
| `Code.gs` | Backend on Google Apps Script. Database = a Google Sheet. Images = your Google Drive |

Open `index.html` before setup and it runs in **demo mode** (use "Continue with demo account").

## Setup
1. **Google Sheet**: create one. **Extensions > Apps Script**, paste all of `Code.gs`.
2. In `CONFIG` set `OWNER_EMAIL` (gets enquiry and message alerts). Leave the Client ID for step 3.
3. **Customer Google sign-in**: https://console.cloud.google.com > new project > APIs & Services > OAuth consent screen (External, publish it) > Credentials > Create OAuth client ID > Web application > *Authorised JavaScript origins*: `https://yourname.github.io` (no path). Copy the Client ID and paste it in **both** `GOOGLE_CLIENT_ID` in `Code.gs` and `GOOGLE_CLIENT_ID` at the top of `index.html`.
4. In Apps Script run **setup** once and approve permissions. It creates the tabs, starter categories, the admin login and a **daily clean-up trigger** that deletes old chats.
5. **Deploy > New deployment > Web app**: Execute as *Me*, access *Anyone*. Copy the `/exec` URL and paste it as `API_URL` in `index.html` and `admin.html`. (After editing Code.gs later: Deploy > Manage deployments > pencil > New version.)
6. Upload `index.html` and `admin.html` to a GitHub repo, then Settings > Pages > main / root.

## Admin login
Username `admin`, password `zariyanoor` (first login only). **Change it immediately** in Settings > Admin login. The password is checked only on the server and stored as a salted hash; it is not in `admin.html`. After 6 wrong attempts login is locked for 15 minutes. Sessions last 6 hours. Once changed, you may delete `INITIAL_ADMIN_PASSWORD` from Code.gs.

## How customers use it
1. Sign in with Google, then fill a one-time profile: name, phone, country, city, address, "where did you hear about us". It is saved in the **Users** tab (you see it in admin > Customers).
2. Add pieces to the enquiry list and send it (website, WhatsApp, Telegram or email, as you enable in Settings). Every enquiry is saved to their account.
3. **My orders**: status timeline, **tracking ID and courier link** (when you add them), and a **chat** with you where either side can send text and photos, or continue on WhatsApp / Telegram.

## Chat and privacy
- Admin: open an enquiry, reply, attach photos, set the status and paste the Tracking ID. "Delete this chat now" removes messages and their photos from Drive.
- **Automatic delete**: a daily job removes a chat (and its photos) once its last message is older than the days in Settings (default **24**).
- Kept after chats are deleted: the customer's name, contact details, address and the order record with status and tracking.
- New message alerts are emailed (limited to one per order per 10 minutes). Free Gmail sends about 100 emails/day.

## Security
Anyone can read `index.html` / `admin.html` with Ctrl+U; they contain no secrets. The Client ID and `/exec` URL are public by design. Protection is in `Code.gs`: Google tokens verified server-side; every customer only reaches their own orders and chat; admin actions need a server session; prices recomputed on the server; only your own Drive image links are allowed in chat; uploads checked by file signature; rate limits, honeypots, random enquiry numbers (`ZN26-K7M2QX`); pages have a Content-Security-Policy. GitHub Pages cannot send HTTP security headers or a CAPTCHA (use Cloudflare in front if you need that).

## Other notes
- Do not rename Sheet tabs or header rows. Edit data through the admin.
- Images from other websites can stop working; uploading is safer. Videos are by link (mp4 / YouTube).
- Telegram cannot pre-fill a chat with a person: the site copies the enquiry text and opens your Telegram username. Set it in Settings.
- The store is a single page using `#/` links (weaker for Google search than a server-rendered site).
