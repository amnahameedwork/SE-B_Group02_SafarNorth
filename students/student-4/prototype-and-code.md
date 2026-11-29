# Student 4: Review and Confirm

**Student 4 name/rollno: Sufyan Ali Shah ----26i 3057
**Module / feature:** Review details and complete a demo booking.  
**My three pages:** `customer-info.html`, `checkout.html`, `confirmation.html`

This is one part of **Safar North**, a 12-page demo website for a Northern Pakistan tour company. The whole site is one booking journey: **Discover → Choose a Trip → Stay & Gear → Review & Confirm**. I built step 4.

---

## 1. Horizontal prototype (all 3 pages, full layout)

Redraw these on paper. Rules followed:

- All 3 of my pages are drawn in **desktop view**, top to bottom, as complete pages.
- At least one page is also drawn in **mobile view**.
- The **header, nav bar and footer are exactly the same** on every page. Copy them the same way each time. Only the highlighted menu item changes.
- All text is **real Safar North text**, the same as on the website. There is no placeholder text.
- `[photo: ...]` means a photo box and says which real place the photo shows. `[ Button ]` is a button and `[ ... ▼ ]` is a dropdown.

### Desktop 1: Your Details (`customer-info.html`)

```text
+--------------------------------------------------------------------------------------------
| HEADER + NAV BAR  (same on every page; current page = none (journey page))
| [سفر North]    Home   About   Destinations   Packages   Plan a Trip   Stays   Gear   Cart (0)
+--------------------------------------------------------------------------------------------
| BANNER (photo: Baltit Fort, Hunza)
|                   Your Details
|             Who is the lead traveller?
+--------------------------------------------------------------------------------------------
| Steps:  (1. Destination) (2. Package) (3. Plan) (4. Stay & Gear) (5. Confirm)   <- all 5 filled in

|        +----------------------------------------------------------+
|        | Contact details                                          |
|        | [ note ] Demo form: your details stay in this browser    |
|        | only and are not sent to anyone.                         |
|        | Full name      [ e.g. Ali Raza                       ]   |
|        | Email          [ e.g. ali@example.com                ]   |
|        | Mobile number  [ e.g. 03001234567                    ]   |
|        | (red error message here)                                 |
|        | [ ← Back to Cart ]   [ Continue to Checkout → ]          |
|        +----------------------------------------------------------+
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

**What the user does:** The visitor types their name, email and mobile number and clicks **Continue to Checkout**. If something is wrong, a red message explains what to fix.

### Desktop 2: Checkout Summary (`checkout.html`)

```text
+--------------------------------------------------------------------------------------------
| HEADER + NAV BAR  (same on every page; current page = none (journey page))
| [سفر North]    Home   About   Destinations   Packages   Plan a Trip   Stays   Gear   Cart (0)
+--------------------------------------------------------------------------------------------
| BANNER (photo: Passu Cones, Hunza)
|                 Checkout Summary
|          Check everything before you confirm
+--------------------------------------------------------------------------------------------
| Steps:  (1. Destination) (2. Package) (3. Plan) (4. Stay & Gear) (5. Confirm)   <- all 5 filled in

|  +---------------------------------------+   +---------------------------------------+
|  | 🧭 Your trip                           |   | 💰 Estimated cost                      |
|  | Lead traveller ............. Ali Raza |   | Trip (package, local, coach)          |
|  | Destination .................. Skardu |   |                         PKR 186,000   |
|  | Departure city ............... Lahore |   | Stay (5 nights) ......... PKR 60,000  |
|  | Travel date ............... 2027-06-10|   | Camping gear ............ PKR 42,600  |
|  | Package ........... Comfort (5 nights)|   | Estimated total ........ PKR 288,600  |
|  | Travellers ........................ 3 |   | (red message if something is missing) |
|  | Stay ........... Skardu Lakeside Hotel|   | [ Confirm Demo Booking ]              |
|  | Camping gear .... 3-Person Tent × 2   |   | This is a demo. Confirming does not   |
|  |                   Sleeping Bag × 2    |   | book anything or take payment.        |
|  | Edit trip · Edit stay · Edit gear ·   |   |                                       |
|  | Edit details                          |   |                                       |
|  +---------------------------------------+   +---------------------------------------+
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

**What the user does:** The visitor checks every choice and the total. They can click an **Edit** link to go back, or **Confirm Demo Booking**. If the trip or details are missing, the button is turned off and a message says what to do.

