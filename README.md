# MadSkill

MadSkill is a responsive, browser-based skill-building dashboard. Open `index.html` in a modern browser or publish the repository root with GitHub Pages; there is no build step.

## Included features

- Create skills, filter by category, log practice, and track progress/streaks
- Seven-day practice chart, weekly goal, activity list, and unlockable achievements
- Editable local profile and a local community-board preview with likes and posts
- Dark/light themes, keyboard search (`Ctrl/⌘ K`), add skill (`N`), and focus mode (`Ctrl/⌘ Shift L`)
- Browser notification reminder (requires browser permission and the app to be open)
- JSON backup export and restore
- Responsive layout and browser local-storage persistence

## Important limits

This version is a static front-end. Profiles, posts, reminders, and practice data live only in the current browser and are not accounts or cross-device cloud sync. Community posts are not shared with other people. The AI-style insights and search are local app features; no AI service is connected. Real authentication, secure cloud sync, shared community, and hosted AI require a backend service and configuration. Do not put secret API keys in a public GitHub Pages app.

## Data

Use **Export backup** to save your data as JSON and **Import backup** to restore it. **Reset demo data** returns this browser to the starter state.
