# E-Bus Pass Mobile UI — Unified Quantitative & Functional Specification

## 1. Overview & Execution Protocol for Antigravity
Build a mobile-first **E-Bus Pass** digital ticket UI matching the reference screenshots 1:1, featuring:
- A continuous **59-second live countdown** with automatic **QR code and 6-digit manual code regeneration**.
- Student details: **Mark Oyster J** (`Register No: 212223060155`, `Electronics & Communication Engineering`).
- Route details: **Choolaimedu 13C · 13C** (`Batta Show Room → Thandalam Campus`).
- An interactive **Bus Attendance QR Scanner Modal** that opens when the **Bus Attendance** card is tapped, and transitions 1:1 to the **Allowed to Travel** verification screen inside the modal as soon as a QR code is detected.

### Visual Tensor & Browser Verification Protocol
Before writing UI code, inspect all attached reference screenshots and treat the layout as a deterministic **2D spatial tensor** normalized to a mobile reference viewport of **`W = 390px, H = 844px`** (excluding browser/OS status bars):
1. **Image-to-Tensor Extraction:** Map every UI container, card, icon, divider, and text block into normalized bounding-box coordinates `[y_min, x_min, y_max, x_max]` ∈ `[0.0, 1.0]`, exact hex color vectors `[R, G, B]`, border-radius scalars (`px`), and typographic scale vectors `[font_size_px, font_weight, line_height, letter_spacing_em]`.
2. **Override Mapping:** Combine the base visual layout with the explicit student, route, scanner, and verification specifications defined below.
3. **Closed-Loop Visual Verification:** Launch the rendered app in Chrome at `390x844`, capture screenshots of all 3 UI states (`PassView`, `ScannerModal`, `AllowedModal`), and compare bounding-box alignment, padding ratios, and color vectors against the reference images until spatial variance is `< 2px`.

---

## 2. Color & Elevation Tensor Map (`[R, G, B]` / Hex)

| Token Name | Hex | RGB Vector | Usage |
| :--- | :--- | :--- | :--- |
| `bg_canvas` | `#F2F4F8` | `[242, 244, 248]` | Main cool/slate screen background |
| `surface_card` | `#FFFFFF` | `[255, 255, 255]` | Ticket card, bottom action cards, modal container |
| `brand_header` | `#3949E8` | `[57, 73, 232]` | Top royal/indigo ticket banner (`BUS PASS` / `SEC`) |
| `avatar_bg` | `#DCE6FA` | `[220, 230, 250]` | Circular light-blue monogram fill |
| `avatar_fg` | `#1D4ED8` | `[29, 78, 216]` | Monogram letter `M` & primary bus icons |
| `text_primary` | `#111827` | `[17, 24, 39]` | Student name, route title, manual digits, card titles |
| `text_secondary` | `#6B7280` | `[107, 114, 128]` | Register no, department, stops, subtitles, labels |
| `pill_blue_bg` | `#E0E7FF` | `[224, 231, 255]` | `Annual Pass` pill background |
| `pill_blue_fg` | `#2563EB` | `[37, 99, 235]` | `Annual Pass` pill text |
| `pill_green_bg` | `#DCFCE7` | `[220, 252, 231]` | `Paid` pill background |
| `pill_green_fg` | `#15803D` | `[21, 128, 61]` | `Paid` pill text & pin/bus accents |
| `action_green` | `#10B981` | `[16, 185, 129]` | `Bus Attendance` rounded-square icon tile |
| `action_purple` | `#8B5CF6` | `[139, 92, 246]` | `Track My Bus` rounded-square icon tile |
| `verify_bg` | `#ECFDF5` | `[236, 253, 245]` | `Allowed to Travel` banner background |
| `verify_border` | `#A7F3D0` | `[167, 243, 208]` | `Allowed to Travel` banner 1px border |
| `verify_fg` | `#15803D` | `[21, 128, 61]` | `Allowed to Travel` check circle & heading |
| `detail_box_bg` | `#F8FAFC` | `[248, 250, 252]` | Bus/Route summary container in verified state |
| `btn_primary` | `#2563EB` | `[37, 99, 235]` | `Scan Again` full-width button |

