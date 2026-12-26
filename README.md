# Right Now

**How do you feel?** Pick one of eight answers and Right Now suggests a short guided exercise. Sessions range from 30 seconds to five minutes, with no sign-up or onboarding.

<img src="docs/screenshot.png" width="260" alt="Right Now home screen with eight choices, including anxious, overwhelmed, restless and tense">

## A minute inside the app

Choose **Overwhelmed** and the app suggests paced breathing. Pick one minute and follow the expanding and contracting circle. Other choices lead to exercises such as grounding or a quick muscle release.

I wanted the first screen to ask a question people could answer without knowing the names of any exercises. Each choice has a default exercise, and some let you narrow it down. For example, **Anxious** offers different paths for feeling panicky and getting caught in a thought loop.

## Designed for repeat use

- Install the web app on your home screen. It works offline after the first load.
- Preferences stay on the device. The app has no accounts, analytics or tracking.
- The interface uses Preact and Tailwind CSS. Vite builds the app and its service worker.

## Development

```bash
# Install dependencies
npm install

# Start dev server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```
