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
| 7 | Experiences page with day-by-day itineraries; Wayanad beta trip first | In progress | `experiences.html#wayanad`. Day 5 written from the client's trip notes. **Days 1–4 still needed.** |
| 8 | Stories and history per place: link to land, food, how customs change village to village | Waiting on content | Removed invented place notes. Needs the client's stories for each place. |
| 9 | Notable people, e.g. Padma Shri Cheruvayal Raman | Waiting on content | Hosts shown by role only until they consent to be named. Raman removed until his involvement is confirmed. |

## New features

Built as a **working front-end prototype** on `club.html` ("Try the accounts"). Demo data lives in the browser's localStorage only. Nothing is sent anywhere.

| # | Feedback | Prototype behaviour |
|---|----------|---------------------|
| 10 | Stakeholders rate travellers | Host/stakeholder login lists their trip's travellers. Each rating is one 1–5 star score plus an optional note. (Rating criteria to be decided with the client.) A checkbox lets a coordinator enter a rating on a host's behalf, and it's logged as "via <coordinator>". |
| 11 | Traveller's Club for highly rated travellers | Admin "Club rules" sets the minimum average and number of ratings, and switches between **Automatic** and **Screened** admission. Screened mode puts eligible travellers in a review queue. |
| 12 | Exclusive invites (e.g. Jallikattu at Pongal) | Admin creates invites. Only members see them and can RSVP, with seat limits. |
| 13 | Separate logins: traveller, stakeholder, admin | Three role views. Sign-in is a demo account picker. |

To confirm: in the prototype, travellers see their club status and how many hosts have rated them, not their scores or notes.

### What going live needs
- A backend with real authentication and a database, for example Supabase or Firebase (both have auth, phone OTP and row-level access rules).
- Tables: `users` (role), `trips`, `trip_travellers`, `trip_hosts`, `ratings`, `club_members` (status, decided_by), `invites`, `rsvps`, `settings`.
- Access rules: hosts can rate only travellers on trips they hosted; travellers can't read ratings; only admins change club status and settings.
- Phone-number OTP or WhatsApp-link login for rural hosts, depending on the answer below.
- Email/WhatsApp notifications for new invites.

## Content rule
All site copy comes only from the client's material: the feedback notes, the brand doc (target audience, "Depth Over Display" USP) and the Day 5 beta-trip notes. Testimonials are quoted word for word from the trip diary.

The homepage keeps its original design. To shorten it, related sections are combined: The idea + Hands on + Our ethos + Who travels with us are tabs in one section; the departures board sits inside Signature journeys; the Day 5 walkthrough sits under the route map. Content:
- Departures board and journey cards: Wayanad (beta journey) and Jallikattu during Pongal (club invite).
- Route map: Bengaluru → Wayanad → Nagarhole → Mysuru → Bengaluru.
- Packages: Wayanad, Jallikattu (members only), Hands on. Prices and dates "on request".
- Guest book: eleven verbatim passages from the Day 5 diary. Passages that name people are left out until they consent.
- Passport section: hidden for now (code kept; remove `hidden` on `#passport` to restore).
- Arrivals walkthrough: Day 5 of the Wayanad journey.
- Hero: Night / Sunrise / Sunset toggle.

Not yet reviewed by the client (left as is on request): illustrations, including gallery captions and filter chips, and the section headings.

## Open points to confirm with the client
- [ ] Is "Bodhirasa" the final brand name?
- [ ] Should rated travellers join the club automatically, or be screened first? (The prototype supports both.)
- [ ] Will people book and pay online, or only send an enquiry? (The site currently uses enquiry only.)
- [ ] How will rural stakeholders submit ratings: their own login, a simple phone form, or a coordinator entering ratings for them? (The prototype supports self-entry and coordinator entry.)
- [ ] One page of her notes starts mid-sentence. Please ask her for the full page.
- [ ] Beta-trip photos, real itinerary details and price, people's names and consent.
- [ ] Days 1–4 of the Wayanad trip, consent to name hosts (Thomas, Ganeshan, Soumya).
