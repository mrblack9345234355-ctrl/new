# Ride Assist — Clean Android Project (Kotlin + Jetpack Compose)

A clean, modern Android project with direct dashboard launch (no forced email login), **separate Porter vs Cab filter profiles**, **English / Tamil / Hindi multi-language UI**, **custom RideAssist icon**, **customer support (`+91 9361779086`)**, **server-verified Razorpay Checkout**, and a **Web Admin Dashboard with Remote App Update Push**.

> **Zero Secrets in APK / HTML:** `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`, and `ADMIN_TOKEN` live strictly on your backend server.

---

## Features Included

1. **Custom RideAssist Logo**
   - Matching teal→blue gradient (`#2BC9CA` → `#298EEA`) map pin + cutout checkmark.
   - Generated for all Android densities (`mipmap-mdpi` through `mipmap-xxxhdpi`), round icons, adaptive icons, and `branding/rideassist_icon_512.png`.
2. **Supported Driver Apps**
   - **Porter:** Porter Driver (`com.theporter.android.driverapp`)
   - **Cab:** Uber Driver, Ola Driver, Rapido Captain, Namma Yatri Partner
3. **Separate Porter vs Cab Filter Profiles**
   - Independent Min Fare, Min ₹/km, Max Pickup km, Max Drop km, Heading Home mode, and Avoid Areas.
4. **Multi-Language Support**
   - Instant live switching in Settings between **English**, **தமிழ் (Tamil)**, and **हिन्दी (Hindi)**.
5. **Customer Support (`9361779086`)**
   - One-tap **Call** and **WhatsApp** buttons inside Settings (remotely editable from the Admin Dashboard).
6. **Admin Dashboard Web Panel + Remote App Updates (`admin_panel/index.html`)**
   - Open `admin_panel/index.html` in any browser (works immediately in **Demo Preview Mode**, or connect to your live Node.js/Supabase backend using your server's `ADMIN_TOKEN`).
   - Push **Remote APK Updates** (`latest_version_code`, `latest_version_name`, HTTPS APK download URL, release notes, **Force Update** toggle).
   - Send **Broadcast Announcements** shown on every buyer's Home screen.
   - Change **Customer Support Phone** remotely.
   - View **Buyers, Active/Expired Subscriptions, Paid Orders, Revenue ₹**, and manually **Grant / Extend / Revoke** plans.
7. **Razorpay Payment Integration**
   - Server-side `POST /api/create-order` returns `order_id` + public `key_id`.
   - Server-side `POST /api/verify-payment` verifies HMAC-SHA256 signature with `RAZORPAY_KEY_SECRET`.
   - No live/test API keys hardcoded in the Android app.

---

## Folder Structure

```text
ride_assist_app/
├── .github/workflows/build-apk.yml   # Free GitHub Actions cloud APK builder
├── admin_panel/index.html            # Standalone Admin Web Panel (Remote Updates + Buyers)
├── preview.html                      # Interactive mobile app UI preview
├── branding/rideassist_icon_512.png  # Master 512px icon
├── app/                              # Android Kotlin + Compose app
│   └── src/main/
│       ├── java/com/driverassistant/app/
│       │   ├── MainActivity.kt
│       │   ├── data/                 # Models, PreferencesStore, PaymentApiClient (+ /app-config)
│       │   ├── payment/              # RazorpayHelper
│       │   └── ui/                   # Home, Filters, Plans, Settings, i18n/AppStrings.kt, theme
│       └── res/                      # mipmap-* icons, adaptive icons, strings, colors
└── backend/
    ├── cloudflare-worker/            # Private login-gated Admin Console + Remote Updates + optional Razorpay (Cloudflare Free)
    ├── nodejs-express/               # server.js + .env.example (Razorpay + Admin + app-config)
    └── supabase/                     # schema.sql + Edge Functions (incl. app-config & admin-api)
```

---

## Quick Start

### 1. Deploy Backend (Node.js Express or Supabase)
- Copy `backend/nodejs-express/.env.example` → `.env`
- Set your **newly rotated** keys:
  - `RAZORPAY_KEY_ID`
  - `RAZORPAY_KEY_SECRET`
  - `ADMIN_TOKEN` (long random string, ≥ 16 chars)
- Run `npm install && npm start` (or deploy to Render/Railway/VPS with HTTPS).

### 2. Build the Signed / Debug APK Free on GitHub Actions
1. Create a private GitHub repository and upload this project.
2. Open the **Actions** tab → run **Build Ride Assist APK**.
3. Download **`ride-assist-debug-apk`** (`app-debug.apk`).

### 3. Manage Buyers & Push Remote Updates
1. Open `admin_panel/index.html`.
2. Click **Connect Live Server**, enter your backend URL + `ADMIN_TOKEN`.
3. Update `latest_version_code`, paste your new APK HTTPS URL, toggle **Force Update** if needed, and click **Push Remote Update & Config to Buyers**.
4. Buyers' apps automatically check `GET /api/app-config` on launch (and via Settings → Check for App Update) and show the update popup.

---

## Security Reminder
Rotate any API key that was ever pasted into a chat or unencrypted message inside **Razorpay Dashboard → Account & Settings → API Keys**, and never hardcode `RAZORPAY_KEY_SECRET` or `ADMIN_TOKEN` into an APK or HTML file.
