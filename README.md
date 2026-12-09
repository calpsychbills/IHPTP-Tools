# MindTools

**Healthy Minds, Healthy Bodies, Healthy Communities**

MindTools is a free, patient-facing skills app for integrated behavioral health (IBH) and health psychology in primary care. Patients explore interactive worksheets, save their own cards, pick favorite tools, and schedule practice on a weekly calendar.

Content is adapted into plain language from the IHPTP Brief Health Psychology Treatment Tools.

## What's inside

| Worksheet | Topic | What the patient does |
|---|---|---|
| My Stress Map | Stress | Rates stress, spots signs in body, mind, feelings and actions, picks helpers |
| Square Breathing | Stress | Animated breathing square with before and after ratings |
| Thinking Traps | Thinking | Swipes trap cards, rewrites "should" as "could", checks a thought: true, kind, helpful? |
| The Pain Gate | Pain | Builds a live pain gate from openers and closers |
| Grounding 5-4-3-2-1 | Pain / stress | Guided senses exercise with before and after ratings |
| My SMART Goal | Goals | Builds a goal piece by piece with a confidence check |

Every worksheet follows the same five steps: **Learn → Notice → Reflect → Try → Make it mine**.

Other features:
- **My plan:** focus areas, "why it matters," favorites, saved cards, today's list
- **My week:** calendar with in-app reminders (morning, midday, evening, bedtime)
- **Help now:** 911, 988, Crisis Text Line, and quick calming tools
- **Read-aloud** on lessons and questions, large tap targets, light and dark mode
- **Works offline** and **installs as an icon** on phones and computers

## Privacy

There is no server and no login. Everything a patient enters stays in their own browser (localStorage) on their own device. Nothing is sent anywhere. Clearing browser data erases it.

## Put it on GitHub Pages (free)

1. Create a new public repository on GitHub, for example `mindtools`.
2. Upload every file in this folder, keeping the `icons` folder: **Add file → Upload files**, then drag them in.
3. Go to **Settings → Pages**. Under "Build and deployment," set **Source: Deploy from a branch**, **Branch: main**, folder **/ (root)**, then **Save**.
4. After a minute or two the app is live at `https://YOUR-USERNAME.github.io/mindtools/`.

## Install it as an icon

- **iPhone or iPad (Safari):** open the link → Share button → **Add to Home Screen**.
- **Android (Chrome):** open the link → menu (⋮) → **Install app** or **Add to Home screen**.
- **Windows or Mac (Chrome or Edge):** open the link → click the install icon in the address bar, or the **Install MindTools** button at the bottom of the page.

## Updating

Edit the files, upload them to the repository, and change `VERSION` at the top of `sw.js` (for example `mindtools-v2`) so installed copies pick up the new version.

## Adding a worksheet

Worksheets live in the `T` array in `index.html`. Each one is a list of steps using these building blocks:

- `learn`: heading, plain-language text, optional picture
- `sliders`: 0–10 ratings (can compare before and after)
- `pick`: tap-to-choose chips, in groups
- `reflect`: open questions with tap-in examples
- `custom`: an interactive tool (breathing square, pain gate, etc.)
- `mine`: the personal card, save, favorite, and add-to-my-week

## Important

MindTools teaches self-help skills. It is not a substitute for care from a clinician and is not a crisis service. In the US, call 911 for emergencies or call or text 988 for the Suicide & Crisis Lifeline.
