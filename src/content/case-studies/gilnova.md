---
project: gilnova
headline: A property website for Ghana, built on one idea. Know before you pay.
role: Freelance, for a client. Design, copy, and front end.
period: Dec 2026
platforms:
  - Six-page website
  - Desktop and phone
  - WhatsApp enquiries
screensNote: Screens from the first version of the site. The listings are samples with free stock photos, standing in until the client sends real ones.
metrics:
  - value: '6'
    label: Pages, with no server and no build step
  - value: '17'
    label: Services in six groups, each a tap from the form
  - value: '4'
    label: Checks before you pay, on every listing
  - value: '0'
    label: Enquiries kept on the website
gallery:
  - image: ../../assets/case-studies/gilnova/home-hero.webp
    alt: 'The Gilnova home page at dusk, with the headline Know before you pay., a line about homes, land and offices to buy or rent, and a search bar for rent or buy, area, type and budget.'
    caption: The home page leads with the search and the idea the whole site argues for.
    device: desktop
    card: true
  - image: ../../assets/case-studies/gilnova/listings-rent.webp
    alt: 'Places to rent, filtered to two or more bedrooms, saying 3 properties to rent above cards marked For rent and Sample.'
    caption: Filters live in the address bar, so a search can be sent as a link. These are sample listings.
    device: desktop
  - image: ../../assets/case-studies/gilnova/property-top.webp
    alt: 'Property page for a four-bedroom house with pool in East Legon Hills, reference GL-101, for sale at GH₵ 5,400,000, with a large photo and four smaller ones.'
    caption: A page for every listing, with its reference number to quote on WhatsApp.
    device: desktop
  - image: ../../assets/case-studies/gilnova/property-checks.webp
    alt: 'The same property further down, with what is included and Before you pay for this one, four checks from walking the boundary to paying against a signed agreement, beside a form to book a viewing.'
    caption: Every listing ends with the checks to make before paying, written for a sale or a rental.
    device: desktop
  - image: ../../assets/case-studies/gilnova/home-stories.webp
    alt: "You've heard the stories., listing the agent who took a viewing fee then showed you a gate, the landlord who wanted two years' rent up front, and the plot sold to two buyers at once."
    caption: The stories every house hunter has heard, and the reason for the site's one idea.
    device: desktop
  - image: ../../assets/case-studies/gilnova/home-services.webp
    alt: 'The home page service list, with Property valuation and market assessment highlighted and a photo beside it lined up with that row.'
    caption: A photo glides beside the service list to line up with the row under the pointer.
    device: desktop
  - image: ../../assets/case-studies/gilnova/services-spotlight.webp
    alt: 'The Services page at Land services, with an On this page index marking that group, and a photo of a surveyor shown in muted tones except for a patch of true colour under the pointer.'
    caption: The index tracks the group in view, and the pointer brings a photo's colour through a spotlight.
    device: desktop
  - image: ../../assets/case-studies/gilnova/brief-sell.webp
    alt: 'The Tell us what you need form with Sell or let my property chosen, asking where the property is, an optional asking price, bedrooms and when, then a name and phone number.'
    caption: The form changes with the answer. Selling asks for an asking price instead of a budget.
    device: desktop
  - image: ../../assets/case-studies/gilnova/phone-home.webp
    alt: 'The home page on a phone, with the headline Know before you pay. and the search stacked into one card.'
    device: phone
  - image: ../../assets/case-studies/gilnova/phone-property.webp
    alt: 'A two-bedroom apartment on a phone, with its photos, the details, and WhatsApp and Call buttons pinned to the bottom of the screen.'
    device: phone
    card: true
  - image: ../../assets/case-studies/gilnova/phone-listings.webp
    alt: 'Homes for sale on a phone, with the filters in two columns, 5 properties for sale, and the first listing card.'
    device: phone
---

## The brief

Gilnova Properties is a real estate business in Ghana. It sells and rents homes, land and offices, and it also handles land searches and title registration, valuations, construction, design and property management. They came to me with a logo and a business profile, and no website. They needed a place to show their listings and every service, a way for people to get in touch that ends up on the business's WhatsApp, and a site that runs on any ordinary host and can be kept up to date from a short guide.

## Know before you pay

Everyone looking for a house in Ghana has heard the stories: the agent who took a viewing fee and then showed you a gate, the landlord who wanted two years' rent before you could move in, the plot sold to two buyers at once. Each one starts with paying before you know. So the whole site makes one argument: see the place properly, know who owns it, check the papers, get it in writing, then pay.

Every property page ends with "Before you pay for this one", four checks for that kind of deal. A rental says to view it properly, meet the landlord, read the tenancy agreement first, and get a receipt for every payment. A sale says to walk the boundary against the site plan, ask for the papers, have your lawyer search at the Lands Commission, and pay against a signed agreement. The FAQ answers the questions people actually ask, such as how much rent advance they'll have to pay, and every legal fact in it is listed with its source, for a lawyer to look over.

