# Bestim

**The trusted record of your car.** An Egyptian app that keeps a car's service history in one place, in Arabic and English.

[App Store](https://apps.apple.com/eg/app/bestim/id6828957772) · [bestim-eg.com](https://bestim-eg.com) · [Bestim Connect](https://bestim-connect.com)

![Bestim home, voice logging, timeline and car passport screens](assets/hero.jpg)

## Product

**The problem.** Owners forget when they last changed the oil, receipts get lost, and a buyer has no way to trust a car's history.

**What it does.**
- Say what you did to the car, and Bestim writes the record. You check it before it is saved.
- Reminds you what is due, by date or distance.
- Tracks what the car costs.
- Shares the car's history with a buyer by link.

![Money, services, sharing and add-record screens](assets/more.jpg)

**Status.** On the App Store. Google Play and AppGallery are coming. Bestim Connect, for companies with many vehicles, is taking demo requests; its dashboard is not built yet.

## My role

Founder and developer: the mobile app and the websites.

## Engineering

```mermaid
flowchart LR
  A[Mobile app<br>Expo, React Native] --> Q[Offline queue]
  Q --> S[(Supabase<br>Postgres, Auth, Storage)]
  A -->|recording| F[Edge Function] --> M[Speech and language model]
  F --> A
  W[Websites<br>Next.js] --> S
```

**Voice logging in Arabic and English.** The recording goes to a server function that returns structured records. Nothing is saved until the owner confirms, and the model provider can be swapped without changing the app.

**Works offline.** Data is cached on the phone, new records wait in a queue, and a voice recording made with no signal is processed once the phone is back online.

**Private by default.** Every read and write goes through Postgres row-level security. Deleted cars and accounts can be restored for 30 days.

**Stack:** Expo · React Native · TypeScript · NativeWind · TanStack Query · Supabase · Gemini · Next.js · Sentry

---
The source code is private. Screenshots use demo data.
