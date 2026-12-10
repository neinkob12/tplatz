# Product decisions (from Q&A, 2026-12-10)

Name: **Therapie-Finder** (own name, Elona visual style, not presented as an Elona product).

## Goal and audience
- Demo first, structured to become a real product. First real users: patients in **Cologne**.
- Mobile web app (PWA). Languages: DE + EN + TR. Tone: "du", warm.
- Users: adults, parents searching for kids/teens, relatives helping someone.

## Data
- Therapists: Kassen (GKV), private practices, clinics/Ambulanzen. (No Heilpraktiker.)
- Sources: official register via 116117 / KV Nordrhein. Live lookup per user search for the demo, plus a freedom of information request (IFG, e.g. FragDenStaat) to KBV / KV Nordrhein for a clean dataset.
- 116117 phone hours drive the "callable now" feature.
- Emails: collected from practice websites (Impressum).
- Anonymous crowd reports (wrong number, no spots, response). Therapist profile claiming in a later phase.
- No partnership requests to therapie.de etc. for now.

## Outreach
- Email sending: both via user's own mail app (mailto) and via connected Gmail/Outlook.
- Daily cap on new contacts. One follow-up after 7 days.
- Email content: name + contact, insurance type, optional short reason, availability.
- Calling from day one, in parallel to emails.
- Call anxiety help: script with blanks, practice mode, breathing/grounding, step ladder. Voicemail script.

## Onboarding and safety
- Therapy type: explain methods, user chooses, default "weiß nicht". No symptom-based recommendation (stay outside MDR).
- Crisis: always-visible help button, check-in question at start, explain Akutbehandlung / 116117 timelines.
- System help: 116117 Terminservice, Kostenerstattung guide + auto contact log, Ambulanzen / Unikliniken, elona explore as bridge.
- Optional account (EU hosting, encrypted); works without account on device.

## Search
- Distance: travel time or km, user picks mode (transit, bike, car).
- Filters: online therapy, therapist gender, language, accessibility.
- Ranking: chance of getting a spot.

## Elona horizon
- Free companion app, separate from the DiGA (no BfArM process).
- Business: free for patients always; anonymous data insights (wait times, response rates).
- Legal operator: open, needs advice (see research.md section 7).

## Next step
- Clickable design exploration: several design variants per screen, commentable, before building.
- Core screens: onboarding + search + list, email composer + follow-ups, call mode + anxiety help, tracker + Kostenerstattung PDF.

Design canvas (private until shared): https://claude.ai/artifact/UJw7MKBacb8CoQe1MuAdBR

## Design feedback (round 1, screen 1A)
- 1A (step by step, off-white background, green pill buttons) is the preferred look for colours and buttons.
- Language is the first onboarding step (DE / EN / TR); the whole flow follows that choice.
- Distance: km is the first and default option (5 km), then transit, bike, car.
- Video therapy is opt-in, not pre-selected.
- Crisis step: the question itself is the heading ("dir selbst oder anderen"), hotline number shown directly under "Ja, oder ich bin unsicher", wording "Egal wann".
- No privacy reassurance line on the location step.
