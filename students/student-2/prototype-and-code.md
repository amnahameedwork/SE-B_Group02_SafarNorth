# Student 2: Choose a Trip

**Student 2:** Umar Hassan (26I-3056), branch `i263056`  
**Module / feature:** Select a destination and package, then plan the trip.  
**My three pages:** `destination-details.html`, `packages.html`, `booking.html`

This is one part of **Safar North**, a 12-page demo website for a Northern Pakistan tour company. The whole site is one booking journey: **Discover → Choose a Trip → Stay & Gear → Review & Confirm**. I built step 2.

---

## 1. Horizontal prototype (all 3 pages, full layout)

Redraw these on paper. Rules followed:

- All 3 of my pages are drawn in **desktop view**, top to bottom, as complete pages.
- At least one page is also drawn in **mobile view**.
- The **header, nav bar and footer are exactly the same** on every page. Copy them the same way each time. Only the highlighted menu item changes.
- All text is **real Safar North text**, the same as on the website. There is no placeholder text.
- `[photo: ...]` means a photo box and says which real place the photo shows. `[ Button ]` is a button and `[ ... ▼ ]` is a dropdown.

### Desktop 1: Destination Details (showing Skardu) (`destination-details.html`)

```text
+--------------------------------------------------------------------------------------------
| HEADER + NAV BAR  (same on every page; current page = Destinations)
| [سفر North]    Home   About   Destinations   Packages   Plan a Trip   Stays   Gear   Cart (0)
+--------------------------------------------------------------------------------------------
| BANNER (photo of the chosen place: Lower Kachura Lake, Skardu)
|                    Skardu
|          📍 Skardu, Gilgit-Baltistan
+--------------------------------------------------------------------------------------------
| Steps:  (1. Destination) (2. Package) (3. Plan) (4. Stay & Gear) (5. Confirm)   <- step 1 filled in

|  +-------------------------------+    About this place
|  |  [photo: Lower Kachura        |    Skardu is the main town of Baltistan and the
|  |   (Shangrila) Lake]           |    gateway to K2 and other high peaks...
|  +-------------------------------+    📅 Best season ................. May to September
|   caption: Lower Kachura Lake          Local costs (jeeps, tickets) ... PKR 15,000
|                                        Estimate from ................. PKR 41,000
|                                        Basic + local costs + coach from Islamabad.
|                                        [ Choose a Package → ]  [ ← All Destinations ]
+--------------------------------------------------------------------------------------------
|  +------------------------+  +------------------------+  +----------------------------+
|  | ⭐ Highlights           |  | 🥾 Activities           |  | ⚠ Travel Notes             |
|  | ✓ Upper & Lower Kachura|  | ✓ Jeep trip to Deosai  |  | ✓ Flights depend on weather|
|  | ✓ Katpana Cold Desert  |  | ✓ Desert walk at sunset|  | ✓ Deosai closed by snow in |
|  | ✓ Deosai Plains        |  | ✓ Boating at Kachura   |  |   winter                   |
|  | ✓ Skardu Fort          |  | ✓ Photography          |  | ✓ Nights cold in summer    |
|  +------------------------+  +------------------------+  +----------------------------+
+--------------------------------------------------------------------------------------------
| FOOTER  (same on every page)
| سفر North                1. Discover        2. Choose a Trip      3. Stay & Gear     4. Review & Confirm
| A student demo of a      Home               Destination Details   Accommodation      Your Details
| Northern Pakistan tour   About Safar North  Travel Packages       Camping Gear       Checkout Summary
| company. No real         Destinations       Plan a Trip           Cart               Confirmation
| bookings or payments.
| 0300-0000000 (demo) · hello@safarnorth.example      [ Start Over ]
| © 2026 Safar North · CL-1000 ICT class project · Photos from Wikimedia Commons
+--------------------------------------------------------------------------------------------
```

**What the user does:** The visitor reads about the chosen place (season, highlights, activities, travel notes, estimate) and clicks **Choose a Package**.

### Desktop 2: Travel Packages (`packages.html`)

```text
+--------------------------------------------------------------------------------------------
| HEADER + NAV BAR  (same on every page; current page = Packages)
| [سفر North]    Home   About   Destinations   Packages   Plan a Trip   Stays   Gear   Cart (0)
+--------------------------------------------------------------------------------------------
| BANNER (photo: Attabad Lake with Passu Cones)
|              Travel Packages
|     Three simple packages. Prices are per person.
+--------------------------------------------------------------------------------------------
| Steps:  (1. Destination) (2. Package) (3. Plan) (4. Stay & Gear) (5. Confirm)   <- steps 1-2 filled in

| [ note ] Planning a trip to Skardu. Now choose a package.
|  +--------------------------+  +--------------------------+  +--------------------------+
|  | (3 nights)               |  | (5 nights · Most popular)|  | (6 nights)               |
|  | Basic                    |  | Comfort                  |  | Adventure                |
|  | PKR 20,000 / person      |  | PKR 35,000 / person      |  | PKR 48,000 / person      |
|  | ✓ Shared coach           |  | ✓ AC coach               |  | ✓ Coach + 4x4 jeeps      |
|  | ✓ Simple hotel, shared   |  | ✓ 3-star hotel, twin     |  | ✓ Hotel + camping        |
|  | ✓ Breakfast every day    |  | ✓ Breakfast and dinner   |  | ✓ All meals              |
|  | ✓ Group tour guide       |  | ✓ Guide and jeep rides   |  | ✓ Trekking guide, porter |
|  | [ Choose Basic ]         |  | [ Choose Comfort ]       |  | [ Choose Adventure ]     |
|  +--------------------------+  +--------------------------+  +--------------------------+
+--------------------------------------------------------------------------------------------
| FOOTER  (same on every page)
| سفر North                1. Discover        2. Choose a Trip      3. Stay & Gear     4. Review & Confirm
| A student demo of a      Home               Destination Details   Accommodation      Your Details
| Northern Pakistan tour   About Safar North  Travel Packages       Camping Gear       Checkout Summary
| company. No real         Destinations       Plan a Trip           Cart               Confirmation
| bookings or payments.
| 0300-0000000 (demo) · hello@safarnorth.example      [ Start Over ]
| © 2026 Safar North · CL-1000 ICT class project · Photos from Wikimedia Commons
+--------------------------------------------------------------------------------------------
```