### Desktop 3: Booking Confirmation (`confirmation.html`)

```text
+--------------------------------------------------------------------------------------------
| HEADER + NAV BAR  (same on every page; current page = none (journey page))
| [سفر North]    Home   About   Destinations   Packages   Plan a Trip   Stays   Gear   Cart (0)
+--------------------------------------------------------------------------------------------
|                 +------------------------------------------------+
|                 |                    ( ✓ )                        |
|                 |            Thank you, Ali Raza!                 |
|                 |   Your demo trip to Skardu is confirmed.        |
|                 |        [ Reference: SN-DEMO-4821 ]              |
|                 | Destination ......................... Skardu    |
|                 | From ................................ Lahore    |
|                 | Travel date ...................... 2027-06-10   |
|                 | Package ................. Comfort (5 nights)    |
|                 | Travellers ............................... 3    |
|                 | Stay ............... Skardu Lakeside Hotel      |
|                 | Camping gear ...... 3-Person Tent × 2,          |
|                 |                     Sleeping Bag × 2            |
|                 | Estimated total ................ PKR 288,600    |
|                 | [ note ] This is a sample confirmation for a    |
|                 | class project. It is not a real reservation and |
|                 | no payment was taken.                           |
|                 | [ Return to Home ]   [ Plan a New Trip ]        |
|                 +------------------------------------------------+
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

**What the user does:** The visitor sees a success message, a demo reference code and the trip summary, then clicks **Return to Home** or **Plan a New Trip** (which clears the demo data).

### Mobile view: Booking Confirmation (`confirmation.html`): phone view

On a phone the menu folds into a ☰ button and the columns stack one under another.

```text
+------------------------------------
| HEADER (same on every page)
| [سفر North]                  [☰]
+------------------------------------
|            ( ✓ )
|     Thank you, Ali Raza!
|  Your demo trip to Skardu is
|          confirmed.
|  [ Reference: SN-DEMO-4821 ]
| Destination .......... Skardu
| From ................. Lahore
| Travel date ...... 2027-06-10
| Package ..... Comfort (5 nights)
| Travellers ................. 3
| Stay .. Skardu Lakeside Hotel
| Gear ... 3-Person Tent × 2,
|          Sleeping Bag × 2
| Estimated total .. PKR 288,600
| [ note ] Sample confirmation.
| Not a real reservation.
| [ Return to Home ]
| [ Plan a New Trip ]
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

**Feature:** Customer details form → demo booking (`customer-info.html` → `checkout.html` → `confirmation.html`)

Draw each state as its own small screen, left to right, with an arrow between them. There are 5 states, including error states (marked ⚠). Under each arrow, write what the user clicks.

### State 1: Empty details form

```text
+----------------------------------------------------------+
| Full name      [                                     ]   |
| Email          [                                     ]   |
| Mobile number  [                                     ]   |
| [ ← Back to Cart ]   [ Continue to Checkout → ]          |
+----------------------------------------------------------+
```

⬇ **User action:** User types **Ali Raza**, email **ali@example.com**, mobile **123**, then clicks **Continue to Checkout**.

### State 2: ERROR (wrong mobile number)

```text
+----------------------------------------------------------+
| Full name      [ Ali Raza                            ]   |
| Email          [ ali@example.com                     ]   |
| Mobile number  [ 123                                 ]   |
| ⚠ Mobile number must be 11 digits and start with 03.(red)|
| [ ← Back to Cart ]   [ Continue to Checkout → ]          |
+----------------------------------------------------------+
(Other errors: "Please enter your full name." /
 "Please enter a valid email, like ali@example.com")
```

⬇ **User action:** User fixes the number to **03001234567** and clicks **Continue to Checkout**.

### State 3: Checkout summary

```text
+---------------------------------+  +---------------------------------+
| Lead traveller ...... Ali Raza  |  | Trip ............. PKR 186,000  |
| Destination ........... Skardu  |  | Stay (5 nights) ... PKR 60,000  |
| Package .. Comfort (5 nights)   |  | Camping gear ...... PKR 42,600  |
| Travellers .................. 3 |  | Estimated total .. PKR 288,600  |
| Edit trip · stay · gear ·details|  | [ Confirm Demo Booking ]        |
+---------------------------------+  +---------------------------------+
```

⬇ **User action:** User clicks **Confirm Demo Booking**.

### State 4: Confirmation

