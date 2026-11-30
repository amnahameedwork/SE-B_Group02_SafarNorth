# Safar North

**Theme:** #24 Northern Pakistan Tour Company · CL-1000 ICT Project · Section SE-B · Group 02

Safar North is a 12-page demo website for a Northern Pakistan tour company. A visitor discovers a destination, chooses a package, plans the trip, adds a stay and camping gear, and confirms a demo booking.

## Links

- **Live website:** https://amnahameedwork.github.io/SE-B_Group02_SafarNorth/
- **Google Form (user feedback):** https://docs.google.com/forms/d/e/1FAIpQLSeCBAgRwmE1dt0fvbUcILCT3y-AwqartnGrMBNlQwohWOaDLg/viewform
- **Google Form responses (opens for the form owner, signed in with the NU account):** https://docs.google.com/forms/d/1JFB1QuCOG1RggypPjMcfQhc5MhS-eqirojydVXsdfe0/edit#responses
- **Responses spreadsheet (shared with the four group members):** https://docs.google.com/spreadsheets/d/1RM_IPOVWIUl-OFP69STaFnCRqiPHY1dnCQewHStK8gY/edit
- **Repository:** https://github.com/amnahameedwork/SE-B_Group02_SafarNorth

## Project Overview

Built with HTML5, CSS3 and vanilla JavaScript. No frameworks or libraries. Data is kept in the browser with `localStorage`; no real bookings or payments are made.

## Folder Structure

| Path | What it holds |
| :--- | :--- |
| `index.html` | Home page |
| `pages/` | The other 11 pages |
| `css/` | Shared stylesheet |
| `js/` | Shared script |
| `images/` | Photos and illustrations (credits in `ASSETS.md`) |
| `docs/` | Prototype and Feedback Report, prototype photos, feedback photos and AI session logs |

---

## Contribution Table

| Name | Roll Number | Pages Built | Features Built |
| :--- | :--- | :--- | :--- |
| Muhammad Qasim | 26i-3055 | `index.html` (Home)<br>`about.html` (About Safar North)<br>`destinations.html` (Destinations) | Shared responsive layout & navigation, Interactive FAQ accordion with expand/collapse all, Dynamic destination catalogue rendering, Real-time search filter with empty state, Trip Budget Estimator with validation & localStorage persistence, Local image optimization & asset attribution. |
| Umar Hassan | 26i-3056 | `destination-details.html` (Destination Details)<br>`packages.html` (Travel Packages)<br>`booking.html` (Plan a Trip) | Destination details driven by a URL parameter (Hunza, Skardu, Naran Kaghan), Highlights / activities / travel notes with a per-person estimate, Three tour packages (Basic, Comfort, Adventure) with selection, Plan a Trip booking form with field validation, Estimated trip cost breakdown, Trip saved in localStorage and pre-filled across pages. |
| Amna Hameed | 26i-3058 | `accommodation.html` (Accommodation)<br>`camping-shop.html` (Camping Gear)<br>`cart.html` (Cart) | Stay selection (guest house, hotel, campsite) with per-night cost × package nights and a "no stay" option, Camping gear shop with Add to Cart, live cart count and confirmation message, Mountain safety tips, Cart with quantity editing (1–10 validation), item removal, live subtotal, Clear Cart button and empty-cart state. |
| Muhammad Sufyan Ali Shah | 26i-3057 | `customer-info.html` (Your Details)<br>`checkout.html` (Checkout Summary)<br>`confirmation.html` (Booking Confirmation) | Customer details form with name, email and Pakistani mobile validation, Checkout summary combining trip, stay, gear and customer data with an estimated total, Confirm button disabled with guidance when information is missing, Demo booking confirmation with reference code, itinerary summary and Start Over. |

---

## Feature Table

Every member's three pages cover all six feature categories.

