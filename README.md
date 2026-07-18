# ClearCycle 🌿

ClearCycle is a **School Waste Management System** that uses QR codes to record
when each section disposes of their waste properly. It was built with only
**HTML, CSS, and JavaScript** — no servers, no databases, no installs.

This README assumes you have never built a website before. Read it top to bottom
before your project defense.

---

## 1. What ClearCycle Does

1. Each section logs in with a **Section ID** (e.g. `701` for Grade 7, Section 1).
2. From the dashboard, a student taps **Scan QR Code**.
3. The camera opens and scans the QR code stuck on the school's waste bin.
4. If the QR code is correct, the check-in is saved and shown on the **Records** page.
5. The system marks each check-in as **🟢 On Schedule** (4:00–4:30 PM) or
   **⚪ Off Schedule** (any other time) — it never blocks scanning.

All data is stored in your browser's **localStorage**, so nothing needs a backend.

---

## 2. Project Files

```
ClearCycle/
  index.html      -> Landing page
  login.html      -> Section login
  dashboard.html  -> Stats + quick actions
  scanner.html    -> Live QR camera scanner
  records.html    -> Table of every check-in
  README.md       -> You are here
```

Every page is self-contained: its CSS is inside a `<style>` tag and its
JavaScript is inside a `<script>` tag, right in the same file. There are no
separate `css/` or `js/` folders on purpose — this keeps things simple to read
and edit.

---

## 3. Running the Project (No Installation Needed)

1. Open the `ClearCycle` folder in **Visual Studio Code**.
2. Install the **Live Server** extension (search for it in the Extensions tab,
   one-time setup).
3. Right-click `index.html` → **Open with Live Server**.
4. Your browser opens automatically. Click around!

That's it — no `npm install`, no terminal commands, no build step.

> ⚠️ The QR scanner needs camera access, which browsers only allow on
> `https://` or `localhost`. Live Server serves your project on `localhost`,
> so scanning will work there. Opening the HTML file directly by
> double-clicking it (a `file://` link) will **not** allow camera access.

---

## 4. How to Use It

| Step | What to do |
|---|---|
| 1 | Open `index.html`, click **Login**. |
| 2 | Enter a Section ID as both the username and password (e.g. `1001` / `1001`). |
| 3 | On the Dashboard, click **Scan QR Code**. |
| 4 | Allow camera access when the browser asks. |
| 5 | Point the camera at a QR code containing the text `CLEARCYCLE_BIN_01`. |
| 6 | See your confirmation screen, then check **Records** to see it logged. |

Don't have a printed QR code yet? Generate one for free at any QR code
generator site — just make sure the text encoded is exactly:

```
CLEARCYCLE_BIN_01
```

---

## 5. How Data Is Stored (localStorage)

Two things are saved in the browser:

- **`currentUser`** — who is currently logged in (Section ID, Grade, Section).
- **`wasteRecords`** — an array (list) of every check-in ever scanned, each one
  shaped like this:

```json
{
  "recordId": "0001",
  "sectionId": "1002",
  "grade": "10",
  "section": "2",
  "date": "July 18, 2026",
  "time": "4:15 PM",
  "timestamp": "2026-07-18T16:15:00.000Z",
  "qrCode": "CLEARCYCLE_BIN_01",
  "status": "On Schedule",
  "onSchedule": true
}
```

Because it's localStorage, this data lives **only in that one browser**. It
resets if the browser's site data is cleared, and it is not shared between
different students' computers. That's expected for a classroom demo project —
if you ever want shared, always-on-the-record storage, that would require a
real backend, which is intentionally outside the scope of this project.

---

## 6. How to Change the Valid QR Code

Open `scanner.html`, find this line near the top of the `<script>` section:

```javascript
const VALID_QR_CODE = 'CLEARCYCLE_BIN_01';
```

Change the text inside the quotes to whatever your printed QR code says, then
save the file.

---

## 7. How to Add Another Section Account

Open `login.html`, find the `VALID_SECTIONS` object in the `<script>` section:

```javascript
const VALID_SECTIONS = {
    '701': { grade: '7', section: '1' },
    ...
};
```

Add a new line following the same pattern. For example, to add Grade 9,
Section 4:

```javascript
'904': { grade: '9', section: '4' },
```

The Section ID (`'904'`) is also automatically the password.

---

## 8. How the QR Scanner Works (Under the Hood)

`scanner.html` uses a small, free library called
[html5-qrcode](https://github.com/mebjas/html5-qrcode) loaded from a CDN
(a link, not an installed package). The basic flow is:

1. Student taps **Start Scanning** → the page asks for camera permission.
2. The library reads camera frames and looks for a QR pattern automatically.
3. When it finds one, it calls our `onScanSuccess()` function with the decoded text.
4. Our code checks that text against `VALID_QR_CODE`.
5. If valid and the section hasn't checked in today, we save a new record to
   `wasteRecords` and show the success screen.

Nothing is ever saved just from opening the scanner page — only a successful,
valid, non-duplicate scan creates a record.

---

## 9. Uploading to GitHub

1. Create a new repository on [github.com](https://github.com).
2. In VS Code, open the built-in **Source Control** tab (or use `git init` in
   the terminal if you're comfortable with it).
3. Stage and commit all files.
4. Push to your GitHub repository following the on-screen instructions GitHub
   gives you after creating the repo.

## 10. Publishing with GitHub Pages

1. On your repository page, go to **Settings → Pages**.
2. Under **Branch**, choose `main` and folder `/ (root)`, then **Save**.
3. Wait a minute, then GitHub gives you a live URL like:
   `https://your-username.github.io/ClearCycle/`
4. Your whole site — including the camera-based scanner — now works from
   anywhere, since GitHub Pages serves over `https://`.

---

## 11. Troubleshooting

- **Camera won't open** → Make sure you're using Live Server or GitHub Pages
  (not double-clicking the file), and that you tapped "Allow" on the browser's
  permission prompt.
- **"Already Checked In Today"** appears immediately → Someone from that
  section already scanned today. Check the Records page to confirm.
- **Records page is empty** → No successful scans have happened yet in this
  browser. Try scanning again from the Dashboard.

---

Made with 💚 for a cleaner school.
