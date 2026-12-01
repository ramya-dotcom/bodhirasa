# Client feedback: Bodhirasa website (from Tannishtha's notes)

Status of each point, and what still needs the client.

## Brand and messaging

| # | Feedback | Status | Where |
|---|----------|--------|-------|
| 1 | Immersive cultural travel, not sightseeing. Core line "Depth over display." | Done | Hero headline, loader, footer, Our idea section, page titles |
| 2 | Taglines in the hero | Done | `index.html` hero: "First of its kind. Hands on." + "Learn, watch and live the culture…" |
| 3 | Travellers take part, not watch: cooking, pottery, Kalari, archery, Theyyam and Jallikattu prep | Done | New **Hands on** section (`#handson`); quote "Travellers don't just watch. They take part." |
| 4 | "Our Ethos": small groups, locals as teachers, respect, guest comfort | Done | New **Our ethos** section (`#ethos`) |
| 5 | Speak to target audiences | Done | New **Who travels with us** section (`#audience`) with five audiences |
| 6 | Slow, sensory, earthy; stories and photos lead | In progress | Copy rewritten. Experiences page has photo slots marked "Photo to come". **Needs real beta-trip photos.** |

## Content

| # | Feedback | Status | Where |
|---|----------|--------|-------|
| 7 | Experiences page with day-by-day itineraries; Wayanad/Vadakara 4-day beta trip first | Draft | `experiences.html#wayanad-vadakara`. **Itinerary is drafted from public knowledge of the region; please check it against the real beta trip (timings, hosts, venues, price).** |
| 8 | Stories and history per place: link to land, food, how customs change village to village | Draft | `experiences.html#places` (Vadakara, Wayanad) and per-day "The story here / On the plate / Village to village" notes |
| 9 | Notable people, e.g. Padma Shri Cheruvayal Raman | Draft | `experiences.html#people`. Gurukkal and Theyyam family cards need names, photos and consent. Confirm Raman's involvement and get permission to feature him. |

## New features

Built as a **working front-end prototype** on `club.html` ("Try the accounts"). Demo data lives in the browser's localStorage only. Nothing is sent anywhere.

| # | Feedback | Prototype behaviour |
|---|----------|---------------------|
| 10 | Stakeholders rate travellers | Host/stakeholder login lists their trip's travellers. Each rating has three 1–5 questions (respect for customs, took part, kindness to hosts) plus an optional note. A checkbox lets a coordinator enter a rating on a host's behalf, and it's logged as "via <coordinator>". |
| 11 | Traveller's Club for highly rated travellers | Admin "Club rules" sets the minimum average and number of ratings, and switches between **Automatic** and **Screened** admission. Screened mode puts eligible travellers in a review queue. |
| 12 | Exclusive invites (e.g. Jallikattu at Pongal) | Admin creates invites. Only members see them and can RSVP, with seat limits. |
| 13 | Separate logins: traveller, stakeholder, admin | Three role views. Sign-in is a demo account picker. |

Design choice to confirm: travellers see their club status and how many hosts have rated them, **not** individual scores or notes, so hosts can rate honestly.

### What going live needs
- A backend with real authentication and a database, for example Supabase or Firebase (both have auth, phone OTP and row-level access rules).
- Tables: `users` (role), `trips`, `trip_travellers`, `trip_hosts`, `ratings`, `club_members` (status, decided_by), `invites`, `rsvps`, `settings`.
- Access rules: hosts can rate only travellers on trips they hosted; travellers can't read ratings; only admins change club status and settings.
- Phone-number OTP or WhatsApp-link login for rural hosts, depending on the answer below.
- Email/WhatsApp notifications for new invites.

## Open points to confirm with the client
- [ ] Is "Bodhirasa" the final brand name?
- [ ] Should rated travellers join the club automatically, or be screened first? (The prototype supports both.)
- [ ] Will people book and pay online, or only send an enquiry? (The site currently uses enquiry only.)
- [ ] How will rural stakeholders submit ratings: their own login, a simple phone form, or a coordinator entering ratings for them? (The prototype supports self-entry and coordinator entry.)
- [ ] One page of her notes starts mid-sentence. Please ask her for the full page.
- [ ] Beta-trip photos, real itinerary details and price, people's names and consent.
- [ ] Copy promises to check: "ten travellers at most", "private rooms with proper bathrooms", "coordinator on call", and the existing sample stats and prices.
