# Kinda Sus: your phone catches the scam before you pay

**An Android app that spots a scam while it is happening, on the phone itself, and stops the payment before the money leaves.**

Track: FinTech and Commerce · iQOO Builders Cup 2026

---

## The problem

- Indians lost **₹22,845 crore** to cyber fraud in 2024, about three times the 2023 figure ([MHA in Parliament](https://scroll.in/latest/1084796/indians-lost-rs-22845-crore-to-cyber-fraud-in-2024-a-206-rise-from-previous-year-centre)).
- **₹1,935 crore** of that went to "digital arrest" scams alone ([MHA in Parliament](https://inc42.com/buzz/indians-lost-inr-1935-cr-to-digital-arrest-scams-in-2024-govt)).

In most of these scams nobody hacks anything. **The victim makes the payment themselves**, while someone pretending to be from the police, the bank, a courier or the electricity board coaches them on a call. The scammer tells them to stay on the line, install a "support" app, and not tell their family.

## Who has it

- Elderly parents
- First-time UPI users in small towns
- Anyone who panics when a "CBI officer" says their Aadhaar is linked to money laundering

## Why today's defences miss it

| Who | What they see | What they miss |
|---|---|---|
| Bank / UPI app | A normal payment, made by the real account holder with the right PIN | The call that is pushing the person to pay |
| Spam-call apps | Numbers already reported as spam | New numbers, WhatsApp video calls |
| Awareness campaigns | People in calm moments | People in panic, on a call, being told to ignore warnings |

**All the evidence of a scam exists in one place only: the victim's phone, at that moment.** Kinda Sus reads it there.

## What Kinda Sus does

Kinda Sus runs quietly in the background. It does not look at single transactions. It looks for the **situation** a scam creates:

| Signal | How the phone knows |
|---|---|
| On a call or WhatsApp video call with a number not in your contacts | Call state, call notifications |
| A UPI or banking app opens during or just after that call | Which app is on screen |
| A remote-access app (AnyDesk, TeamViewer, etc.) was just installed or opened | Installed apps, install time |
| A message mentions KYC, police, CBI, customs, a parcel, power disconnection or a refund | **On-device AI** reads SMS and WhatsApp notifications |
| A UPI PIN screen appears when you were told you would *receive* money | Text on the payment screen (never the PIN itself) |
| A large payment to someone you have never paid before | Your own payment history, kept on the phone |

Each signal adds to a risk score. Kinda Sus responds based on the score:

| Risk | What Kinda Sus does |
|---|---|
| **Low** | Nothing. No nagging during normal payments. |
| **Medium** | Shows a banner: *"Kinda sus. You're on a call with an unknown number. Real police and banks never ask you to pay on a call."* |
| **High** | **Freezes the payment screen for 15 seconds.** Reads a warning aloud in the user's language, or plays a short voice note recorded by their son or daughter (*"Maa, phone kaat do, yeh fraud hai"*). Shows buttons: *Cut the call* · *Call my family* · *Continue anyway* (unlocks after the countdown). |
| **Guardian mode** (opt-in, for elders) | A risky payment above a limit the family sets needs a family member to approve it on their own phone. |

If money has already gone, one tap starts a report to the **1930** cyber-fraud helpline. Reporting fast is the best chance of getting it back.

```mermaid
flowchart LR
    A[Unknown call / video call] --> R{Risk engine<br/>on the phone}
    B[UPI app opens] --> R
    C[Remote-access app installed] --> R
    D[Scam-like message<br/>on-device AI] --> R
    E[PIN screen to 'receive' money] --> R
    R -->|low| N[Do nothing]
    R -->|medium| W[Warning banner]
    R -->|high| P[15s pause + voice warning<br/>+ call family]
    P --> G[Guardian approval<br/>for big payments]
```

## What the phone does

| Capability | Use in Kinda Sus |
|---|---|
| **On-device AI** | A small text model on the phone flags scam messages in English, Hindi and Hinglish. Gemini Nano is used where the phone supports it. Messages never leave the phone. |
| **Voice** | Spoken warnings in the user's language. A family member's recorded voice note plays at the pause. |
| **Phone state and sensors** | Call state, the app on screen, newly installed apps and notifications together tell Kinda Sus what is happening right now. |

This only works on a phone. A bank server, a website or a smartwatch cannot see the call, the app and the message together.

## Privacy

- Everything is read and scored **on the phone**.
- No messages, contacts or call logs are uploaded.
- In guardian mode, the only thing sent is a short alert, for example: *"Maa is about to pay ₹48,000 to a new UPI ID while on a call with an unknown number. Approve?"*
- Kinda Sus never reads or stores the UPI PIN.

## Feasibility

**Stack:** Kotlin, Jetpack Compose, Android 10+. Uses only standard Android APIs and free tools:

- Notification listener: reads SMS and WhatsApp alerts
- Accessibility service: tells which app is on screen, reads the payment screen text, draws the pause overlay
- Phone-state listener: call status
- Package manager: newly installed remote-access apps
- MediaPipe / TensorFlow Lite text classifier, trained on public SMS-spam data plus Indian scam messages we collect and write
- Android text-to-speech for Hindi and other Indian languages
- Firebase Cloud Messaging for guardian alerts

**5-day build plan (Dec 16–20):**

| Day | Work |
|---|---|
| 1 | App skeleton, permission setup, call and notification listeners |
| 2 | Detect UPI apps and payment screens; risk engine |
| 3 | Train the scam-message model and add it to the app; Hindi voice warnings |
| 4 | Pause screen, guardian mode, family voice note |
| 5 | Test on real phones, tune false alarms, record the demo |

**Demo:** Two phones. Phone A plays a fake "CBI officer" on a WhatsApp video call and sends an "Aadhaar misuse" SMS. Phone B opens a UPI app to send ₹50,000. Kinda Sus freezes the screen, plays the family member's voice note, and the guardian's phone gets an approval request.

**How we'll measure it:** share of scripted scam flows caught, false alarms during a week of normal use (target: fewer than one a week), and seconds from the risky moment to the pause.

## Path to scale

- **First:** a free app that Gen Z kids set up on their parents' phones in two minutes.
- **Next:** banks and UPI apps can use the app's on-device risk signal to slow down a risky payment.
- **Best:** built into the phone's operating system. A phone maker like iQOO can read these signals at system level, with no extra permissions, and ship scam protection to every user out of the box.
