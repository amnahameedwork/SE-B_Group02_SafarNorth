# Student 1: Discover Safar North

**Student 1 name:** Muhammad Qasim (26I-3055), branch `i263055`\
**Module / feature:** Discover Safar North --- introduce the website,
explain the project and help visitors choose a destination.\
**My three pages:** `index.html`, `about.html`, `destinations.html`

Safar North is a **12-page student demo website** for planning a tour to
Northern Pakistan. The complete user journey is **Discover → Choose a
Trip → Stay & Gear → Review & Confirm**. My responsibility is the
**Discover** part. The website is a class demonstration; it does not
take real bookings or payments.

------------------------------------------------------------------------

## 1. Horizontal prototype (three desktop pages and one mobile page)

I designed the overall layout of my three pages before explaining the
interactive part. Each page uses the same site header, navigation menu
and footer. The active menu link changes with the page. The mobile view
has a menu button instead of showing the full navigation row.

**Drawing key:** `[photo]` = image area, `[Button]` = clickable button,
`[input]` = text field, `[dropdown v]` = dropdown list. The layouts
below are simplified text sketches; the separate Student 1 prototype
sheet contains the larger chart-paper reference.

### Desktop 1: Home (`index.html`)

``` text
+--------------------------------------------------------------------------+
| Safar North | Home About Destinations Packages Plan a Trip Stays Gear Cart|
+--------------------------------------------------------------------------+
| [ HERO PHOTO: Attabad Lake, Hunza Valley ]                               |
| Plan your trip to the mountains of Northern Pakistan                     |
| [ Explore Destinations ]  [ Plan a Trip ]                                 |
+--------------------------------------------------------------------------+
| Featured Destinations                                                    |
| [photo Hunza]       [photo Skardu]        [photo Naran Kaghan]            |
| Hunza Valley        Skardu                Naran Kaghan                    |
| [View Details]      [View Details]        [View Details]                  |
+--------------------------------------------------------------------------+
| How Trip Planning Works                                                  |
| [1 Discover] [2 Choose] [3 Stay & Gear] [4 Confirm]                       |
+--------------------------------------------------------------------------+
| What Travellers Say: three sample reviews                                |
+--------------------------------------------------------------------------+
| FOOTER: Discover | Choose a Trip | Stay & Gear | Review & Confirm         |
| Demo contact information, Start Over, project notice                     |
+--------------------------------------------------------------------------+
```

**What the visitor does:** The visitor reads the introduction, explores
Hunza, Skardu and Naran Kaghan, or clicks a button to continue planning.
Each destination's **View Details** button opens its details page.

### Desktop 2: About (`about.html`)

``` text
+--------------------------------------------------------------------------+
| SAME HEADER AND NAVIGATION (About is active)                             |
+--------------------------------------------------------------------------+
| About Safar North | [landscape banner]                                   |
+--------------------------------------------------------------------------+
| [photo: Baltit Fort, Karimabad] | Who we are                             |
|                               | Purpose of this student tour demo       |
+--------------------------------------------------------------------------+
| What the website offers                                                  |
| [Destinations] [Packages] [Stays & Gear] [Booking Summary]               |
+--------------------------------------------------------------------------+
| Why travel with a local company?  | Our team                             |
+--------------------------------------------------------------------------+
| Frequently Asked Questions                            [Expand All]       |
| > Is this a real booking website?                                        |
| > Which cities can I travel from?                                        |
| > When is the best time to visit the north?                              |
| > How is the trip cost worked out?                                       |
+--------------------------------------------------------------------------+
| Contact: demo details | [See Destinations]                               |
+--------------------------------------------------------------------------+
| SAME FOOTER                                                              |
+--------------------------------------------------------------------------+
```

**What the visitor does:** The visitor learns what Safar North offers,
opens individual FAQ questions or uses **Expand All**, then goes to
Destinations.

### Desktop 3: Destinations (`destinations.html`)

