# Gita & You

Gita & You is a Bhagavad Gita companion for iPhone. Each day you check in, read one verse, sit with a plain explanation, and pick one small thing to try. The practice takes about five minutes.

The app is on TestFlight now. An App Store launch is planned around February 2027.

Learn more at [sutra-app.com](https://sutra-app.com).

## Daily practice

1. **Check in.** Tap a feeling or write a short note about how the day is going.
2. **Read.** One cited verse, with the translation named, and a short plain-language explanation beside it. Verse text in the current build uses Swami Swarupananda's 1909 translation.
3. **Reflect.** One question. A note is optional.
4. **Try.** Choose one small action to carry into the day.

You can also ask the Guide about the verse you just read. The Guide is an AI study companion. It can be wrong, so you keep your own judgment.

When you want to read further, all 18 chapters are there to browse. You can keep notes and come back to saved passages.

The daily practice, the study library, and three Guide messages a day are free. Gita & You Plus is an optional subscription for more Guide use. The price is shown in the app before you buy.

## Screenshots

These are draft App Store screenshots for the 6.9-inch iPhone size. They were assembled from the current product design and copy.

### One verse for your day

Five quiet minutes with the Gita.

![Today's verse](screenshots/01-today-verse.png)

### Start with how you feel

Tap a feeling or write a line before you read.

![Check in](screenshots/02-check-in.png)

### Then read it plainly

What the verse says, and where it might touch your day.

![A plain take](screenshots/03-plain-take.png)

### Carry one small thing

Pick one small thing to do today.

![A small action](screenshots/04-small-action.png)

### Talk it through, gently

Ask about today's verse, at your own pace.

![Ask the Guide](screenshots/05-companion.png)

## How it was built

This public repo is a showcase for a [Grok for Builders](https://grok.com/builders) application. The app itself lives in a private repository.

Gita & You was built end to end with Grok Bot agents and Grok Build cloud agents:

- An engineering agent handles product and ops work, and dispatches cloud agents for pull requests, CI, EAS builds, and TestFlight.
- A designer agent prepares the screens and App Store art, including the drafts above.
- A chief of staff agent coordinates the work.

## Tech stack

- Expo and React Native, with Expo Router
- EAS for builds and TestFlight submission
- Supabase for the backend
- RevenueCat for in-app subscriptions