---

## 3. State 0: Main E-Bus Pass Screen (`PassView`)

### 3.1 Top Bar (`y: [0.015, 0.075]`, `x: [0.04, 0.96]`)
- **Left:** Blue bus outline icon (`20x20px`, `#2563EB`) + bold title `E-Bus Pass` (`18px`, `700` bold, `#1F2937`).
- **Right:** Outlined `Logout` pill button (`height: 34px`, `padding: 0 14px`, `border: 1px solid #E5E7EB`, `border-radius: 8px`, `background: #FFFFFF`) with a logout/exit icon + `Logout` (`13px`, `500` medium, `#374151`).

### 3.2 Main Digital Ticket Card (`y: [0.09, 0.77]`, `x: [0.04, 0.96]`)
Clean white elevated card (`#FFFFFF`, `border-radius: 16px`, `box-shadow: 0 4px 20px rgba(15, 23, 42, 0.06)`):
- **Header Banner (`height: 46px`, `background: #3949E8`, top radius `16px`):**
  - **Left (`padding-left: 16px`):** White bus icon (`16px`) + `BUS PASS` (`13px`, `700` bold, uppercase, `letter-spacing: 0.04em`, `#FFFFFF`).
  - **Right (`padding-right: 16px`):** `SEC` (`12px`, `600` semi-bold, uppercase, `#E0E7FF`).
- **Profile Block (Centered, `padding-top: 22px`):**
  - **Avatar Circle:** `72px x 72px`, `background: #DCE6FA`, centered bold blue letter `M` (`26px`, `700` bold, `#1D4ED8`).
  - **Name:** `Mark Oyster J` (`20px`, `700` bold, `#111827`, `margin-top: 12px`).
  - **Register Number:** `Register No: 212223060155` (`13px`, `400` regular, `#6B7280`, `margin-top: 4px`).
  - **Department:** `Electronics & Communication Engineering` (`13px`, `400` regular, `#6B7280`, `margin-top: 2px`).
- **Route & Pass Status Block (Centered, `margin-top: 16px`):**
  - **Route Line 1:** Small blue bus icon (`16px`, `#2563EB`) + **Choolaimedu 13C** (`15px`, `700` bold, `#111827`) `·` **13C** (`15px`, `500` medium, `#6B7280`).
  - **Route Line 2 (`margin-top: 6px`):** Small green location pin icon (`15px`, `#10B981`) + `Batta Show Room → Thandalam Campus` (`13px`, `400` regular, `#4B5563`).
  - **Status Badges (centered row, `margin-top: 14px`, `gap: 10px`):**
    - `Annual Pass` pill (`padding: 4px 14px`, `border-radius: 999px`, `background: #E0E7FF`, `color: #2563EB`, `12px`, `600` semi-bold).
    - `Paid` pill (`padding: 4px 14px`, `border-radius: 999px`, `background: #DCFCE7`, `color: #15803D`, `12px`, `600` semi-bold).
- **Ticket Perforation Divider (`margin: 18px 0`):**
  - Horizontal dashed line (`2px dashed #E5E7EB`) across the card flanked by two `18px x 18px` semicircular cutouts (`background: #F2F4F8`) at `left: -9px` and `right: -9px` to resemble a physical pass tear line.
- **QR Code & Manual Refresh Section (Centered, `padding-bottom: 22px`):**
  - **QR Code:** Centered square high-contrast QR code (`168px x 168px`, `padding: 8px`, `border: 1px solid #F3F4F6`, `border-radius: 12px`).
  - **Label:** `MANUAL CODE` (`11px`, `600` semi-bold, uppercase, `letter-spacing: 0.08em`, `#9CA3AF`, `margin-top: 14px`).
  - **6-Digit Code:** Spaced into two groups of three digits (`D D D   D D D`, e.g., `6 2 1   6 2 4`) in large bold dark monospace/sans text (`22px`, `700` bold, `#111827`, `letter-spacing: 0.14em`, `margin-top: 4px`).
  - **Countdown Row (`margin-top: 6px`):** Circular refresh arrow icon (`13px`, `#6B7280`) + `Refreshes in {remainingSeconds}s` (`12px`, `500` medium, `#6B7280`, ticking live from `59` down to `1`).