``` text
+--------------------------------------------------------------------------+
| SAME HEADER AND NAVIGATION (Destinations is active)                      |
+--------------------------------------------------------------------------+
| Destinations | [banner: Passu Cones]                                     |
| Choose a place to start planning your trip                               |
+--------------------------------------------------------------------------+
| Search destinations                                                     |
| [ Search by place, region, or landmark... ] [Clear Search]               |
| Showing all 3 destinations                                               |
+--------------------------------------------------------------------------+
| [Hunza Valley]       [Skardu]             [Naran Kaghan]                 |
| [photo + price]      [photo + price]      [photo + price]                 |
| [View Details]      [View Details]       [View Details]                  |
+--------------------------------------------------------------------------+
| Trip Budget Estimator                                                    |
| Destination [ -- Choose a destination -- v ]                             |
| Number of Travellers [ e.g. 2 ]                                         |
| [Calculate Estimated Cost] [Reset]                                       |
| [Result: estimated starting cost, shown after valid calculation]          |
+--------------------------------------------------------------------------+
| SAME FOOTER                                                              |
+--------------------------------------------------------------------------+
```

**What the visitor does:** The visitor searches for a place or landmark.
The matching cards appear immediately. The visitor can clear the search,
view a destination or estimate a starting trip cost.

### Mobile view: Home (`index.html`)

``` text
+-----------------------------------+
| Safar North                   [≡] |
+-----------------------------------+
| [Hero photo: Attabad Lake]         |
| Plan your trip to the mountains   |
| of Northern Pakistan              |
| [Explore Destinations]            |
| [Plan a Trip]                     |
+-----------------------------------+
| Featured Destinations             |
| [Hunza photo and details]         |
| [Skardu photo and details]        |
| [Naran photo and details]         |
+-----------------------------------+
| How Trip Planning Works           |
| [Discover] [Choose]               |
| [Stay & Gear] [Confirm]           |
+-----------------------------------+
| Reviews and stacked footer links  |
+-----------------------------------+
```

**Responsive design:** On a narrow screen, the navigation uses a menu
button and the page cards stack vertically for easier reading.

------------------------------------------------------------------------

## 2. Vertical prototype: Trip Budget Estimator

The vertical prototype follows one feature through different user
actions. This feature is inside `destinations.html` and uses JavaScript
for validation and calculations.

### State 1 --- Empty estimator

``` text
Trip Budget Estimator
Destination [-- Choose a destination -- v]
Number of Travellers [e.g. 2]
[Calculate Estimated Cost] [Reset]
Estimated starting cost: hidden
```

The user has not chosen a destination or entered the number of
travellers.

### State 2 --- Error: destination not selected

``` text
Destination [-- Choose a destination -- v]
Number of Travellers [blank]
[Calculate Estimated Cost]
ERROR: Please choose a destination.
```

Clicking **Calculate Estimated Cost** without a destination shows an
error and does not display a total.

### State 3 --- Error: zero travellers

``` text
Destination [Skardu v]
Starting price per person: PKR 41,000
Number of Travellers [0]
[Calculate Estimated Cost]
ERROR: At least 1 traveller is required.
```

The visitor must enter a positive whole number.

### State 4 --- Error: too many travellers

``` text
Destination [Skardu v]
Number of Travellers [60]
[Calculate Estimated Cost]
ERROR: This estimator supports up to 50 travellers.
```

The estimator allows **1 to 50** travellers. It also rejects blank,
non-numeric and decimal entries.

### State 5 --- Success: cost calculated

``` text
Destination [Skardu v]
Starting price per person: PKR 41,000
Number of Travellers [3]
[Calculate Estimated Cost]
Estimated starting cost for your trip: PKR 123,000
PKR 41,000 × 3 travellers
```

The JavaScript formula is:

`Estimated total = Starting price per person × Number of travellers`

The starting prices currently used in the code are:

  Destination      Starting price per person
  -------------- ---------------------------
  Hunza Valley                    PKR 38,000
  Skardu                          PKR 41,000
  Naran Kaghan                    PKR 32,000

These are **sample starting estimates**, not final booking quotations.

### State 6 --- Reset

``` text
[Reset clicked]
Destination [-- Choose a destination -- v]
Number of Travellers [blank]
Estimated starting cost: hidden
Errors: cleared
```

Reset removes the estimator's saved preferences and returns it to its
initial state.

**Prototype arrows for the chart:** Empty → Calculate without
destination → Error → Select Skardu and enter 0 → Error → Enter 60 →
Error → Enter 3 → Success → Reset → Empty.

------------------------------------------------------------------------

## 3. Implementation: how I built my pages

