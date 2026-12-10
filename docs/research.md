# Research brief: Therapieplatz-Finder (working title "tplatz")

Status: research before building. Date: 2026-12-10.

## 1. Elona Health (who we would pitch to)

- Elona Health GmbH, Schirmerstraße 61, 40211 Düsseldorf (not Cologne). HRB 94043 Düsseldorf.
- Team page lists: Alexander Braden (co-founder), Magnus Schückes (MD), Johanna von Lobenstein (Chief Therapy Officer), Dr. Peter Neudeck (Chief Medical Officer), Leon Hillebrandt (CTO).
- Two DiGA (prescription apps, paid by statutory insurance):
  - **elona therapy**: accompanies ongoing outpatient therapy, therapists assign exercises. Therapists are paying-side users.
  - **elona explore**: CBT self-help for people waiting for a therapy spot. Prescribed by GPs, psychiatrists, therapists. 150+ contents, DE/EN/TR. 90 day unlock code. Their own pitch: "Erste Hilfe auf dem Weg zur Psychotherapie", "Warten war gestern", average wait "über 5 Monate".
- Certified ISO 13485, TÜV Süd. They are a medical device company, so anything inside their app is under MDR and DiGA rules.

**Strategic fit:** elona explore covers "what to do while waiting". Our tool covers "how to stop waiting". Same patient, same moment. Natural add-on or companion.

**Strategic risk:** Elona also sells to therapists (elona therapy). A tool that floods therapists with mass emails could hurt Elona's reputation with exactly those customers. Design must be "therapist friendly".

## 2. Elona design system (extracted from their live Webflow CSS)

| Token | Value | Use |
|---|---|---|
| Green (primary) | `#387d6a` | buttons, accents |
| Green dark | `#24736c` | hover |
| Green light | `#def6f0` / `#dff5f0` | soft backgrounds |
| Mint | `#90c4b9`, `#a9ded4` | illustrations, chips |
| Navy (text) | `#000033` | headings, body text |
| Slate blue | `#3e5589` | secondary |
| Light steel blue | `#cadcea` | borders, cards |
| Blue light | `#eef6fa` | section backgrounds |
| Cream | `#fcf6e8` | warm sections |
| Off-white | `#fffdfa` | page background |
| Pink light | `#ffeef3`, `#f4c1ce` | warm highlight |
| Orange | `#d67200` | warning / attention |

- Fonts: **Source Serif Pro** for headings, **Karla** (variable) for body/UI.
- Radius: mostly `0.5rem` (8px) for cards and inputs, `99rem` pill buttons, `1rem` large cards.
- Imagery: flat friendly illustrations of people, phone mockups.
- Tone: patients get **"du"**, professionals get **"Sie"**. Gender inclusive ("Patient:innen"). Short warm headlines.

## 3. Data sources

### therapie.de (Pro Psychotherapie e.V., München)
- Filters: location (PLZ/Ort), topic (Depression, Angst, ADHS, Trauma, Sucht ...), method (VT, Tiefenpsychologie, Psychoanalyse, Systemisch, EMDR ...), billing (GKV, PKV, Beihilfe, Kostenerstattung, Selbstzahler), target group (Erwachsene, Kinder/Jugendliche, Paar, Gruppe), gender, ~35 languages, **free spots / waiting time** (self-reported).
- Profiles show address and phone (tel: link). **Email addresses are not shown openly**: the site encrypts them against spam and uses a "schreiben" contact flow. So "scrape all emails" is not realistic from here.
- Includes Heilpraktiker and private-only practices, not just Kassen-therapists.
- AGB (Stand 12/2020) claim database rights and rights in every entry. No explicit anti-scraping clause found. robots.txt does not block profiles.
- Legal: German database maker right (§§ 87a, 87b UrhG) forbids extracting a substantial part of a database. Systematic full scraping and republishing = real legal risk. Best path: **ask them for a partnership / data license or deep links.**

### 116117 / KBV Arztsuche (kv.digital, KBV subsidiary)
- Official register of all Kassen-psychotherapists.
- Shows **telephone availability hours** ("telefonische Erreichbarkeit"). Every Kassen-therapist must be reachable 200 min/week (full license) in blocks of ≥ 25 min, reported to the KV. This is exactly the data for "call now, they are open".
- No official public API found. An unofficial reverse engineered endpoint is known in the open-data community (bund.dev); usage terms must be checked. Again: partnership is the clean route.

### Others
- Landespsychotherapeutenkammern (e.g. psych-info.de), Kassen search tools, practice websites.

## 4. Call vs. email: what the evidence says

- No study found that directly compares call vs. email success rates. Do not claim numbers we cannot back.
- Strong structural argument for calling: phone hours are a legal obligation for Kassen-therapists, the Sprechstunde is booked by phone, and BPtK and 116117 patient info tell patients to call during phone hours.
- A prospective study (Seitz et al.) found people made on average 9.3 calls (range 1 to 50) before getting a spot.
- FU Berlin research: people with lower socioeconomic status get rejected more often. A good, confident first contact script may help reduce that gap.
- In waiting time, symptoms got worse for about 23 % and did not change for 48 % (study, n=106). Supports Elona explore as bridge.

## 5. System levers most patients do not know

- **Terminservicestelle 116117**: must offer a Sprechstunde within 4 weeks (2 weeks if acute).
- **Psychotherapeutische Sprechstunde** first, then probatorische Sitzungen.
- **Kostenerstattung (§ 13 Abs. 3 SGB V)**: if no spot in reasonable time, a private therapist can be paid by the Kasse. Requires proof of unsuccessful attempts (a **contact log / "Absageliste"**), applied for before therapy starts. Kassen handle this strictly.
- **QUATEMAR**: Kassen program for people waiting > 4 weeks.

**Insight:** if our tool logs every email and call with date, therapist and outcome, it automatically creates the documentation needed for a Kostenerstattung application. That is a strong, unique feature.

## 6. Competitors

- **Tamly** (Ophelia e.V., partner of KV Baden-Württemberg): search, email templates, status tracking. User sends emails themselves. Only some Bundesländer.
- therapie.de, psych-info.de, 116117 app: directories, no outreach help.
- MatchYourTherapy (AT), aepsy (CH): matching platforms.
- Gap: nobody combines search + outreach + follow ups + call coaching + anxiety support + Kostenerstattung documentation.

## 7. Legal map (to be checked with a lawyer, not legal advice)

1. **Data source**: database right (§ 87b UrhG) and AGB of therapie.de. Prefer license, API, or linking.
2. **GDPR for therapists' data**: business contact data is personal data. Art. 6(1)(f) likely possible, Art. 14 info duties apply.
3. **GDPR for patients**: reason for seeking therapy = health data (Art. 9). Needs explicit consent, minimal storage, ideally local only on the device.
4. **Sending emails**: sending from our server "on behalf" of users makes us a processor of health data and a possible spam source. Sending via the user's own mail app (mailto / draft) is much simpler legally and more personal.
5. **MDR**: as soon as the tool suggests a therapy type or urgency based on symptoms, it may become a medical device (Rule 11). Keep it navigational, not diagnostic.
6. **Crisis**: must always show crisis numbers (Telefonseelsorge 0800 111 0 111 / 0800 111 0 222, 112, 116117) and not act as care.
7. **HWG / professional law**: no advertising for specific therapists, neutral ranking.
8. **DiGA integration**: changes to a listed DiGA must be reported to BfArM; DiGAV limits data use. A separate non-DiGA companion may be faster.