```text
+--------------------------------------------------+
|                 ( ✓ )                            |
|        Thank you, Ali Raza!                      |
|   Your demo trip to Skardu is confirmed.         |
|      [ Reference: SN-DEMO-4821 ]                 |
|   ... summary ... Estimated total PKR 288,600    |
|   [ Return to Home ]   [ Plan a New Trip ]       |
+--------------------------------------------------+
```

⬇ **User action:** **Return to Home** opens `index.html`. **Plan a New Trip** asks "Clear your demo trip...?", clears the saved data and opens Home.

### Extra state: ERROR on Checkout (nothing planned)

```text
+---------------------------------+  +---------------------------------+
| Destination ....... Not chosen  |  | Estimated total ........ PKR 0  |
| Package ........... Not chosen  |  | ⚠ Please plan your trip first.  |
|                                 |  |   (red, "plan your trip" link)  |
|                                 |  | [ Confirm Demo Booking ] (grey, |
|                                 |  |   turned off)                   |
+---------------------------------+  +---------------------------------+
```

➡ **What happens next:** Shown if someone opens Checkout before planning. The link goes to `booking.html`.

## 3. How my three pages connect

Cart (Student 3) leads to Your Details. That page saves `customer` and opens Checkout. Checkout reads `trip`, `cart` and `customer`, shows the total and saves a `booking` when confirmed. Confirmation reads `booking`.

## 4. How the feature works

**Validation** on Your Details uses simple `if` checks: name at least 3 letters, email must contain `@` and `.`, mobile must be 11 digits starting with `03`.

**Checkout total:**
```
total = trip cost + (stay price per night × nights) + gear subtotal
```
If there is no planned trip or no customer details, `button.disabled = true` turns off the Confirm button and a message with a link explains why. So the button never looks like it works when it doesn't.

**Reference code:** `"SN-DEMO-" + Math.floor(1000 + Math.random() * 9000)` gives a random 4-digit number like `SN-DEMO-4821`. The word DEMO makes it clear this is not a real reservation.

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

### `customer-info.html` (Your Details)

```html
<!DOCTYPE html>
<!-- ===================================================
     Page 10 of 12: Your Details
     Owner: Student 4 - Review and Confirm
     =================================================== -->
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Your Details | Safar North</title>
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
        <a href="booking.html">Plan a Trip</a>
        <a href="accommodation.html">Stays</a>
        <a href="camping-shop.html">Gear</a>
        <a href="cart.html">Cart <span id="cart-count">0</span></a>
      </nav>
    </div>
  </header>

  <main>
    <section class="banner" style="background-image: url('https://commons.wikimedia.org/wiki/Special:FilePath/Baltit_Fort_Hunza_valley.jpg?width=1400')">
      <h1>Your Details</h1>
      <p>Who is the lead traveller?</p>
    </section>

    <section class="section">
      <div class="container narrow">
        <div class="steps">
          <span class="done">1. Destination</span><span class="done">2. Package</span><span class="done">3. Plan</span><span class="done">4. Stay &amp; Gear</span><span class="done">5. Confirm</span>
        </div>

        <form class="box" onsubmit="saveDetails(event)">
          <h3>Contact details</h3>
          <p class="note">Demo form: your details stay in this browser only and are not sent to anyone.</p>
          <div class="field">
            <label for="name">Full name</label>
            <input type="text" id="name" placeholder="e.g. Ali Raza">
          </div>
          <div class="field">
            <label for="email">Email</label>
            <input type="text" id="email" placeholder="e.g. ali@example.com">
          </div>
          <div class="field">
            <label for="phone">Mobile number</label>
            <input type="text" id="phone" placeholder="e.g. 03001234567">
          </div>
          <p class="error" id="details-error"></p>
          <div class="actions">
            <a href="cart.html" class="btn btn-outline">← Back to Cart</a>
            <button type="submit" class="btn">Continue to Checkout →</button>
          </div>
        </form>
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
    // ----- Student 4: customer details form -----

    // If details were saved before, show them again
    let saved = getData("customer", null);
    if (saved != null) {
      document.getElementById("name").value = saved.name;
      document.getElementById("email").value = saved.email;
      document.getElementById("phone").value = saved.phone;
    }

    // Check the form. If it is fine, save it and go to checkout.
    function saveDetails(event) {
      event.preventDefault();               // stop the page from reloading

      let name = document.getElementById("name").value.trim();
      let email = document.getElementById("email").value.trim();
      let phone = document.getElementById("phone").value.trim();
      let error = document.getElementById("details-error");

      if (name.length < 3) {
        error.innerText = "Please enter your full name.";
        return;
      }
      if (email.indexOf("@") == -1 || email.indexOf(".") == -1) {
        error.innerText = "Please enter a valid email, like ali@example.com";
        return;
      }
      // Pakistani mobile: 11 digits, starting with 03
      if (phone.length != 11 || phone.startsWith("03") == false || isNaN(phone)) {
        error.innerText = "Mobile number must be 11 digits and start with 03.";
        return;
      }

      saveData("customer", { name: name, email: email, phone: phone });
      window.location.href = "checkout.html";
    }
  </script>
</body>
</html>
```

