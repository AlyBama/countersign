# CounterSign

A two-way counter for Deaf customers and hearing staff, built on the [Sign-Speak API](https://docs.sign-speak.com/) for the **IRIS 5 Hackathon** (Sign-Speak, December 2026).

**Live app:** https://alybama.github.io/countersign/

## The problem

At a pharmacy, a clinic reception or a government window, a Deaf customer and a hearing member of staff usually end up writing on paper or typing into a phone that gets passed back and forth. The customer's own language, sign language, has no place in that conversation, and the staff member has no way to answer in it.

## What CounterSign does

One screen, two directions, one live Sign-Speak session:

| Direction | How |
| --- | --- |
| Customer signs → staff reads | The customer signs toward the camera. Sign-Speak's real-time recognition (`iris.5.glance`, continuous mode, sign-activity detection) turns it into text that grows on the screen as they sign. |
| Staff answers → customer sees it signed | The staff member types a short reply. The signing avatar in the same WebRTC session signs it back (`slg.render`). |
| Either side wants a voice | "Say it aloud" sends the recognised sentence to Sign-Speak text-to-speech, so the sentence can also be heard in the room. |
| Afterwards | The conversation can be downloaded as a transcript. |

Everything runs on the customer's device in the browser: no install, no app store, no account for the customer.

## How it is built

- One static page (`index.html`), vanilla JavaScript, no build step and no framework.
- One Sign-Speak real-time session with three modalities: `slr` (sign → text), `slg` (text → signing avatar video), `asr` (speech → text for spoken replies at the same counter).
- Sign-Speak models: `iris.5.glance` for recognition, `v2-subject-2` avatar for signing, `default-female` voice for speech.
- The browser holds a **publishable** Sign-Speak key, which is what publishable keys are for: it is capped with a credit budget, and it can only be used on the API's public endpoints. A production deployment would mint client secrets from a small server instead and keep a secret key there; the API's own documentation recommends that, and `server.js` in this repository is that variant.
- Hosted on GitHub Pages.

## Files

- `index.html` — the whole app.
- `server.js` — optional Node variant that keeps a secret key on the server and mints client secrets for the page (`/api/session`, `/api/speech`, `/api/clip`). Not used by the hosted demo.

## AI disclosure

This project was built by Ali Helmy, directing an AI assistant (Instinct) that wrote the code and the page under his supervision and tested the API with him. The recognition, the avatar and the voice are Sign-Speak's own models, called through their public API. No part of the demo pretends to be a human interpreter: the app is a bridge for short, transactional conversations, and it says so on the page.

## Limits, honestly

- Sign-Speak recognises **American Sign Language** and English only today, so this app serves ASL users and English-speaking staff.
- Recognition is good on short, everyday sentences signed toward the camera; it is not an interpreter for long or technical conversations, and it does not replace a qualified interpreter where one is required by law.
- The demo runs on a shared credit budget, so the session button may be rate-limited.