**What the user does:** The visitor compares Basic, Comfort and Adventure (price, nights, what is included) and clicks **Choose** on one.

### Desktop 3: Plan a Trip (`booking.html`)

```text
+--------------------------------------------------------------------------------------------
| HEADER + NAV BAR  (same on every page; current page = Plan a Trip)
| [سفر North]    Home   About   Destinations   Packages   Plan a Trip   Stays   Gear   Cart (0)
+--------------------------------------------------------------------------------------------
| BANNER (photo: Lower Kachura Lake, Skardu)
|                 Plan a Trip
|     Fill in your trip and see the estimated cost
+--------------------------------------------------------------------------------------------
| Steps:  (1. Destination) (2. Package) (3. Plan) (4. Stay & Gear) (5. Confirm)   <- steps 1-3 filled in

|  +-------------------------------------+   +--------------------------------------+
|  | Trip details                        |   | Estimated cost                       |
|  | Destination      [ Skardu      ▼ ]  |   | Fill in the form and press           |
|  | Departure city   [ -- Choose -- ▼ ] |   | Calculate Estimated Cost.            |
|  | Travel date      [ mm/dd/yyyy    ]  |   |                                      |
|  | Number of travellers [ 1 ]          |   | Formula: (local costs + package +    |
|  | Package          [ Comfort     ▼ ]  |   | return coach fare) × travellers      |
|  | [ Calculate Estimated Cost ]        |   |                                      |
|  | (red error message here)            |   | (Next buttons appear after a result) |
|  +-------------------------------------+   +--------------------------------------+
+--------------------------------------------------------------------------------------------
| FOOTER  (same on every page)
| سفر North                1. Discover        2. Choose a Trip      3. Stay & Gear     4. Review & Confirm
| A student demo of a      Home               Destination Details   Accommodation      Your Details
| Northern Pakistan tour   About Safar North  Travel Packages       Camping Gear       Checkout Summary
| company. No real         Destinations       Plan a Trip           Cart               Confirmation
| bookings or payments.
| 0300-0000000 (demo) · hello@safarnorth.example      [ Start Over ]
| © 2026 Safar North · CL-1000 ICT class project · Photos from Wikimedia Commons
+--------------------------------------------------------------------------------------------
```

**What the user does:** The form is already filled with the destination and package chosen earlier. The visitor adds city, date and travellers, clicks **Calculate Estimated Cost**, sees the breakdown, then clicks **Next: Choose a Stay** (or **Skip extras**).

### Mobile view: Plan a Trip (`booking.html`): phone view

On a phone the menu folds into a ☰ button and the columns stack one under another.

```text
+------------------------------------
| HEADER (same on every page)
| [سفر North]                  [☰]
+------------------------------------
| BANNER: Plan a Trip
| Fill in your trip and see the
| estimated cost
+------------------------------------
| Steps (wrap onto 2 lines):
| (1 Destination)(2 Package)(3 Plan)
| (4 Stay & Gear)(5 Confirm)
+------------------------------------
| Trip details
| Destination
| [ Skardu                    ▼ ]
| Departure city
| [ Lahore                    ▼ ]
| Travel date
| [ 06/10/2027                  ]
| Number of travellers
| [ 3                           ]
| Package
| [ Comfort                   ▼ ]
| [ Calculate Estimated Cost ]
+------------------------------------
| Estimated cost   (box moves
| BELOW the form on phones)
| Per person ......... PKR 62,000
| Travellers ................ × 3
| Estimated trip cost  PKR 186,000
| [ Next: Choose a Stay → ]
| [ Skip extras, go to Your Details ]
+------------------------------------
| FOOTER (same on every page,
| columns stack one under another)
| سفر North
| A student demo of a Northern
| Pakistan tour company.
| 1. Discover: Home, About,
|    Destinations
| 2. Choose a Trip: Details,
|    Packages, Plan a Trip
| 3. Stay & Gear: Stays, Gear, Cart
| 4. Review & Confirm: Your Details,
|    Checkout, Confirmation
| [ Start Over ]
| © 2026 Safar North
+------------------------------------
```

## 2. Vertical prototype (one feature, step by step)

**Feature:** Plan a Trip booking form (on `booking.html`)

Draw each state as its own small screen, left to right, with an arrow between them. There are 5 states, including error states (marked ⚠). Under each arrow, write what the user clicks.

### State 1: Form opens, partly filled

```text
+-------------------------------------+  +------------------------------+
| Destination  [ Skardu        ▼ ]    |  | Estimated cost               |
| Departure    [ -- Choose --  ▼ ]    |  | Fill in the form and press   |
| Travel date  [ mm/dd/yyyy      ]    |  | Calculate Estimated Cost.    |
| Travellers   [ 1 ]                  |  |                              |
| Package      [ Comfort       ▼ ]    |  |                              |
| [ Calculate Estimated Cost ]        |  |                              |
+-------------------------------------+  +------------------------------+
Note: Skardu and Comfort were saved on the two earlier pages (localStorage).
```

⬇ **User action:** User clicks **Calculate Estimated Cost** before choosing a departure city.