| Feature | Category | Page | Member |
| :--- | :--- | :--- | :--- |
| Destination card catalogue rendered from a JavaScript data array | Data & Display | `destinations.html` | Muhammad Qasim (26i-3055) |
| Real-time destination search and keyword filter, with a no-results state and quick reset | Data & Display | `destinations.html` | Muhammad Qasim (26i-3055) |
| Trip Budget Estimator form (destination, whole-number travellers 1–50) with error messages | Forms & Input | `destinations.html` | Muhammad Qasim (26i-3055) |
| Estimator preferences saved and restored (`localStorage` key: `estimator`) | State & Memory | `destinations.html` | Muhammad Qasim (26i-3055) |
| Collapsible FAQs with single and expand/collapse-all toggles | Interaction | `about.html` | Muhammad Qasim (26i-3055) |
| Estimator cost breakdown and total, with a clear/reset flow | Logic & Calculation | `destinations.html` | Muhammad Qasim (26i-3055) |
| Shared responsive header, mobile menu drawer and footer | Responsive & Accessible | `index.html`, `about.html`, `destinations.html` | Muhammad Qasim (26i-3055) |
| Local optimised images with alt text and a fallback picture if one fails to load | Responsive & Accessible | `index.html`, `about.html`, `destinations.html` | Muhammad Qasim (26i-3055) |
| Destination details built from a data object chosen by URL parameter (`?place=hunza`, `skardu`, `naran`) | Data & Display | `destination-details.html` | Umar Hassan (26i-3056) |
| Highlights, activities, travel notes and best season lists generated from the same data | Data & Display | `destination-details.html` | Umar Hassan (26i-3056) |
| Plan a Trip booking form with validation (required fields, future date, travellers 1–20) | Forms & Input | `booking.html` | Umar Hassan (26i-3056) |
| Chosen destination, package and trip details saved and pre-filled across pages (`localStorage` key: `trip`) | State & Memory | `packages.html`, `booking.html` | Umar Hassan (26i-3056) |
| Choose-a-package buttons, and an estimate panel that resets when any field changes | Interaction | `packages.html`, `booking.html` | Umar Hassan (26i-3056) |
| Per-person "Estimate from" cost on the details page | Logic & Calculation | `destination-details.html` | Umar Hassan (26i-3056) |
| Estimated trip cost breakdown: (local costs + package + return coach) × travellers | Logic & Calculation | `booking.html` | Umar Hassan (26i-3056) |
| Labelled form fields, error message announced to screen readers, and a layout that stacks on phones | Responsive & Accessible | `booking.html` | Umar Hassan (26i-3056) |
| Cart table rendered from the saved cart array, with an empty-cart message | Data & Display | `cart.html` | Amna Hameed (26i-3058) |
| Quantity editing with validation (whole number 1–10) and an error message | Forms & Input | `cart.html` | Amna Hameed (26i-3058) |
| Cart and chosen stay saved across pages and reloads (`localStorage` keys: `cart`, `trip`) | State & Memory | `accommodation.html`, `camping-shop.html`, `cart.html` | Amna Hameed (26i-3058) |
| Stay selection (guest house, hotel or campsite) with a highlighted choice and a "no stay needed" option | Interaction | `accommodation.html` | Amna Hameed (26i-3058) |
| Add to Cart with a confirmation message and live cart count in the menu; Remove and Clear Cart buttons | Interaction | `camping-shop.html`, `cart.html` | Amna Hameed (26i-3058) |
| Stay cost = price per night × package nights | Logic & Calculation | `accommodation.html` | Amna Hameed (26i-3058) |
| Running gear total on the Camping Gear page, and line totals and gear subtotal on the Cart that update while a quantity is typed | Logic & Calculation | `camping-shop.html`, `cart.html` | Amna Hameed (26i-3058) |
| Cards stack to one column on phones, the cart table scrolls sideways, and every image has alt text | Responsive & Accessible | `accommodation.html`, `camping-shop.html`, `cart.html` | Amna Hameed (26i-3058) |
| Checkout summary of trip, stay, gear and customer built from saved data, with edit links | Data & Display | `checkout.html` | Muhammad Sufyan Ali Shah (26i-3057) |
| Booking confirmation with reference code (`SN-DEMO-xxxx`) and itinerary summary generated by JavaScript | Data & Display | `confirmation.html` | Muhammad Sufyan Ali Shah (26i-3057) |
| Customer details form with validation (name, email format, 11-digit mobile starting with 03) | Forms & Input | `customer-info.html` | Muhammad Sufyan Ali Shah (26i-3057) |
| Customer details saved and pre-filled (`localStorage` key: `customer`); Plan a New Trip clears the demo data | State & Memory | `customer-info.html`, `confirmation.html` | Muhammad Sufyan Ali Shah (26i-3057) |
| Confirm button disabled, with guidance, when trip or customer details are missing | Interaction | `checkout.html` | Muhammad Sufyan Ali Shah (26i-3057) |
| Print button on the booking confirmation | Interaction | `confirmation.html` | Muhammad Sufyan Ali Shah (26i-3057) |
| Estimated grand total (trip + stay + gear) | Logic & Calculation | `checkout.html` | Muhammad Sufyan Ali Shah (26i-3057) |
| Labelled form fields, the cursor moves to the first invalid field, and summary boxes stack to one column on phones | Responsive & Accessible | `customer-info.html`, `checkout.html` | Muhammad Sufyan Ali Shah (26i-3057) |
