# Changelog

All notable changes to the Sufiya Hameedia Trust website will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.4.0] - 2026-12-18

### Added
- **Annual School Trip 2026 (`gallery.html`)** — new photo section with 8 selected trip photos.
- **Trip highlights video (`videos/school-trip-2026-highlights.mp4`)** — a single ~54 s video combining trip photos and short clips, with the original audio removed and an original background music track.
- **Homepage highlight card (`index.html`)** — trip photo added to the gallery highlights.

### Changed
- Removed 3 redundant Eid Milad-un-Nabi videos (Naat Recitation, Celebrations & Flag Waving, Event Highlights & Gatherings); the Student Naat Recitation video remains.
- Merged the Eid Milad-un-Nabi and National Festivals sections into one "Festivals & Campus Life" section, keeping 3 Eid Milad photos for a balanced gallery; removed the "Faculty Address" photo.
- Removed the duplicate "School Infrastructure" gallery card (same photo as "Classroom Environment").

### Privacy
- Children's faces are now blurred across all site photos and videos: trip media, Eid Milad-un-Nabi photos and video, Independence Day and classroom photos. Teachers are left unblurred.
- The trip venue name is not published.
- Image and video metadata (EXIF/GPS) is stripped.
- Trip photos showing students in the swimming pool and a vehicle with a visible number plate were excluded. AI-generated trip posters with unverified details were not published.

## [2.3.0] - 2026-08-31

### Added
- **Dedicated Gallery Subpage (`gallery.html`)** — full photo and video gallery page containing:
  - **Video Highlights Section:** 4 new compressed event videos featuring student speeches, Naat recitation, classroom celebrations, and event proceedings (`eid-milad-student-speech-1.mp4`, `eid-milad-naat-recitation.mp4`, `eid-milad-flag-celebration.mp4`, `eid-milad-event-highlights.mp4`) with `preload="metadata"` and mobile-responsive video cards.
  - **YouTube Channel Banner:** direct link to the trust's official YouTube channel for full-length broadcast archives.
  - **Complete Photo Collections:** 11 Eid Milad-un-Nabi photos, Independence Day celebration, and classroom infrastructure.
- **Navigation Updates:** Added `Gallery` link to navigation menus across all subpages (`hps.html`, `madrasa.html`, `night-coaching.html`, and `gallery.html`).
- **Video Compression:** Converted raw WhatsApp video footage via ffmpeg (H.264, 480p, CRF 30, faststart web streaming, AAC 96k) achieving > 80% compression (~6 MB total for all clips).

### Changed
- **Homepage Gallery Streamlining (`index.html`)** — simplified `#gallery` into a clean 3-card highlight section (Student Speech, Independence Day, Classroom Learning) with a prominent CTA button linking to `gallery.html`.

## [2.2.0] - 2026-06-20

### Added
- **Promo Video Card** — new announcement card inside `#announcements` section
  - 3.4 MB compressed video (`videos/promo.mp4`, H.264 480p CRF 30, AAC 96k, `faststart`)
  - Muted autoplay triggered by `IntersectionObserver` (threshold 0.5) — browser-safe
  - Sound toggle button overlay (🔇 / 🔊) with minimum 44px touch target for mobile
  - `playsinline` attribute for iOS inline playback; `preload="metadata"` (no preload of full file)
  - Poster frame uses existing admission banner image as placeholder while loading
- **`initializePromoVideo()`** in `script.js` — scroll-based autoplay + sound toggle logic
- **CSS** in `style.css` — `.promo-video-card`, `.video-wrapper`, `.promo-video`, `.sound-toggle`, `.feedback-standalone` with 3 responsive breakpoints (768px, 480px)

### Changed
- **Announcements section layout** — restructured `index.html`
  - Grid now: `[Admission Banner] [Promo Video]` (2-col on desktop)
  - Feedback card moved below as a full-width standalone row (`.feedback-standalone`)
  - Mobile stack order: Admission Banner → Promo Video → Feedback

### Technical
- Source video: `WhatsApp Video 2026-06-18 at 09.35.51.mp4` (14 MB original)
- Compression: `ffmpeg -vf scale=-2:480 -c:v libx264 -crf 30 -preset slow -movflags +faststart -c:a aac -b:a 96k`
- Result: 14 MB → 3.4 MB (76% reduction) — loads on 2G/3G connections

## [2.1.0] - 2025-05-20

### Added
- **Admissions Banner Section** - Seasonal admission poster for 2026-27
  - Mobile-first design (95-98% width on mobile, max 700px on desktop)
  - Subtle slide-in + fade-in CSS animation on page load
  - Purple gradient background (`#667eea` → `#764ba2`)
  - Rounded corners and shadow for poster card
  - Hover lift effect on desktop (disabled on mobile for performance)
  - `loading="lazy"` for performance
  - Seasonal toggle via CSS class `banner-hidden` on the section element

### Changed
- **README.md** - Complete rewrite with dual audience sections
  - "For Humans" section: testing guide with F12 DevTools, deployment steps, common tasks
  - "For AI Agents" section: repository structure, branching strategy, critical rules, design system
  - Mobile testing checklist with specific device resolutions
  - Network throttling guide for slow connection testing
  - Seasonal content management instructions

