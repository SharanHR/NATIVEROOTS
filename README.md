# Nativeroots — React Website (No Database Required)

Enquiries are saved to a **Google Sheet** — free, no server needed.
The site is pure React — just `npm install` and `npm start`.

---

## HOW TO RUN

### Step 1 — Install dependencies

```bash
cd frontend
npm install
```

### Step 2 — Set up Google Sheets (one time — takes ~5 minutes)

Follow the steps in the **GOOGLE SHEETS SETUP** section below.
You will get a URL to paste into one line of code.

### Step 3 — Start the site

```bash
cd frontend
npm start
```

Opens at: **http://localhost:3000**

That's it. No backend, no database, no server.

---

## GOOGLE SHEETS SETUP (5 minutes, free)

When someone fills the contact form, their details are saved to your Google Sheet automatically.

### Step 1 — Create a Google Sheet

1. Go to https://sheets.google.com
2. Click **+ Blank** to create a new sheet
3. Name it: `Nativeroots Enquiries`
4. In Row 1, add these headers (one per column):

```
A1: Timestamp
B1: Name
C1: Company
D1: Email
E1: Phone
F1: Country
G1: Product
H1: Volume
I1: Message
```

---

### Step 2 — Create a Google Apps Script

1. In your Google Sheet, click the menu: **Extensions → Apps Script**
2. Delete all the default code in the editor
3. Paste this code exactly:

```javascript
function doPost(e) {
  try {
    var sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
    var data  = JSON.parse(e.postData.contents);

    sheet.appendRow([
      data.submittedAt || new Date().toISOString(),
      data.name        || '',
      data.company     || '',
      data.email       || '',
      data.phone       || '',
      data.country     || '',
      data.product     || '',
      data.volume      || '',
      data.message     || ''
    ]);

    return ContentService
      .createTextOutput(JSON.stringify({ result: 'success' }))
      .setMimeType(ContentService.MimeType.JSON);

  } catch(err) {
    return ContentService
      .createTextOutput(JSON.stringify({ result: 'error', error: err.toString() }))
      .setMimeType(ContentService.MimeType.JSON);
  }
}
```

4. Click **Save** (the floppy disk icon, or Ctrl+S)
5. Name the project `NativerootsForm` when prompted

---

### Step 3 — Deploy as Web App

1. Click **Deploy → New deployment**
2. Click the gear icon ⚙ next to "Type" and select **Web app**
3. Fill in the settings:
   - **Description:** Nativeroots contact form
   - **Execute as:** Me (your Google account)
   - **Who has access:** Anyone
4. Click **Deploy**
5. Click **Authorize access** → choose your Google account → click **Allow**
6. You will see a **Web app URL** that looks like:
   ```
   https://script.google.com/macros/s/AKfycb.../exec
   ```
7. **Copy this URL**

---

### Step 4 — Paste the URL into the website code

Open this file:
```
frontend/src/pages/Contact.js
```

Find this line near the top (around line 8):
```javascript
const GOOGLE_SCRIPT_URL = 'YOUR_GOOGLE_APPS_SCRIPT_URL_HERE';
```

Replace it with your URL:
```javascript
const GOOGLE_SCRIPT_URL = 'https://script.google.com/macros/s/AKfycb.../exec';
```

Save the file. Done!

---

### Step 5 — Test it

1. Run `npm start` and go to http://localhost:3000/contact
2. Fill in the form and click Send Enquiry
3. Open your Google Sheet — you should see the row appear within seconds

---

## IMPORTANT NOTES

**Re-deploy after code changes:**
If you ever edit the Apps Script code, you must create a **New deployment** (not update the existing one) to get a new URL. Update `Contact.js` with the new URL.

**The form still works if the script URL is wrong:**
It will show an error message and ask the user to email directly. No data is lost — they can use WhatsApp or email directly.

---

## PROJECT STRUCTURE

```
nativeroots/
└── frontend/
    ├── public/
    │   ├── index.html
    │   └── images/          ← ALL PRODUCT IMAGES GO HERE
    │       ├── sesame.jpeg
    │       ├── nut.jpeg
    │       ├── cocunut.jpeg
    │       ├── castor.jpeg
    │       ├── logo.jpeg
    │       └── image.png
    └── src/
        ├── pages/
        │   ├── Home.js        ← Main landing page
        │   ├── Home.css
        │   ├── Products.js    ← Products listing
        │   ├── Products.css
        │   ├── Contact.js     ← Enquiry form → Google Sheets
        │   └── Contact.css
        ├── components/
        │   ├── Navbar.js / .css
        │   └── FloatingCTA.js / .css
        ├── hooks/
        │   └── useInView.js
        ├── App.js
        └── index.js
```

---

## WHERE TO CHANGE IMAGE URLs

All images live in: `frontend/public/images/`

### The 6 places image paths appear in the code:

---

**1. Hero image** (big right-side image on homepage)
File: `src/pages/Home.js`
Search for: `className="hero__img"`
```jsx
src="/images/sesame.jpeg"   ← change this
```

---

**2. About section image** (left side, beside "About Nativeroots")
File: `src/pages/Home.js`
Search for: `className="about__img"`
```jsx
src="/images/image.png"   ← change this
```

---

**3. Primary product image** (sesame oil, dark section)
File: `src/pages/Home.js`
Search for: `className="product-hero__img"`
```jsx
src="/images/sesame.jpeg"   ← change this
```

---

**4. Other oils cards** (Groundnut / Coconut / Castor on homepage)
File: `src/pages/Home.js`
Search for the array near the bottom of the page — look for `img:` entries:
```js
img: '/images/nut.jpeg',       ← Groundnut
img: '/images/cocunut.jpeg',   ← Coconut
img: '/images/castor.jpeg',    ← Castor
```

---

**5. Products page images** (all 4 product rows)
File: `src/pages/Products.js`
Search for `img:` in the `PRODUCTS` array at the top:
```js
img: '/images/sesame.jpeg',    ← Sesame
img: '/images/nut.jpeg',       ← Groundnut
img: '/images/cocunut.jpeg',   ← Coconut
img: '/images/castor.jpeg',    ← Castor
```

---

**6. Logo** (Navbar + footer on every page)
Files: `src/components/Navbar.js` and footer inside `Home.js`, `Products.js`, `Contact.js`
```jsx
src="/images/logo.jpeg"   ← change in all 4 files
```

---

### How to add a new image

1. Copy your image file into `frontend/public/images/`
   Example: `frontend/public/images/sesame-bottle.jpg`

2. In the relevant `.js` file, change the path:
   ```
   /images/sesame.jpeg  →  /images/sesame-bottle.jpg
   ```

3. Save. Browser auto-refreshes.

---

## BUILD FOR PRODUCTION (to host online)

```bash
cd frontend
npm run build
```

Upload the `frontend/build/` folder to any static host:
- **Netlify** — drag and drop the build folder at netlify.com (free)
- **Vercel** — connect your GitHub repo at vercel.com (free)
- **GitHub Pages** — free static hosting

---

## CONTACT DETAILS IN THE CODE

If you need to update phone/email/WhatsApp links, search these files:

| Detail | Search for |
|--------|-----------|
| Phone number | `88614 32099` |
| Email | `rakeshcsmail@gmail.com` |
| WhatsApp link | `wa.me/918861432099` |
| Instagram | `nativeroots_heritage` |
