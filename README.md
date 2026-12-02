# Shiu Pong Group: website and property search

A corporate redesign for Shiu Pong Group, a Toronto real estate developer and property manager, including a custom property search built on the Google Maps and Street View APIs.

**Live:** [shiupong.com](https://shiupong.com)
**Source:** private client code, available on request. [Get in touch](https://jmckean.ca/#contact) and I'll give you read access.

![Shiu Pong Group homepage](screenshots/shiupong.webp)

## The problem

A dated custom PHP site was slow to update and no longer reflected the scale of a Toronto property business.

## What I built

- **A rebuild in Astro**, with hand-coded, component-based templates organised around the company's residential, retail and development divisions.
- **A property search across 100 managed buildings.** Visitors search by city; results appear as map markers and as cards with a Street View image of each building, its office and street address.
- **Data the office can maintain:** the property list is a single JSON file (name, city, office, street, coordinates), so adding a building needs no database or code change.
- **Consultation and contact forms** with reCAPTCHA and email delivery to the office.
- **Design, video and SEO:** page design, homepage and about-page video, and on-page SEO, plus an accessibility statement page.

![Property search: city search, map marker with building details, and Street View result cards](screenshots/shiupong-search.webp)

## Technical notes

- Static Astro output with a few React islands (Radix accordion), Swiper sliders and Lenis smooth scrolling.
- The search runs in the browser: it filters the JSON by city, drops a marker per result on the Google map and builds each card's image from the Street View Static API using the building's coordinates.
- Forms are handled by small PHP scripts on the host, with the reCAPTCHA secret kept out of the codebase.

**Stack:** Astro · JavaScript · React · SCSS · Google Maps JavaScript API · Street View Static API · PHP