### 3.3 Bottom Action Cards (`y: [0.79, 0.925]`, `x: [0.04, 0.96]`)
Two equal-width side-by-side white rounded action cards (`border-radius: 14px`, `padding: 16px`, `gap: 12px`):
- **Left Card — Bus Attendance:**
  - Rounded square green icon container (`44px x 44px`, `border-radius: 12px`, `background: #10B981`) with a white QR/scan frame icon.
  - Title: `Bus Attendance` (`14px`, `700` bold, `#111827`).
  - Subtitle: `Scan the bus QR` (`12px`, `#6B7280`).
  - **Action:** Tapping this card opens the **Bus Attendance QR Scanner Modal** (`ScannerModal`).
- **Right Card — Track My Bus:**
  - Rounded square purple icon container (`44px x 44px`, `border-radius: 12px`, `background: #8B5CF6`) with a white location arrow/navigation icon.
  - Title: `Track My Bus` (`14px`, `700` bold, `#111827`).
  - Subtitle: `Live location` (`12px`, `#6B7280`).

### 3.4 Footer (`y: [0.945, 0.98]`)
- Centered phone handset icon (`14px`, `#9CA3AF`) + support number `7358730661` (`13px`, `500` medium, `#6B7280`) at the bottom of the screen.

---

## 4. Bus Attendance QR Scanner Modal & Verification Flow

When the user taps the **Bus Attendance** card, display a centered popout modal over a dimmed, blurred backdrop (`position: fixed; inset: 0`, `background: rgba(15, 23, 42, 0.45)`, `backdrop-filter: blur(8px)`) so the E-Bus Pass remains subtly visible underneath.

### Modal Container & Shared Header
- **Container:** Centered rounded white card (`width: 92%`, `max-width: 366px`, `background: #FFFFFF`, `border-radius: 16px`, `padding: 18px`, `box-shadow: 0 20px 40px rgba(0, 0, 0, 0.2)`).
- **Left:** Small green bus icon (`18px`, `#16A34A`) aligned next to the bold title `Bus Attendance` (`16px`, `700` bold, `#111827`) and a two-line muted gray subtitle: `Point the camera at the QR sticker on the bus to mark your attendance.` (`12.5px`, `#6B7280`, `line-height: 1.4`).
- **Right:** Clean `×` close button (`20px`, `#6B7280`) that stops any active camera stream and closes the modal.

### State 1: Camera Scanning View (`ScannerModal`)
- **Camera Viewfinder Area (`margin-top: 14px`, `height: 360px`, `border-radius: 12px`, `overflow: hidden`, `background: #111827`):**
  - Live rear camera feed (`navigator.mediaDevices.getUserMedia({ video: { facingMode: 'environment' } })`) with a real-time QR decoder (`jsQR`, `html5-qrcode`, or `BarcodeDetector`) to detect bus QR codes (dark fallback background if camera permission is denied/unavailable).
  - **Viewfinder Reticle Overlay:** Darkened outer vignette around a centered square scanning box (`210px x 210px`, `~65%` width of the viewfinder) framed by 4 crisp white `L`-shaped corner brackets (`width: 28px`, `height: 28px`, `border-width: 4px`, `border-color: #FFFFFF`).
- **Modal Footer Status (`margin-top: 12px`):**
  - Bottom-left aligned small camera icon (`15px`, `#6B7280`) + muted gray status text: `Scanning for the bus QR...` (`12.5px`, `500` medium, `#6B7280`).

