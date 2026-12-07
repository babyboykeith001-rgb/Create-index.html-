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
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>MADSKILL 4.2 // SEYMOUR SHADOWS OMNI</title>
<style>
:root{color-scheme:dark;--bg:#09090b;--panel:#121216;--line:#2d2d38;--gold:#ffb000;--bright:#ffd43b;--text:#f4f4f6;--muted:#9a9aa8;--green:#38d996}
*{box-sizing:border-box;font-family:"Courier New",monospace}
body{margin:0;padding:12px;background:var(--bg);color:var(--text)}
header{display:flex;align-items:center;gap:12px;margin-bottom:12px;padding:14px;border:1px solid var(--line);border-left:4px solid var(--gold);background:var(--panel)}
.sigil{width:54px;height:54px;border:0;border-radius:12px;background:var(--gold);color:#000;font-size:1.4rem;font-weight:bold;cursor:pointer}
h1{margin:0;font-size:1rem;color:var(--bright)}
.status{margin-top:4px;color:var(--muted);font-size:.78rem}
.gold{color:var(--gold);font-weight:bold}.green{color:var(--green);font-weight:bold}
nav{display:grid;grid-template-columns:repeat(4,1fr);gap:6px;margin-bottom:12px}
button,select,input,textarea{padding:9px 10px;border:1px solid var(--line);background:var(--bg);color:var(--text);font-size:.82rem}
.tab{cursor:pointer;font-weight:bold}.tab.active{border-color:var(--gold);background:#
