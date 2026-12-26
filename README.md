# Dhaka Comfort Routes

**Live demo: https://tanjilaafsarirubina.github.io/dhaka-comfort-routes/** (works on phones and computers)

A prototype walking router for Dhaka. It steers pedestrians around streets that other people reported as uncomfortable, and it keeps the people who report anonymous. It is part of our undergraduate thesis at BRAC University, *A Privacy-Preserving Crowdsensing Framework for Subjective Urban Safety and Navigation in Bangladesh*. This phase focuses on Dhaka.

<img src="assets/screenshot.jpg" width="270" alt="The app on a phone: a comfort-aware route and the shortest route across Badda, with walking times">

## What you can try

- **Route:** pick a start and a destination. The app shows the comfort-aware route (solid) beside the shortest route (dotted), with walking times and the flagged streets it avoids. Routes stay off flyovers, U-loops and expressways, and cross big roads at junctions (small ones too), zebra crossings or foot over bridges, only where a crossing is needed. A walk to or from a campus, hospital, market or park starts or ends at its gate.
- **Report:** tap a street, tag what felt wrong (for example poor lighting, staring or men idling at corners) and send an anonymous report. Each phone gets ten report tokens a day.
- **Priorities:** choose one of two presets drawn from our survey of 702 Dhaka pedestrians, or set your own weights, the detour limit (15% by default) and whether comfort routing applies always or only after dark.
- **How it works:** the privacy design in plain language, with a live test of what one phone, or five phones, can do to the map.
- **Map:** central Dhaka, from Uttara to Old Dhaka: today's city corporation area without the outer areas that joined the city in 2016, but with Badda, Bashundhara and all of Uttara Model Town. The edges are approximate. Building outlines are left out so the page stays light on phones. A report covers a piece of street of at most 100 m.

## Pilot (from December 2026)

**Pilot page: https://tanjilaafsarirubina.github.io/dhaka-comfort-routes/pilot/**

The pilot runs around BRAC University in Badda, for volunteers who have an invite code from the research team. Reports sent from the pilot page are real: they go to the team's pilot server, which stores only the street, what was ticked and the time rounded down to 15 minutes. Every Saturday it publishes the map with privacy noise and deletes the raw reports. Anyone can look at the published map; only volunteers with a code can send reports.

## Demo data

The street maps are real OpenStreetMap data from September 2026. The reports are **simulated** from map features, so the flagged streets do not describe how any real street feels.

In the demo (the main link above) the token issuer and the report server run inside the page, so nothing you enter is sent anywhere. Only your route preferences are saved, in your own browser.

## How it works

- **Anonymous but limited reports.** Tokens are signed with RSA blind signatures, at most ten per phone per day. The server can check a token but cannot tell which phone it came from.
- **A private map.** Once a week the server publishes noisy statistics for every street (differential privacy, ε = 3 per report) and deletes the raw reports. Reports on one street within the same half-hour count once.
- **Comfort-aware routing.** A penalty search over Dijkstra's algorithm avoids reported discomfort but never goes beyond the detour limit.
- **Walking rules.** Car-only roads are left out of routes. Where a divided road meets a street or path, a crossing to the other side is added; it counts a little extra for the wait in traffic (less at a mapped zebra crossing or signals), and foot over bridges are joined to the streets at both ends. Crossing among traffic counts as a little discomfort too, the detour limit includes the waits, and a route never crosses a road only to cross back. Places use the gates mapped on their outline (else where paths go in, else the streets along them, bigger streets and the address street first). These links are for routes only: reports still cover the same street pieces.

## Team

Sandip Kumar Paul and Tanjila Afsari Rubina, Department of Computer Science and Engineering, BRAC University, Dhaka.
Supervisor: Marshia Nujhat. Co-supervisor: Dr. Farida Chowdhury.

## Credits and licences

Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), available under the Open Database License (ODbL 1.0). The maps built into `index.html` and `pilot/index.html` are derived from it and are shared under the same licence. The map is drawn with [Leaflet](https://leafletjs.com/) (BSD-2-Clause).

## Copyright
© 2026 Sandip Kumar Paul and Tanjila Afsari Rubina. All rights reserved. The app's code and text may not be reused without our permission. Leaflet and the OpenStreetMap-derived map data keep their own licences.