### State 2: ERROR (no departure city)

```text
+-------------------------------------+
| Destination  [ Skardu        ▼ ]    |
| Departure    [ -- Choose --  ▼ ]    |
| Travel date  [ mm/dd/yyyy     ]    |
| Travellers   [ 1  ]                  |
| Package      [ Comfort       ▼ ]    |
| [ Calculate Estimated Cost ]        |
| ⚠ Please choose a departure city. (red)|
+-------------------------------------+
```

⬇ **User action:** User picks **Lahore**, a date (**10 June 2027**) and types **25** travellers, then clicks **Calculate**.

### State 3: ERROR (too many travellers)

```text
+-------------------------------------+
| Destination  [ Skardu        ▼ ]    |
| Departure    [ Lahore        ▼ ]    |
| Travel date  [ 06/10/2027     ]    |
| Travellers   [ 25 ]                  |
| Package      [ Comfort       ▼ ]    |
| [ Calculate Estimated Cost ]        |
| ⚠ Travellers must be 1 to 20. (red) |
+-------------------------------------+
```

⬇ **User action:** User changes travellers to **3** and clicks **Calculate**.

### State 4: SUCCESS (cost shown)

```text
+-------------------------------------+  +--------------------------------------+
| Destination  [ Skardu        ▼ ]    |  | Local costs in Skardu ..  PKR 15,000 |
| Departure    [ Lahore        ▼ ]    |  | Comfort package (5 nights) PKR 35,000|
| Travel date  [ 06/10/2027      ]    |  | Return coach from Lahore  PKR 12,000 |
| Travellers   [ 3 ]                  |  | Per person .............  PKR 62,000 |
| Package      [ Comfort       ▼ ]    |  | Travellers .............. × 3        |
| [ Calculate Estimated Cost ]        |  | Estimated trip cost .... PKR 186,000 |
|                                     |  | [ Next: Choose a Stay → ]            |
|                                     |  | [ Skip extras, go to Your Details ]  |
+-------------------------------------+  +--------------------------------------+
Note: the trip is saved in localStorage as "trip".
```

⬇ **User action:** User clicks **Next: Choose a Stay →**.

### State 5: Next page opens

```text
+--------------------------------------------------------------+
| accommodation.html: "Choose a Stay" (Student 3's page)       |
+--------------------------------------------------------------+
```

➡ **What happens next:** The saved trip (Skardu, Lahore, 3 travellers, Comfort, PKR 186,000) goes with the user.

## 3. How my three pages connect

Details saves the destination in localStorage (`trip.destination`) and opens Packages. Packages saves `trip.package` and opens Booking. Booking reads both, fills the form, saves the full trip with its cost, and leads to Student 3's Stays page.

## 4. How the feature works

Destination Details reads `?place=` from the address with `new URLSearchParams(window.location.search).get("place")`, then picks that place from the `places` object. If the address has no place or a wrong one, it shows Hunza. The booking form checks the fields one by one and shows the first problem: "Please choose a destination.", "Please choose a departure city.", "Please choose a travel date.", "Travel date must be a future date (at least tomorrow).", "Number of travellers must be between 1 and 20." or "Please choose a package.". The date box also blocks past dates (its `min` is set to tomorrow), and changing any field hides the old total until you press Calculate again. The trip is saved in localStorage as `trip` (including `tripCost`, which the Checkout page reads). It then calculates:

```
per person = local costs + package price + return coach fare
trip cost  = per person × travellers
```

Example: Skardu (15,000) + Comfort (35,000) + coach from Lahore (12,000) = 62,000 × 3 travellers = **PKR 186,000**.

---

## Shared files you use (written once, used by all 12 pages)

| File | What it gives your pages |
|------|--------------------------|
| `css/style.css` | All colours and layout. Classes you will see: `banner`, `section`, `card`, `box`, `btn`, `steps`, `line`, `note`, `error`. |
| `js/script.js` | Sample prices and small helpers (below). It is loaded at the bottom of every page with `<script src="js/script.js"></script>`. |
| `images/placeholder.svg` | Shown instead of a photo if the photo cannot load (for example, with no internet). |

Helpers in `js/script.js`:

| Name | What it does |
|------|--------------|
| `destinationPrices`, `packages`, `cityFares` | Sample prices in PKR (local costs per destination, package price + nights, return coach fare per city). |
| `saveData(key, value)` | Saves something in **localStorage** (the browser's memory) so the next page can read it. |
| `getData(key, empty)` | Reads it back. If nothing is saved, it returns `empty` (for example `{}` or `[]`). |
| `pkr(amount)` | Turns `45000` into `"PKR 45,000"`. |
| `cartTotal()` / `updateCartCount()` | Adds up the cart / shows the number next to "Cart" in the menu. |
| `toggleMenu()` / `startOver()` | Opens the phone menu / clears all demo data (the **Start Over** button in the footer). |

What is saved in localStorage:

| Key | Example |
|-----|---------|
| `trip` | `{ destination: "Skardu", city: "Lahore", date: "2027-06-10", travellers: 3, package: "Comfort", nights: 5, tripCost: 186000, stay: "Skardu Lakeside Hotel", stayPrice: 12000 }` |
| `cart` | `[ { name: "Sleeping Bag", price: 6800, qty: 2 } ]` |
| `customer` | `{ name: "Ali Raza", email: "ali@example.com", phone: "03001234567" }` |
| `booking` | The confirmed demo booking with its reference code, e.g. `SN-DEMO-4821`. |

The header (logo + menu) and footer are the same on every page. In the code below they are part of each page, so each file is complete and works by itself.

---

## 5. Source code of my three pages

Each block is the complete file, exactly as it is in the website folder.

### `destination-details.html` (Destination Details)

```html
<!DOCTYPE html>
<!-- ===================================================
     Page 4 of 12: Destination Details
     Owner: Student 2 - Choose a Trip
     =================================================== -->
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Destination Details | Safar North</title>
  <!-- Fonts: Poppins for English, Noto Nastaliq Urdu for the logo -->
  <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Noto+Nastaliq+Urdu:wght@700&family=Poppins:wght@400;500;600;700&display=swap">
  <link rel="stylesheet" href="css/style.css">
</head>
<body>

  <!-- ===== SHARED HEADER (same on all 12 pages) ===== -->
  <header class="header">
    <div class="container header-inner">
      <a href="index.html" class="logo" aria-label="Safar North home">
        <span class="logo-urdu" lang="ur" dir="rtl">سفر</span>
        <span class="logo-en">North</span>
      </a>
      <button class="menu-btn" onclick="toggleMenu()" aria-label="Open menu">☰</button>
      <nav class="nav" id="nav-links">
        <a href="index.html">Home</a>
        <a href="about.html">About</a>
        <a href="destinations.html" class="active">Destinations</a>
        <a href="packages.html">Packages</a>
        <a href="booking.html">Plan a Trip</a>
        <a href="accommodation.html">Stays</a>
        <a href="camping-shop.html">Gear</a>
        <a href="cart.html">Cart <span id="cart-count">0</span></a>
      </nav>
    </div>
  </header>

  <main>
    <section class="banner" id="banner">
      <h1 id="place-name">Destination</h1>
      <p id="place-location"></p>
    </section>

    <section class="section">
      <div class="container">
        <div class="steps">
          <span class="done">1. Destination</span><span>2. Package</span><span>3. Plan</span><span>4. Stay &amp; Gear</span><span>5. Confirm</span>
        </div>

        <div class="split">
          <div>
            <img id="place-photo" src="images/hunza.jpg" alt="Destination view">
            <p class="caption" id="place-caption"></p>
          </div>
          <div>
            <h2>About this place</h2>
            <p id="place-intro"></p>
            <div class="line"><span>📅 Best season</span><span id="place-season"></span></div>
            <div class="line"><span>Local costs (jeeps, tickets, guide)</span><span id="place-local"></span></div>
            <div class="line total"><span>Estimate from</span><span id="place-estimate"></span></div>
            <p class="muted" style="font-size:13px">Basic package + local costs + return coach fare from Islamabad, per person.</p>
            <div class="actions">
              <button class="btn" onclick="choosePlace()">Choose a Package →</button>
              <a href="destinations.html" class="btn btn-outline">← All Destinations</a>
            </div>
          </div>
        </div>

        <div class="grid-3" style="margin-top:36px">
          <div class="box">
            <h3>⭐ Highlights</h3>
            <ul class="ticks" id="place-highlights"></ul>
          </div>
          <div class="box">
            <h3>🥾 Activities</h3>
            <ul class="ticks" id="place-activities"></ul>
          </div>
          <div class="box">
            <h3>⚠ Travel Notes</h3>
            <ul class="ticks" id="place-notes"></ul>
          </div>
        </div>
      </div>
    </section>
  </main>

  <!-- ===== SHARED FOOTER (same on all 12 pages) ===== -->
  <footer class="footer">
    <div class="container footer-grid">
      <div>
        <h4><span class="logo-urdu" lang="ur" dir="rtl">سفر</span> North</h4>
        <p>A student demo of a Northern Pakistan tour company. No real bookings or payments.</p>
        <p>📞 0300-0000000 (demo) · ✉ hello@safarnorth.example</p>
        <button class="btn btn-small btn-light" onclick="startOver()">Start Over</button>
      </div>
      <div>
        <h4>1. Discover</h4>
        <a href="index.html">Home</a>
        <a href="about.html">About Safar North</a>
        <a href="destinations.html">Destinations</a>
      </div>
      <div>
        <h4>2. Choose a Trip</h4>
        <a href="destination-details.html?place=hunza">Destination Details</a>
        <a href="packages.html">Travel Packages</a>
        <a href="booking.html">Plan a Trip</a>
      </div>
      <div>
        <h4>3. Stay &amp; Gear</h4>
        <a href="accommodation.html">Accommodation</a>
        <a href="camping-shop.html">Camping Gear</a>
        <a href="cart.html">Cart</a>
      </div>
      <div>
        <h4>4. Review &amp; Confirm</h4>
        <a href="customer-info.html">Your Details</a>
        <a href="checkout.html">Checkout Summary</a>
        <a href="confirmation.html">Confirmation</a>
      </div>
    </div>
    <p class="copyright">© 2026 Safar North · CL-1000 ICT class project · Photos from Wikimedia Commons (see ASSETS.md)</p>
  </footer>

  <script src="js/script.js"></script>
  <script>
    // ----- Student 2: destination details -----

    const places = {
      hunza: {
        name: "Hunza Valley",
        location: "Hunza, Gilgit-Baltistan",
        photo: "images/hunza.jpg",
        banner: "images/hunza.jpg",
        alt: "Passu Cones and Hunza Valley landscape",
        caption: "Passu Cones and rugged mountain peaks in Hunza Valley.",
        intro: "Hunza Valley sits along the scenic Karakoram Highway in Gilgit-Baltistan and is known for centuries-old Baltit and Altit forts, terraced apricot orchards, and turquoise Attabad Lake. Visitors enjoy sweeping views of Rakaposhi (7,788 m) and the Passu Cones, with local jeeps and guided visits included in your trip.",
        season: "April to October (spring blossoms & autumn colours)",
        highlights: [
          "Baltit Fort and Altit Fort in Karimabad",
          "Attabad Lake and Hussaini Suspension Bridge",
          "Passu Cones and Passu Glacier viewpoint",
          "Eagle's Nest (Duiker) sunrise & sunset ridge"
        ],
        activities: [
          "Guided heritage walk through Karimabad",
          "Boating on Attabad Lake",
          "Day drive up to Khunjerab Pass",
          "Short trek to Hopper or Passu glacier"
        ],
        notes: [
          "Carry a warm fleece and windbreaker even in summer",
          "Bring CNIC or passport for Karakoram Highway checkpoints",
          "Mobile data can be patchy beyond Karimabad",
          "Local jeep is included for Duiker and Hopper"
        ]
      },
      skardu: {
        name: "Skardu",
        location: "Skardu, Gilgit-Baltistan",
        photo: "images/skardu.jpg",
        banner: "images/skardu.jpg",
        alt: "Lower Kachura (Shangrila) Lake near Skardu",
        caption: "Lower Kachura (Shangrila) Lake surrounded by autumn trees and peaks in Skardu.",
        intro: "Skardu is the main town of Baltistan and the gateway to K2 and other high peaks. Surrounded by dramatic Karakoram ranges, it pairs serene alpine lakes like Upper and Lower Kachura with the Katpana Cold Desert, historic Skardu Fort, and 4x4 jeep excursions across the Deosai Plains.",
        season: "May to September",
        highlights: [
          "Upper & Lower Kachura",
          "Katpana Cold Desert",
          "Deosai Plains",
          "Skardu Fort"
        ],
        activities: [
          "Jeep trip to Deosai",
          "Desert walk at sunset",
          "Boating at Kachura",
          "Photography"
        ],
        notes: [
          "Flights depend on weather",
          "Deosai closed by snow in winter",
          "Nights cold in summer"
        ]
      },
      naran: {
        name: "Naran Kaghan",
        location: "Mansehra, Khyber Pakhtunkhwa",
        photo: "images/naran.jpg",
        banner: "images/naran.jpg",
        alt: "Saiful Muluk Lake near Naran, Kaghan Valley",
        caption: "Turquoise waters of Lake Saiful Muluk framed by snow-capped peaks in Naran Kaghan.",
        intro: "Naran and Kaghan form a lush summer valley along the Kunhar River, offering the closest mountain escape from Islamabad. From emerald Lake Saiful Muluk and pine-covered Lalazar meadows to the high pass of Babusar Top, it is ideal for families, first-time travellers, and short summer breaks.",
        season: "May to September (summer; winter road closed)",
        highlights: [
          "Glacial Lake Saiful Muluk above Naran",
          "Kunhar River banks and trout spots",
          "Babusar Top (4,173 m) mountain pass",
          "Lulusar Lake and Lalazar meadows"
        ],
        activities: [
          "4x4 jeep ride up to Lake Saiful Muluk",
          "River rafting on the Kunhar River",
          "Scenic drive to Lulusar Lake and Babusar Top",
          "Short meadow walks at Lalazar plateau"
        ],
        notes: [
          "Road to Naran usually closes from November to April due to snow",
          "Peak summer weekends can be busy — book stays early",
          "Grip shoes are helpful around snowy patches at Saiful Muluk",
          "Carry warm clothing for windy afternoons at Babusar Top"
        ]
      }
    };

    let key = new URLSearchParams(window.location.search).get("place");
    if (!key || !places[key]) {
      key = "hunza";
    }
    let place = places[key];

    let local = destinationPrices[place.name];
    let estimate = local + packages["Basic"].price + cityFares["Islamabad"];

    document.title = place.name + " | Safar North";
    document.getElementById("banner").style.backgroundImage = "url('" + place.banner + "')";
    document.getElementById("place-name").textContent = place.name;
    document.getElementById("place-location").textContent = "📍 " + place.location;

    let photoEl = document.getElementById("place-photo");
    photoEl.src = place.photo;
    photoEl.alt = place.alt;

    document.getElementById("place-caption").textContent = place.caption;
    document.getElementById("place-intro").textContent = place.intro;
    document.getElementById("place-season").textContent = place.season;
    document.getElementById("place-local").textContent = pkr(local);
    document.getElementById("place-estimate").textContent = pkr(estimate);

    // Populate a <ul> list with text items
    function fillList(id, items) {
      let ul = document.getElementById(id);
      ul.innerHTML = "";
      for (let i = 0; i < items.length; i++) {
        let li = document.createElement("li");
        li.textContent = items[i];
        ul.appendChild(li);
      }
    }

    fillList("place-highlights", place.highlights);
    fillList("place-activities", place.activities);
    fillList("place-notes", place.notes);

    // Save selected destination to trip and move to packages page
    function choosePlace() {
      let trip = getData("trip", {});
      trip.destination = place.name;
      saveData("trip", trip);
      window.location.href = "packages.html";
    }
  </script>

</body>
</html>
```

### `packages.html` (Travel Packages)

```html
<!DOCTYPE html>
<!-- ===================================================
     Page 5 of 12: Travel Packages
     Owner: Student 2 - Choose a Trip
     =================================================== -->
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Travel Packages | Safar North</title>
  <!-- Fonts: Poppins for English, Noto Nastaliq Urdu for the logo -->
  <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Noto+Nastaliq+Urdu:wght@700&family=Poppins:wght@400;500;600;700&display=swap">
  <link rel="stylesheet" href="css/style.css">
</head>
<body>

  <!-- ===== SHARED HEADER (same on all 12 pages) ===== -->
  <header class="header">
    <div class="container header-inner">
      <a href="index.html" class="logo" aria-label="Safar North home">
        <span class="logo-urdu" lang="ur" dir="rtl">سفر</span>
        <span class="logo-en">North</span>
      </a>
      <button class="menu-btn" onclick="toggleMenu()" aria-label="Open menu">☰</button>
      <nav class="nav" id="nav-links">
        <a href="index.html">Home</a>
        <a href="about.html">About</a>
        <a href="destinations.html">Destinations</a>
        <a href="packages.html" class="active">Packages</a>
        <a href="booking.html">Plan a Trip</a>
        <a href="accommodation.html">Stays</a>
        <a href="camping-shop.html">Gear</a>
        <a href="cart.html">Cart <span id="cart-count">0</span></a>
      </nav>
    </div>
  </header>

  <main>
    <section class="banner" style="background-image: url('images/Attabad.jpg')">
      <h1>Travel Packages</h1>
      <p>Three simple packages. Prices are per person.</p>
    </section>

    <section class="section">
      <div class="container">
        <div class="steps">
          <span class="done">1. Destination</span><span class="done">2. Package</span><span>3. Plan</span><span>4. Stay &amp; Gear</span><span>5. Confirm</span>
        </div>

        <p class="note" id="chosen-place">No destination chosen yet. You can choose one on the next page.</p>

        <div class="grid-3">
          <article class="card">
            <div class="card-body">
              <span class="tag">3 nights</span>
              <h2>Basic</h2>
              <p class="price">PKR 20,000 <small>/ person</small></p>
              <ul class="ticks">
                <li>Shared coach from the city</li>
                <li>Simple hotel, shared rooms</li>
                <li>Breakfast every day</li>
                <li>Group tour guide</li>
              </ul>
              <button class="btn btn-small" onclick="choosePackage('Basic')">Choose Basic</button>
            </div>
          </article>

          <article class="card">
            <div class="card-body">
              <span class="tag">5 nights · Most popular</span>
              <h2>Comfort</h2>
              <p class="price">PKR 35,000 <small>/ person</small></p>
              <ul class="ticks">
                <li>AC coach from the city</li>
                <li>3-star hotel, twin rooms</li>
                <li>Breakfast and dinner</li>
                <li>Guide and local jeep rides</li>
              </ul>
              <button class="btn btn-small" onclick="choosePackage('Comfort')">Choose Comfort</button>
            </div>
          </article>

          <article class="card">
            <div class="card-body">
              <span class="tag">6 nights</span>
              <h2>Adventure</h2>
              <p class="price">PKR 48,000 <small>/ person</small></p>
              <ul class="ticks">
                <li>Coach plus 4x4 jeeps</li>
                <li>Mix of hotel and camping</li>
                <li>All meals</li>
                <li>Trekking guide and porter</li>
              </ul>
              <button class="btn btn-small" onclick="choosePackage('Adventure')">Choose Adventure</button>
            </div>
          </article>
        </div>
      </div>
    </section>
  </main>

  <!-- ===== SHARED FOOTER (same on all 12 pages) ===== -->
  <footer class="footer">
    <div class="container footer-grid">
      <div>
        <h4><span class="logo-urdu" lang="ur" dir="rtl">سفر</span> North</h4>
        <p>A student demo of a Northern Pakistan tour company. No real bookings or payments.</p>
        <p>📞 0300-0000000 (demo) · ✉ hello@safarnorth.example</p>
        <button class="btn btn-small btn-light" onclick="startOver()">Start Over</button>
      </div>
      <div>
        <h4>1. Discover</h4>
        <a href="index.html">Home</a>
        <a href="about.html">About Safar North</a>
        <a href="destinations.html">Destinations</a>
      </div>
      <div>
        <h4>2. Choose a Trip</h4>
        <a href="destination-details.html?place=hunza">Destination Details</a>
        <a href="packages.html">Travel Packages</a>
        <a href="booking.html">Plan a Trip</a>
      </div>
      <div>
        <h4>3. Stay &amp; Gear</h4>
        <a href="accommodation.html">Accommodation</a>
        <a href="camping-shop.html">Camping Gear</a>
        <a href="cart.html">Cart</a>
      </div>
      <div>
        <h4>4. Review &amp; Confirm</h4>
        <a href="customer-info.html">Your Details</a>
        <a href="checkout.html">Checkout Summary</a>
        <a href="confirmation.html">Confirmation</a>
      </div>
    </div>
    <p class="copyright">© 2026 Safar North · CL-1000 ICT class project · Photos from Wikimedia Commons (see ASSETS.md)</p>
  </footer>

  <script src="js/script.js"></script>
  <script>
    // ----- Student 2: travel packages -----

    let trip = getData("trip", {});
    if (trip.destination) {
      document.getElementById("chosen-place").innerText =
        "Planning a trip to " + trip.destination + ". Now choose a package.";
    }

    // Save selected package to trip and move to booking page
    function choosePackage(pkgName) {
      let currentTrip = getData("trip", {});
      currentTrip.package = pkgName;
      if (packages[pkgName]) {
        currentTrip.nights = packages[pkgName].nights;
      }
      saveData("trip", currentTrip);
      window.location.href = "booking.html";
    }
  </script>

</body>
</html>
```

### `booking.html` (Plan a Trip)

```html
<!DOCTYPE html>
<!-- ===================================================
     Page 6 of 12: Plan a Trip
     Owner: Student 2 - Choose a Trip
     =================================================== -->
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Plan a Trip | Safar North</title>
  <!-- Fonts: Poppins for English, Noto Nastaliq Urdu for the logo -->
  <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Noto+Nastaliq+Urdu:wght@700&family=Poppins:wght@400;500;600;700&display=swap">
  <link rel="stylesheet" href="css/style.css">
</head>
<body>

  <!-- ===== SHARED HEADER (same on all 12 pages) ===== -->
  <header class="header">
    <div class="container header-inner">
      <a href="index.html" class="logo" aria-label="Safar North home">
        <span class="logo-urdu" lang="ur" dir="rtl">سفر</span>
        <span class="logo-en">North</span>
      </a>
      <button class="menu-btn" onclick="toggleMenu()" aria-label="Open menu">☰</button>
      <nav class="nav" id="nav-links">
        <a href="index.html">Home</a>
        <a href="about.html">About</a>
        <a href="destinations.html">Destinations</a>
        <a href="packages.html">Packages</a>
        <a href="booking.html" class="active">Plan a Trip</a>
        <a href="accommodation.html">Stays</a>
        <a href="camping-shop.html">Gear</a>
        <a href="cart.html">Cart <span id="cart-count">0</span></a>
      </nav>
    </div>
  </header>

  <main>
    <section class="banner" style="background-image: url('images/Skardu.jpg')">
      <h1>Plan a Trip</h1>
      <p>Fill in your trip and see the estimated cost</p>
    </section>

    <section class="section">
      <div class="container">
        <div class="steps">
          <span class="done">1. Destination</span><span class="done">2. Package</span><span class="done">3. Plan</span><span>4. Stay &amp; Gear</span><span>5. Confirm</span>
        </div>

        <div class="split">
          <div class="box">
            <h2>Trip details</h2>

            <div class="field">
              <label for="destination">Destination</label>
              <select id="destination">
                <option value="Hunza Valley">Hunza Valley</option>
                <option value="Skardu">Skardu</option>
                <option value="Naran Kaghan">Naran Kaghan</option>
              </select>
            </div>

            <div class="field">
              <label for="city">Departure city</label>
              <select id="city">
                <option value="">-- Choose --</option>
                <option value="Islamabad">Islamabad</option>
                <option value="Rawalpindi">Rawalpindi</option>
                <option value="Peshawar">Peshawar</option>
                <option value="Lahore">Lahore</option>
                <option value="Faisalabad">Faisalabad</option>
                <option value="Multan">Multan</option>
                <option value="Karachi">Karachi</option>
              </select>
            </div>

            <div class="field">
              <label for="date">Travel date</label>
              <input type="date" id="date">
            </div>

            <div class="field">
              <label for="travellers">Number of travellers</label>
              <input type="number" id="travellers" min="1" max="20" value="1">
            </div>

            <div class="field">
              <label for="package">Package</label>
              <select id="package">
                <option value="Basic">Basic</option>
                <option value="Comfort">Comfort</option>
                <option value="Adventure">Adventure</option>
              </select>
            </div>

            <div class="actions">
              <button class="btn" type="button" onclick="calculateTrip()">Calculate Estimated Cost</button>
            </div>
            <p class="error" id="form-error" aria-live="polite"></p>
          </div>

          <div class="box" id="cost-box">
            <h2>Estimated cost</h2>
            <p class="muted" id="cost-placeholder">Fill in the form and press Calculate Estimated Cost.</p>

            <div id="cost-breakdown" style="display:none">
              <div class="line"><span>Local costs in <span id="out-dest"></span></span><span id="out-local"></span></div>
              <div class="line"><span id="out-pkg-label"></span><span id="out-pkg"></span></div>
              <div class="line"><span id="out-city-label"></span><span id="out-city"></span></div>
              <div class="line"><span>Per person</span><span id="out-per-person"></span></div>
              <div class="line"><span>Travellers</span><span id="out-travellers"></span></div>
              <div class="line total"><span>Estimated trip cost</span><span id="out-total"></span></div>

              <div class="actions">
                <a href="accommodation.html" class="btn">Next: Choose a Stay →</a>
                <a href="customer-info.html" class="btn btn-outline">Skip extras, go to Your Details</a>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>
  </main>

  <!-- ===== SHARED FOOTER (same on all 12 pages) ===== -->
  <footer class="footer">
    <div class="container footer-grid">
      <div>
        <h4><span class="logo-urdu" lang="ur" dir="rtl">سفر</span> North</h4>
        <p>A student demo of a Northern Pakistan tour company. No real bookings or payments.</p>
        <p>📞 0300-0000000 (demo) · ✉ hello@safarnorth.example</p>
        <button class="btn btn-small btn-light" onclick="startOver()">Start Over</button>
      </div>
      <div>
        <h4>1. Discover</h4>
        <a href="index.html">Home</a>
        <a href="about.html">About Safar North</a>
        <a href="destinations.html">Destinations</a>
      </div>
      <div>
        <h4>2. Choose a Trip</h4>
        <a href="destination-details.html?place=hunza">Destination Details</a>
        <a href="packages.html">Travel Packages</a>
        <a href="booking.html">Plan a Trip</a>
      </div>
      <div>
        <h4>3. Stay &amp; Gear</h4>
        <a href="accommodation.html">Accommodation</a>
        <a href="camping-shop.html">Camping Gear</a>
        <a href="cart.html">Cart</a>
      </div>
      <div>
        <h4>4. Review &amp; Confirm</h4>
        <a href="customer-info.html">Your Details</a>
        <a href="checkout.html">Checkout Summary</a>
        <a href="confirmation.html">Confirmation</a>
      </div>
    </div>
    <p class="copyright">© 2026 Safar North · CL-1000 ICT class project · Photos from Wikimedia Commons (see ASSETS.md)</p>
  </footer>

  <script src="js/script.js"></script>
  <script>
    // ----- Student 2: plan a trip and estimate cost -----

    // Set the minimum selectable date to tomorrow (future-date validation at HTML level)
    (function () {
      let tomorrow = new Date();
      tomorrow.setDate(tomorrow.getDate() + 1);
      let yyyy = tomorrow.getFullYear();
      let mm = String(tomorrow.getMonth() + 1).padStart(2, "0");
      let dd = String(tomorrow.getDate()).padStart(2, "0");
      document.getElementById("date").min = yyyy + "-" + mm + "-" + dd;
    })();

    // Pre-fill saved choices from earlier pages (destination-details, packages)
    let savedTrip = getData("trip", {});
    if (savedTrip.destination && destinationPrices[savedTrip.destination]) {
      document.getElementById("destination").value = savedTrip.destination;
    }
    if (savedTrip.city && cityFares[savedTrip.city]) {
      document.getElementById("city").value = savedTrip.city;
    }
    if (savedTrip.date) {
      document.getElementById("date").value = savedTrip.date;
    }
    if (savedTrip.travellers) {
      document.getElementById("travellers").value = savedTrip.travellers;
    }
    if (savedTrip.package && packages[savedTrip.package]) {
      document.getElementById("package").value = savedTrip.package;
    }

    // Hide the cost breakdown whenever the user changes any field (fix stale total)
    function hideCostBreakdown() {
      document.getElementById("cost-breakdown").style.display = "none";
      document.getElementById("cost-placeholder").style.display = "";
      document.getElementById("form-error").textContent = "";
    }
    document.getElementById("destination").addEventListener("change", hideCostBreakdown);
    document.getElementById("city").addEventListener("change", hideCostBreakdown);
    document.getElementById("date").addEventListener("change", hideCostBreakdown);
    document.getElementById("travellers").addEventListener("input", hideCostBreakdown);
    document.getElementById("package").addEventListener("change", hideCostBreakdown);

    function calculateTrip() {
      let dest = document.getElementById("destination").value;
      let city = document.getElementById("city").value;
      let date = document.getElementById("date").value;
      let travellers = parseInt(document.getElementById("travellers").value, 10);
      let pkg = document.getElementById("package").value;
      let errorEl = document.getElementById("form-error");

      errorEl.textContent = "";

      if (!dest || !destinationPrices[dest]) {
        errorEl.textContent = "Please choose a destination.";
        return;
      }
      if (!city || !cityFares[city]) {
        errorEl.textContent = "Please choose a departure city.";
        return;
      }
      if (!date) {
        errorEl.textContent = "Please choose a travel date.";
        return;
      }
      // Future-date validation: reject any date that is today or in the past
      let selectedDate = new Date(date + "T00:00:00");
      let today = new Date();
      today.setHours(0, 0, 0, 0);
      if (selectedDate <= today) {
        errorEl.textContent = "Travel date must be a future date (at least tomorrow).";
        return;
      }
      if (isNaN(travellers) || travellers < 1 || travellers > 20) {
        errorEl.textContent = "Number of travellers must be between 1 and 20.";
        return;
      }
      if (!pkg || !packages[pkg]) {
        errorEl.textContent = "Please choose a package.";
        return;
      }

      let localCost = destinationPrices[dest];
      let pkgInfo = packages[pkg];
      let cityCost = cityFares[city];
      let perPerson = localCost + pkgInfo.price + cityCost;
      let total = perPerson * travellers;

      document.getElementById("out-dest").textContent = dest;
      document.getElementById("out-local").textContent = pkr(localCost);
      document.getElementById("out-pkg-label").textContent = pkg + " package (" + pkgInfo.nights + " nights)";
      document.getElementById("out-pkg").textContent = pkr(pkgInfo.price);
      document.getElementById("out-city-label").textContent = "Return coach from " + city;
      document.getElementById("out-city").textContent = pkr(cityCost);
      document.getElementById("out-per-person").textContent = pkr(perPerson);
      document.getElementById("out-travellers").textContent = travellers;
      document.getElementById("out-total").textContent = pkr(total);

      document.getElementById("cost-placeholder").style.display = "none";
      document.getElementById("cost-breakdown").style.display = "block";

      let trip = getData("trip", {});
      trip.destination = dest;
      trip.city = city;
      trip.date = date;
      trip.travellers = travellers;
      trip.package = pkg;
      trip.nights = pkgInfo.nights;
      trip.localCost = localCost;
      trip.packagePrice = pkgInfo.price;
      trip.cityFare = cityCost;
      trip.perPerson = perPerson;
      trip.tripTotal = total;
      trip.total = total;
      trip.tripCost = total; // checkout.html reads this value
      saveData("trip", trip);
    }

    if (savedTrip.destination && savedTrip.city && savedTrip.date && savedTrip.travellers && savedTrip.package) {
      // Only auto-calculate if the saved date is still in the future
      let savedDate = new Date(savedTrip.date + "T00:00:00");
      let today = new Date();
      today.setHours(0, 0, 0, 0);
      if (savedDate > today) {
        calculateTrip();
      }
    }
  </script>

</body>
</html>
```

---

## 6. My 60–90 second demo script

1. *(Destination Details, Skardu)* "This page reads `?place=skardu` from the link and shows Skardu's season, highlights, activities and travel notes, with an estimate."
2. Click **Choose a Package**. "The destination is now saved in localStorage. The note at the top says we're planning Skardu."
3. "Three packages: Basic, Comfort and Adventure, each with nights, price per person and what's included." Click **Choose Comfort**.
4. *(Plan a Trip)* "Skardu and Comfort are already filled in." Press **Calculate** without a city: "Please choose a departure city." Choose Lahore and a date, type `25` travellers: "must be between 1 and 20." Change it to `3`.
5. Press **Calculate Estimated Cost**: "15,000 + 35,000 + 12,000 = 62,000 per person, × 3 = PKR 186,000." Click **Next: Choose a Stay** and hand over.