### Technical
- Added ~90 lines of CSS for banner section with 4 responsive breakpoints
- Image: `images/admission-banner-2026-27.jpg` (268KB, 1200x1600px)
- Banner placed between Hero/About section and Academic Institutions section
- No JavaScript required — pure CSS animations and toggle

---

## [2.0.0] - 2024-10-16

### Added
- **Photo Gallery Section** - Real classroom and Independence Day celebration photos
  - 3 authentic photos: `classroom1_kids_real.jpg`, `classroom2_kid_real.jpg`, `15_august_photo_teacher_student_real.jpg`
  - Non-clickable display with visible captions
  - Mobile-responsive grid layout
  - Professional card-based design

- **Announcements Section** - Communication hub for important updates
  - Google Forms integration for student/teacher feedback
  - Professional announcement cards layout
  - Feedback form: https://forms.gle/wDcuF4GRafVFXFcK8
  - Space designed for regular institutional updates

- **Enhanced UPI Donation System** - Streamlined payment experience
  - **Direct Payment Flow**: Quick amount buttons (₹100, ₹500, ₹1000) open UPI app immediately
  - **Custom Payment**: Main "Pay Now via UPI" button for custom amounts
  - **No Two-Step Process**: Single click directly opens UPI app with pre-filled details
  - Device tracking with reliable browser/platform identification
  - Trust indicators: "Trusted by thousands | 100% goes to education"
  - Security badges: "Secure Payment" & "Tax Exemption Available"

- **Multilingual Support** - Urdu language integration
  - President's message Urdu summary: "صدر کا پیغام - خلاصہ"
  - Proper RTL (Right-to-Left) text direction for Arabic script
  - Bilingual content maintained in same sections

- **Enhanced Navigation** - Improved user experience
  - Added "Gallery" and "Announcements" menu items
  - Smooth scroll navigation to new sections
  - Mobile-responsive hamburger menu support

### Changed
- **YouTube Channel Link** - Updated across all pages (index, hps, madrasa, night-coaching)
  - From: `@madrasaesufiyahamidiya`
  - To: `@madrasasufiyahameedia` (https://youtube.com/@madrasasufiyahameedia?si=Jq06terImd8lrJ5V)

- **Evening Classes Timing Display** - Multiple format improvements
  - Main page: "9:00 PM - 11:00 PM" → "Evening: 9:00 PM - 11:00 PM"
  - Night coaching page: "9-11" → "9pm to 11pm"
  - Night coaching page: "Evening Classes (PM)" → "Evening Classes"

- **UPI Payment Flow** - Completely redesigned for ease of use
  - **Quick amounts**: Direct UPI app opening (no selection step)
  - **Custom amounts**: Single button with helper text "Click here for custom pay"
  - **Device identifiers**: Reliable browser/platform detection (Chrome-Windows-1234)
  - **No scrolling issues**: Fixed `href="#"` causing page jumps

- **Footer Cleanup** - Improved categorization
  - Removed "Donation Programs" from "Academic Programs" sections across all pages
  - Academic Programs now only shows educational institutions

### Fixed
- **President Photo Positioning** - Visual improvement
  - Added `object-position: center top` to prevent head cutoff
  - Better face centering in circular frame

- **UPI Button Behavior** - Interaction improvements
  - Fixed scrolling to top when clicking amount buttons
  - Prevented default link behavior causing navigation issues
  - Direct UPI app launching without intermediate steps

- **Device Identifier Generation** - Reliability improvements
  - More robust browser detection (Chrome, Firefox, Safari, Edge)
  - Better platform identification (Windows, Mac, Android, iPhone)
  - Cleaner transaction notes instead of parsing errors

### Technical Improvements
- **JavaScript Enhancements**
  - Simplified UPI donation logic (removed complex amount selection state)
  - Direct link generation for immediate UPI app opening
  - Improved error handling and user feedback
  - Better device fingerprinting for transaction tracking

- **CSS Improvements**
  - Updated grid layouts for 3-column amount buttons (removed 4th custom button)
  - Added styling for custom pay helper text
  - Enhanced mobile responsiveness
  - Consistent styling across all pages

- **Cross-Page Consistency**
  - YouTube links updated on all 4 HTML pages
  - Footer academic programs cleaned up on all pages
  - Consistent navigation and branding throughout

---

## [1.0.0] - 2024-08-13

### Initial Release
- **Responsive Website Launch** - Modern educational institution website
- **Institution Pages** - HPS, Madrasa, Night Coaching dedicated pages
- **Contact Information** - Phone numbers, address, embedded Google Maps
- **Social Media Integration** - Facebook, Instagram, Twitter, YouTube links
- **Basic Donation System** - QR code integration for UPI payments
- **Mobile Optimization** - Touch-friendly interface and navigation
- **Professional Design** - Clean UI with institutional branding

---

## Versioning Strategy

- **Major Version (X.0.0)**: Breaking changes or significant feature additions
- **Minor Version (0.X.0)**: New features, backward compatible
- **Patch Version (0.0.X)**: Bug fixes, minor improvements

## Links

- [Live Website](https://sufiya-hameedia-trust.github.io)
- [Repository](https://github.com/Sufiya-Hameedia-Trust/Sufiya-Hameedia-Trust.github.io)
- [Issues](https://github.com/Sufiya-Hameedia-Trust/Sufiya-Hameedia-Trust.github.io/issues)