### Files and technologies

  -----------------------------------------------------------------------
  File or technology                  What I used it for
  ----------------------------------- -----------------------------------
  `index.html`                        Home page, hero banner, featured
                                      places, planning steps and sample
                                      reviews

  `about.html`                        Project introduction, services,
                                      team, FAQs and demo contact
                                      information

  `destinations.html`                 Dynamic destination cards, live
                                      search and budget estimator

  `css/style.css`                     Shared colours, fonts, spacing,
                                      header, footer and responsive
                                      layout

  `js/script.js`                      Shared website helper functions
                                      such as mobile menu and storage
                                      utilities

  HTML5                               Headings, sections, forms, links,
                                      images and buttons

  CSS3                                Layout, cards, colours and
                                      mobile-friendly design

  JavaScript                          Search, FAQ interaction, input
                                      validation, calculation and reset

  `ASSETS.md`                         Image credits and asset
                                      documentation
  -----------------------------------------------------------------------

### Home page

I used HTML sections for the hero banner, featured destinations, four
planning steps and sample reviews. The featured cards link to
`destination-details.html` using place values such as `?place=hunza`.

### About page

I added an introduction to the demo company, four service cards, team
information, FAQs and contact information. FAQ questions use expandable
sections, and **Expand All** lets the visitor open the questions
together.

### Destinations page

I used a JavaScript array to store the destination information for
Hunza, Skardu and Naran Kaghan. JavaScript creates the cards and filters
them based on the search text. The search can match a place, region,
description or landmark. If nothing matches, the page displays a
no-results message and a way to show all destinations again.

### Trip Budget Estimator

I used a destination dropdown, traveller input, Calculate button, Reset
button and a hidden result area. JavaScript first checks the input, then
multiplies the sample price by the traveller count. It shows a clear
error if the input is invalid. The estimator saves destination and
traveller preferences in the browser's `localStorage` under a separate
`estimator` key, so it does not overwrite the booking, trip or cart
data.

When a valid estimate is displayed, a **Plan this trip** button appears
inside the result box. Clicking it saves the estimated destination to
`trip.destination` in `localStorage` and redirects to `booking.html`. If
the user edits the destination or traveller count after calculating, the
result box hides immediately so outdated selections cannot be
transferred.

The code is kept straightforward using basic HTML, CSS, JavaScript
variables, conditions, functions, arrays and event handlers.

------------------------------------------------------------------------

## 4. Testing and checks

The following are **test cases to demonstrate** during final testing; a
checked result should only be marked after running the website in a
browser.

  -----------------------------------------------------------------------
  Test case                           Expected result
  ----------------------------------- -----------------------------------
  Open `index.html`                   Hero, destination cards, planning
                                      steps and reviews appear

  Click a Home destination's View     Correct destination details page
  Details                             opens

  Open `about.html` and click an FAQ  Question expands or collapses

  Click Expand All on About           FAQ sections expand

  Search `Skardu` on Destinations     Skardu card appears

  Search a non-existing place         No-results message appears

  Click Clear Search                  All three destination cards return

  Calculate with no destination       Error: Please choose a destination.

  Calculate with 0 travellers         Error: At least 1 traveller is
                                      required.

  Calculate with 60 travellers        Error: supports up to 50
                                      travellers.

  Calculate Skardu for 3 travellers   PKR 123,000 appears

  Click Reset                         Fields and result return to empty
                                      state

  Open the pages on a narrow screen   Menu and cards adjust for mobile
                                      layout
  -----------------------------------------------------------------------

**Testing note:** My original Student 1 pull request reported automated
estimator checks. This writeup does not claim that the final integrated
website has passed every test; the team should verify the live site
after all merges.

------------------------------------------------------------------------

## 5. How my module connects to the rest of Safar North

The Home and Destinations pages lead visitors to the **Choose a Trip**
module. From there, the user can select a package and booking details,
continue to accommodation and camping gear, and finally review the trip
summary. I kept the shared navigation and footer consistent so the
visitor can move between the modules.

The budget estimator is an early planning tool. It shows a starting
estimate, while later booking pages handle the more detailed trip
information.

## 6. Prototype and AI documentation

-   **Chart-paper prototype:** Student 1 prototype sheet supplied
    separately; includes three desktop layouts, one mobile layout and
    six estimator states.
-   **Development branch:** `i263055`.
-   **AI session logs:** `docs/ai-logs/26i-3055/`.
-   **GitHub workflow:** Individual branch, commits, pull request, group
    review and merge to `main`.
-   **Live demo:**
    https://amnahameedwork.github.io/SE-B_Group02_SafarNorth/

**My contribution:** I worked on the Discover module: Home, About,
Destinations, destination search and Trip Budget Estimator. The other
students built the later booking stages.