### `checkout.html` (Checkout Summary)

```html
<!DOCTYPE html>
<!-- ===================================================
     Page 11 of 12: Checkout Summary
     Owner: Student 4 - Review and Confirm
     =================================================== -->
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Checkout Summary | Safar North</title>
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
        <a href="booking.html">Plan a Trip</a>
        <a href="accommodation.html">Stays</a>
        <a href="camping-shop.html">Gear</a>
        <a href="cart.html">Cart <span id="cart-count">0</span></a>
      </nav>
    </div>
  </header>

  <main>
    <section class="banner" style="background-image: url('https://commons.wikimedia.org/wiki/Special:FilePath/Passu_Cones_-_Hunza_Valley_Pakistan.jpg?width=1400')">
      <h1>Checkout Summary</h1>
      <p>Check everything before you confirm</p>
    </section>

    <section class="section">
      <div class="container">
        <div class="steps">
          <span class="done">1. Destination</span><span class="done">2. Package</span><span class="done">3. Plan</span><span class="done">4. Stay &amp; Gear</span><span class="done">5. Confirm</span>
        </div>

        <div class="grid-2">
          <div class="box">
            <h3>🧭 Your trip</h3>
            <div id="trip-summary"></div>
            <p class="muted" style="margin-top:10px">
              <a href="booking.html">Edit trip</a> · <a href="accommodation.html">Edit stay</a> ·
              <a href="cart.html">Edit gear</a> · <a href="customer-info.html">Edit details</a>
            </p>
          </div>
          <div class="box">
            <h3>💰 Estimated cost</h3>
            <div id="cost-summary"></div>
            <p class="error" id="missing"></p>
            <div class="actions">
              <button class="btn" id="confirm-btn" onclick="confirmBooking()">Confirm Demo Booking</button>
            </div>
            <p class="muted" style="font-size:13px">This is a demo. Confirming does not book anything or take payment.</p>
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
    // ----- Student 4: checkout summary -----

    let trip = getData("trip", {});
    let customer = getData("customer", null);
    let cart = getData("cart", []);

    // Work out each part of the cost (0 if it is missing)
    let tripCost = trip.tripCost || 0;
    let stayPrice = trip.stayPrice || 0;
    let nights = trip.nights || 0;
    let stayCost = stayPrice * nights;
    let gearCost = cartTotal();                       // from script.js
    let grandTotal = tripCost + stayCost + gearCost;

    // List of gear names, e.g. "Sleeping Bag × 2"
    let gearText = "None";
    if (cart.length > 0) {
      gearText = "";
      for (let i = 0; i < cart.length; i++) {
        gearText += cart[i].name + " × " + cart[i].qty + "<br>";
      }
    }

    // Small helper: one "label ..... value" line
    function line(label, value) {
      return '<div class="line"><span>' + label + '</span><span>' + value + '</span></div>';
    }

    let customerName = "Not entered";
    if (customer != null) customerName = customer.name;

    document.getElementById("trip-summary").innerHTML =
      line("Lead traveller", customerName) +
      line("Destination", trip.destination || "Not chosen") +
      line("Departure city", trip.city || "Not chosen") +
      line("Travel date", trip.date || "Not chosen") +
      line("Package", trip.package ? trip.package + " (" + nights + " nights)" : "Not chosen") +
      line("Travellers", trip.travellers || "-") +
      line("Stay", trip.stay || "Not chosen") +
      line("Camping gear", gearText);

    document.getElementById("cost-summary").innerHTML =
      line("Trip (package, local costs, coach)", pkr(tripCost)) +
      line("Stay (" + nights + " nights)", pkr(stayCost)) +
      line("Camping gear", pkr(gearCost)) +
      '<div class="line total"><span>Estimated total</span><span>' + pkr(grandTotal) + '</span></div>';

    // If something important is missing, the Confirm button is turned off and we say why
    let button = document.getElementById("confirm-btn");
    if (!trip.tripCost) {
      button.disabled = true;
      document.getElementById("missing").innerHTML = 'Please <a href="booking.html">plan your trip</a> first.';
    } else if (customer == null) {
      button.disabled = true;
      document.getElementById("missing").innerHTML = 'Please <a href="customer-info.html">enter your details</a> first.';
    }

    // Save the final booking and go to the confirmation page
    function confirmBooking() {
      let booking = {
        ref: "SN-DEMO-" + Math.floor(1000 + Math.random() * 9000),   // e.g. SN-DEMO-4821
        name: customer.name,
        destination: trip.destination,
        city: trip.city,
        date: trip.date,
        package: trip.package,
        nights: nights,
        travellers: trip.travellers,
        stay: trip.stay || "None",
        gear: gearText,
        total: grandTotal
      };
      saveData("booking", booking);
      window.location.href = "confirmation.html";
    }
  </script>
</body>
</html>
```