### State 2: QR Detected → "Allowed to Travel" View (`AllowedModal`, 1:1 Match)
As soon as the QR scanner detects a QR code, stop/pause scanning (`stream.getTracks().forEach(track => track.stop())`) and transition the modal body 1:1 to the **Allowed to Travel** verification screen over the same blurred backdrop and header:
- **Status Banner Card (`margin-top: 16px`, `padding: 22px 16px`, `background: #ECFDF5`, `border: 1px solid #A7F3D0`, `border-radius: 14px`, centered):**
  - Centered green circle-check icon (`38px x 38px`, `stroke-width: 2.2`, `#15803D`).
  - Bold green heading: `Allowed to Travel` (`17px`, `700` bold, `#15803D`, `margin-top: 10px`).
  - Muted green subtext: `Pass verified for this bus. You are allowed to travel.` (`12.5px`, `500` medium, `#166534`, `margin-top: 4px`).
- **Details Summary Box (`margin-top: 14px`, `padding: 14px 16px`, `background: #F8FAFC`, `border: 1px solid #E2E8F0`, `border-radius: 12px`):**
  - Three space-between key-value rows (`gap: 10px`, `13px`; left label in `#6B7280`, right value in `700` bold `#111827`):
    1. `Bus` — `TN87E5027` (or parsed bus number from QR if present, defaulting to `TN87E5027`)
    2. `Bus Route` — `13C - Choolaimedu`
    3. `Your Pass Route` — `13C - Choolaimedu`
- **Primary Action Button (`margin-top: 16px`):**
  - Full-width royal blue button (`height: 44px`, `background: #2563EB`, `border-radius: 10px`, `color: #FFFFFF`, `14px`, `600` semi-bold) with a white circular refresh/scan icon + bold label `Scan Again`.
  - Tapping `Scan Again` resets the modal immediately back to **State 1 (`ScannerModal`)** and restarts QR scanning.

---

## 5. Functional Requirements: Continuous 59-Second Clock-Synced Loop

1. **Always-Running Countdown (Clock-Synced):**
   - Calculate remaining seconds continuously from the system clock so the timer never drifts or stalls even while the scanner modal is open or the app goes into the background:
     ```ts
     const CYCLE_SECONDS = 59;

     function getTickState(nowMs: number = Date.now()) {
       const nowSec = Math.floor(nowMs / 1000);
       const remainingSeconds = CYCLE_SECONDS - (nowSec % CYCLE_SECONDS); // 59 -> 1
       const windowIndex = Math.floor(nowSec / CYCLE_SECONDS);

       // Deterministic 6-digit code per 59s window (syncs QR payload & manual code)
       const rawCode = ((windowIndex * 7919 + 104729) % 900000) + 100000;
       const codeStr = String(rawCode);
       const formattedCode = `${codeStr[0]} ${codeStr[1]} ${codeStr[2]}   ${codeStr[3]} ${codeStr[4]} ${codeStr[5]}`;
       const qrPayload = JSON.stringify({
         regNo: "212223060155",
         route: "13C",
         code: codeStr,
         window: windowIndex,
       });

       return { remainingSeconds, formattedCode, qrPayload };
     }
     ```
   - Poll `Date.now()` on a `250ms` interval so the second transitions happen sharply on the exact second boundary (`Refreshes in ${remainingSeconds}s`).

2. **Automatic Code & QR Regeneration Every 59s:**
   - Whenever `windowIndex` advances (when the countdown hits `0` and rolls back to `59s`), both the 6-digit manual code (`D D D   D D D`) and the rendered QR code payload update simultaneously.

---

## 6. Implementation Notes for Antigravity
- Keep the layout responsive and centered for mobile viewports (`max-width: 430px` on desktop, full width on mobile).
- Use a real QR code rendering library/component so the QR graphic visibly updates every 59 seconds.
- Ensure opening, transitioning to `Allowed to Travel`, tapping `Scan Again`, or closing the modal cleanly manages and stops camera media tracks (`stream.getTracks().forEach(track => track.stop())`).
- Wire up clean click/tap handlers and placeholder modals/states for `Logout` and `Track My Bus` so all buttons are responsive.