# Yojana Saathi

Find the government schemes you may qualify for, in your own language, by talking or typing.

Built for the IIT Bhubaneswar Ideathon and Prototyping round. Track: Web2, AI for Bharat.

## The problem

Many government schemes exist for farmers, students, elderly people and small shopkeepers. Many eligible people never use them because the information is hard to find, mostly in English, and the paperwork is confusing.

## What it does

- Works in English, Hindi and Odia.
- Asks 6 to 9 short questions (work, age, gender, family income, category, land, BPL card, house, daughter).
- Matches the answers against written eligibility rules for 16 schemes.
- Shows why each scheme matched, the documents to carry, and where to apply.
- Gives one combined document checklist (copy or download).
- Can read each question aloud and take spoken answers where the browser supports it.

Eligibility is decided by the written rules in the code, not by a language model.

## Extra features that need Claude

When the page is opened inside Claude (claude.ai) as an artifact, two more features appear:

- **Describe yourself:** type or speak a description and Claude fills in the answers it can.
- **Ask a question:** Claude answers questions using only the matched scheme data.

Outside Claude, for example on GitHub Pages, these two boxes are hidden and the rest of the app works as normal.

## Run it

It is a single file with no build step and no dependencies.

    open index.html

Or deploy on GitHub Pages: Settings, Pages, deploy from the `main` branch, root folder.

## Where the scheme data lives

All scheme rules, documents and translations are in the `S`, `D` and `W` objects near the top of the script in `index.html`.

Each scheme has a `v` flag:
- `v:1` means the rules were checked against official or government sources in December 2026 (Subhadra Yojana, Post Matric Scholarship, Madhu Babu Pension Yojana).
- `v:0` means the rules come from general scheme descriptions and must be confirmed with the office before anyone relies on them.

## Limits

- Prototype only. It does not submit applications and is not legal advice.
- Only 16 schemes are covered, and rules change.
- Scheme names are in English. Hindi and Odia text has not been reviewed by a native speaker.
- Nothing entered is stored. Text typed into the Claude-powered boxes is sent to Claude to be read and is not saved.

## Next steps

- Verify the remaining schemes against official sources.
- Add WhatsApp and phone-call access.
- Add more schemes, state by state.
- Pilot with a local help desk or NGO.

## Docs

- `docs/Yojana_Saathi_Pitch.pptx`: ideathon pitch deck
- `docs/Yojana_Saathi_Agent_Card.pptx`: one-page agent card

## Team

[Name, role], [Name, role], [Name, role], [Name, role]