### `confirmation.html` (Booking Confirmation)

```html
<!DOCTYPE html>
<!-- ===================================================
     Page 12 of 12: Booking Confirmation
     Owner: Student 4 - Review and Confirm
     =================================================== -->
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Booking Confirmation | Safar North</title>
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
        <a href="booking.html">Plan a Trip</a>
        <a href="accommodation.html">Stays</a>
        <a href="camping-shop.html">Gear</a>
        <a href="cart.html">Cart <span id="cart-count">0</span></a>
      </nav>
    </div>
  </header>

  <main>
    <section class="section">
      <div class="container narrow">
        <div class="box center" id="confirmation">
          <h2>No booking yet</h2>
          <p class="muted">Plan a trip and confirm it on the checkout page to see your confirmation here.</p>
          <div class="actions" style="justify-content:center">
            <a href="destinations.html" class="btn">Start Planning</a>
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
    // ----- Student 4: confirmation page -----

    let booking = getData("booking", null);

    if (booking != null) {
      document.getElementById("confirmation").innerHTML =
        '<div class="tick">✓</div>' +
        '<h2>Thank you, ' + booking.name + '!</h2>' +
        '<p>Your <b>demo</b> trip to ' + booking.destination + ' is confirmed.</p>' +
        '<div class="ref">Reference: ' + booking.ref + '</div>' +
        '<div style="text-align:left">' +
          '<div class="line"><span>Destination</span><span>' + booking.destination + '</span></div>' +
          '<div class="line"><span>From</span><span>' + booking.city + '</span></div>' +
          '<div class="line"><span>Travel date</span><span>' + booking.date + '</span></div>' +
          '<div class="line"><span>Package</span><span>' + booking.package + ' (' + booking.nights + ' nights)</span></div>' +
          '<div class="line"><span>Travellers</span><span>' + booking.travellers + '</span></div>' +
          '<div class="line"><span>Stay</span><span>' + booking.stay + '</span></div>' +
          '<div class="line"><span>Camping gear</span><span>' + booking.gear + '</span></div>' +
          '<div class="line total"><span>Estimated total</span><span>' + pkr(booking.total) + '</span></div>' +
        '</div>' +
        '<p class="note">This is a sample confirmation for a class project. It is not a real reservation and no payment was taken.</p>' +
        '<div class="actions" style="justify-content:center">' +
          '<a href="index.html" class="btn">Return to Home</a>' +
          '<button class="btn btn-outline" onclick="startOver()">Plan a New Trip</button>' +
        '</div>';
    }
  </script>
</body>
</html>
```

---

## 6. My 60–90 second demo script

1. *(Your Details)* Type a wrong mobile number such as `123` and press **Continue**. "Our JavaScript checks the form and shows this message." Fix it to `03001234567` and continue.
2. *(Checkout)* "This page collects everything saved in localStorage: the trip, the stay, the gear and the customer."
3. Point to the cost box: "Trip 186,000 + stay 60,000 + gear = the estimated total. You can still click an Edit link to change something."
4. Click **Confirm Demo Booking**. "It makes a demo reference code and saves the booking."
5. *(Confirmation)* "Here is the success message with the reference and the full summary. It clearly says this is a demo, not a real reservation." Click **Plan a New Trip** to show that it clears the data and returns home.