## Listings without a database

There is no back end. Every listing is one entry in a single file, with a reference number like GL-101 that a visitor can quote on WhatsApp. The listings page filters by rent or buy, type, area, bedrooms and budget, and keeps the choices in the address bar, so a search can be sent to someone as a link. The budget ranges follow the choice, monthly rents for renting and totals for buying, and a budget that no longer fits is cleared instead of quietly hiding every result.

Each property page has the full price, the rent advance where there is one, the details and what's included, and three similar places: the same type first, then the closest in price. A reference that no longer exists gets a page that says it may have been let or sold, with a way to ask for something like it. Until the client sends real listings, ten samples with free stock photos stand in, each tagged Sample, with a note in the footer. One setting turns all of that off.

## Enquiries that land on WhatsApp

With no server, every form ends in WhatsApp. The visitor fills in a short brief, and the button opens WhatsApp with the message already written to the business number, so nothing is sent until they press send and nothing is stored on the site. On a property page, a viewing request arrives as "I would like to book a viewing for GL-103", followed by the listing's name and area, the visitor's name and their number.

The brief changes with what the visitor wants to do. Renting and buying ask for a budget, selling asks for an optional asking price and where the property is, and "Other services" offers every service in its group. Buttons across the site, such as "Get a plot checked" on the Services page, open the form with the right choice already made. A missing name or number keeps WhatsApp closed and puts the cursor in the field to fix.

## Motion with manners

Headings rise in word by word, photos open like a blind, and scrolling is smoothed, with GSAP and Lenis. On the home page, a photo glides beside the service list to sit level with whichever row is under the pointer. On the Services page, each photo sits in a muted tone until the pointer brings its true colour through a soft spotlight. The photo viewer follows your finger, carries on at the speed of a flick, and stretches at the first and last photo instead of stopping dead.

The motion steps aside when it should. Screen readers hear each heading as one sentence, not a run of single words. Anyone whose device asks for reduced motion gets every section already in place, with no smooth scrolling. Hover effects stay off on touch screens, where the service list shows small photos inline and the Services page shows its photos in full colour.

## Built to hand over

The site is plain HTML, CSS and JavaScript. The deploy folder is the whole website, so it can go on any host as it is. It's on Vercel now, where every push to the main branch publishes the site again. A README walks through the common changes: adding a listing, changing the WhatsApp number, turning off the samples, and moving to another web address. Beside it sits a checklist of what the client needs to confirm or send, and every photo, icon set, font and library is credited.

## The hard parts

- **Six pages, one header, no build step.** The header, the footer, the page head and the brief form are the same on every page, but plain HTML can't include one file in another, and copies kept by hand drift apart. A small script writes each shared piece into every page between marker comments, so the pages stay plain HTML that any host can serve, and they can never disagree.
- **Updates browsers wouldn't show.** Browsers keep saved copies of stylesheets and scripts, so a fix could go live while returning visitors still got the old file. The same script tags every stylesheet and script link with a fingerprint of the file's contents. The address changes whenever the file does, and browsers fetch the new one. The local preview server tells the browser to keep nothing, so a reload during review always shows the latest version.
- **Fields that change with the answer.** The brief shows different fields for renting, buying, selling and other services, and a hidden field still holds whatever was typed into it. The WhatsApp message is built only from the fields on screen, so a budget picked under Buy doesn't travel with a message about selling. I checked it by switching choices halfway through and reading the message WhatsApp would receive.
- **Reveals that hid content from the keyboard.** Sections fade in as they scroll into view, so everything further down starts out invisible. Someone moving through the page with the Tab key could land on a link nobody could see. Focusing anything inside a section that hasn't appeared yet now shows it at once.
- **Promises the business has to keep.** A website's copy is a list of promises, and the business is the one that has to keep them. So there are no invented statistics, testimonials, awards or partner logos. The promises the copy does make, such as showing the advance on every rental or doing viewings on video for people abroad, are written down in a checklist for the client to go through line by line. Where the brief left something open, the site uses the plainest wording that fits, and the question went on the same list.

## What's next

- The client's real listings and photos in place of the samples, then a move to their own domain.
- A short film for the home page that plays as you scroll, from a site plan drawing to an open front door, once the client approves the idea.
- Enquiries by email as well as WhatsApp, through a form service.

## Stack

- **Site:** HTML, CSS and JavaScript, with no framework. GSAP and ScrollTrigger for motion, Lenis for smooth scrolling, the Solar icon set, and the Outfit typeface.
- **Tooling:** a Node.js script that writes the shared pieces into every page and fingerprints the CSS and JavaScript, and a small Python preview server.
