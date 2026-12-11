# Capture Photo Booth: AI Photo Booth Software for Windows

**Capture** is professional photo booth software for Windows, made by Le Robot Booth for photo booth operators, event companies, wedding and party rentals, brand activations and experiential marketing agencies. Run a DSLR, mirrorless or webcam photo booth with AI photo styles, a talking AI robot assistant, instant QR code and email sharing, printing, pay-per-photo guest payments, a live event slideshow, and client-ready event statistics, all from one Windows app.

Your photos, your cloud storage and your AI keys stay yours: Capture connects to your own storage and AI accounts at their published prices, with no markup and no middleman. The booth keeps working offline when venue Wi-Fi drops.

**[⬇ Download the latest version for Windows](https://github.com/LeRobotBooth/capture-releases/releases/latest)** · [Product website](https://lerobotbooth.com/software/capture.html) · [Your Capture account](https://capture.lerobotbooth.com/)

---

## Features

### AI photo booth
- **AI photo styles**: guests pick a style and get an AI version of their photo, in your event's frame. Build your own style library or start from ready-made templates.
- **Your choice of AI image model**: OpenAI GPT Image 2.6 (Sunburst and Flare), Google Gemini Nano Banana Pro, Nano Banana 2 and Nano Banana, Black Forest Labs FLUX.1 Kontext, Stability AI, Ideogram, Replicate and other compatible services.
- **No waiting at the booth**: AI photos are created in the background while the next guest takes their photo. Each finished AI photo is revealed full screen next to the original, ready to print or share, and a bright "ready" button brings guests straight to it.
- **Cost control**: use your own AI provider keys at their published rates. AI use is tracked per event, by style and by model.

### AI robot assistant and voice
- **Robot Talk**: a talking AI assistant that greets guests, answers questions about your event in the persona you write, and takes a photo when a guest asks for one out loud.
- **Proactive greeting**: the booth notices when someone walks up and welcomes them, once per visit.
- **Natural offline voices**: built-in text-to-speech works without internet, with more voices available to download.
- **Voice-only mode**: run Capture as a standalone AI voice assistant kiosk with no camera.
- **Spoken one-liners** before and after each photo, with several phrases picked at random.

### Cameras and capture
- **Canon EOS and PowerShot** DSLR and mirrorless cameras with full live view and tethered capture.
- **Hundreds of other cameras**, including Nikon, Sony, Fujifilm, Olympus, Panasonic and Pentax, with one-click camera setup.
- **GoPro** and any **USB webcam** or camera in webcam mode.
- **Hands-free capture**: a thumbs-up to the camera starts the countdown. Touch screen, button, keyboard and voice requests also work.
- **Photo strips**: three-shot photo strip sessions, with 4x6 double-strip printing.
- **Custom templates and frames**: design overlays, frames and strip layouts in portrait or landscape with the built-in template designer.
- **Mirrored live preview** and an adjustable countdown.

### Sharing, printing and delivery
- **Instant QR code sharing**: guests scan to download their photo on their phone, from your own cloud storage.
- **Email sharing** with your own email account, plus an optional opt-in to collect guest emails for your client's mailing list.
- **Live Slideshow**: show shared event photos on a projector, TV or tablet as they come in. Sign in to your account, choose the event, enter its password. Photos deleted at the booth leave the slideshow too. Encrypted end to end, so only you can open it.
- **Dye-sublimation photo printing**: prints fill 4x6 paper in the right orientation, with optional multiple copies per guest. Tested with DNP printers.
- **Guest payments**: charge guests per photo with your own Stripe account. Guests scan a QR code and pay on their phone; the photo, its prints and its AI styles unlock on the booth by themselves, and the money goes straight to you.
- **On-screen keyboard** for guests (QWERTY and AZERTY).

### Built for live events
- **Attract screen**: a video or image loop plays when the booth is idle and returns automatically after a quiet spell.
- **Back to the camera automatically** after a set time on the photo screen.
- **Keeps running all night**: recovers from camera hiccups, keeps memory flat over long events, and saves events safely.
- **Works offline**: capture and printing carry on without internet, and QR sharing picks up again as soon as the connection returns.
- **Admin lock** (Pro): a password protects the booth and Capture itself, so guests stay out of your settings and photos. Forgot it? Unlock with your licence key.
- **Keep Screen Awake**: no sleep, screensaver or lock screen mid-event.
- **Update notices** when a new version is available.

### Event statistics and client reports
- Photos, photo strips, AI photos, prints, emails and QR codes per event.
- Activity chart with the busiest and quietest hours and captures per hour.
- People photographed and group sizes, estimated from the photos (can be turned off).
- How captures were started: thumbs-up, button, voice or keyboard.
- **Export to Excel**: a client-ready report with charts and every figure.

### Privacy first
- Photos are stored on the booth and in **your own cloud storage**, never on our servers.
- Slideshow event names and photo lists are encrypted on the booth with your password.
- Guest payments go straight from the guest to your Stripe account. Card details are entered on Stripe's page and never touch the booth.
- API keys and passwords are encrypted on the booth computer and hidden on screen.
- Robot Talk statistics are counts only: what guests say is not stored.

---

## Who uses Capture
Photo booth rental businesses, wedding and event photographers, corporate event and conference organisers, brand activation and experiential marketing agencies, retail pop-ups, trade show booths, schools, festivals and private parties. Anyone who wants an **AI selfie booth**, a **DSLR photo booth**, a **touch screen photo kiosk** or an **AI robot booth** on Windows.

## System requirements
- Windows 10 or Windows 11, 64-bit.
- A supported camera (Canon, Nikon, Sony, Fujifilm, GoPro, a webcam and more).
- Internet for licence activation, AI photos, Robot Talk, sharing and the slideshow. Capture, printing and the spoken one-liners work offline.
- Optional: a photo printer, a touch screen, a microphone and speakers for Robot Talk.

## Install or update
1. Download `CapturePhotoBooth_Setup_vX.Y.Z.exe` from the [latest release](https://github.com/LeRobotBooth/capture-releases/releases/latest).
2. Run it. Updating installs over the existing version and keeps your events, photos, templates and settings.
3. Enter your licence key in Capture. Without a licence, photos carry a watermark. A **Pro licence** (monthly or annual) removes it and unlocks the Live Slideshow and the admin lock.

Each release lists the installer's SHA-256 checksum so you can verify your download.

---

## Release notes

### [1.1.3](https://github.com/LeRobotBooth/capture-releases/releases/tag/v1.1.3)
- **Spoken voices** work again on new installations and after downloading a voice.
- **Live Slideshow**: deleting a photo in the gallery now removes it from the slideshow too.
- **AI photos**: a clearer "ready" button that opens the AI photo, and the gallery shows new AI photos right away.

### [1.1.2](https://github.com/LeRobotBooth/capture-releases/releases/tag/v1.1.2)
- **Automatic greeting** now works with Always Listening, and greets each visitor once.
- **Random phrases**: the greeting and photo one-liners can hold several options, separated by `|`.

### [1.1.1](https://github.com/LeRobotBooth/capture-releases/releases/tag/v1.1.1)
- **Guest payments**: charge guests per photo with your own Stripe account, paid by QR code on their phone. Off by default.
- **Admin lock for the whole app** (Pro): opening Capture asks for the password too; forgotten passwords are recovered with your licence key.
- **Faster galleries** for events with hundreds of photos.
- Fixes: AI photos no longer show the frame twice; smoother event page; reliable corner tap to leave the booth; confirmation before deleting an event.

### [1.1.0](https://github.com/LeRobotBooth/capture-releases/releases/tag/v1.1.0)
- **Live Slideshow** (Pro): encrypted live event slideshow on any screen, opened from your Capture account.
- **AI photo reveal**: finished AI photos open full screen beside the original, with print.
- **Back to the camera automatically** after a photo (45 seconds by default).
- **Latest AI models**: GPT Image 2.6 Sunburst and Flare; Robot Talk on GPT-6 Luna. Retired models switch automatically.
- **Keep Screen Awake**, **update notices**, and hidden-by-default API keys and passwords.
- Cloud folders named by date and event name.

### [1.0.4](https://github.com/LeRobotBooth/capture-releases/releases/tag/v1.0.4)
- Stability for long events: the booth keeps running after unexpected errors and returns to live view if the camera never delivers a photo.
- Smooth live view and flat memory over long events; faster galleries with hundreds of photos.
- Robot Talk recovers if the speech engine stops; event settings save safely.
- New switch to turn off people counting on slower computers; more accurate statistics.

### [1.0.3](https://github.com/LeRobotBooth/capture-releases/releases/tag/v1.0.3)
- Gallery: deleting a single photo works and also removes its AI versions.
- Statistics use the camera's clock for accurate timelines.
- More statistics: people photographed, group sizes, how captures were started, Robot Talk activity, QR codes, opt-in emails, AI use by style.
- Client-ready Excel report with the activity chart and every figure.

### [1.0.2](https://github.com/LeRobotBooth/capture-releases/releases/tag/v1.0.2)
- Prints match the photo's orientation and fill 4x6 paper; printer preferences are respected.
- Template designer layout fix.

### [1.0.1](https://github.com/LeRobotBooth/capture-releases/releases/tag/v1.0.1)
- New Statistics tab on every event, with an activity chart and Excel export.
- Robot Talk gets its own Voice AI settings and works with any compatible service.
- Retired OpenAI models replaced automatically.

### [1.0.0](https://github.com/LeRobotBooth/capture-releases/releases/tag/v1.0.0)
- First release of Capture: AI photo booth software for Windows with live preview, AI photo styles, Robot Talk, QR and email sharing, printing, templates and offline operation.

---

## Support
Product information, pricing and support: **[lerobotbooth.com/software/capture](https://lerobotbooth.com/software/capture.html)**.
Manage your licence and account: **[capture.lerobotbooth.com](https://capture.lerobotbooth.com/)**.

© Le Robot Booth. Capture is commercial software; a licence is required to remove the watermark.
