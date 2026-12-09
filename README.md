# MindTools

**Healthy Minds, Healthy Bodies, Healthy Communities**

MindTools is a free, patient-facing skills app for integrated behavioral health (IBH) and health psychology in primary care. Patients explore interactive worksheets, save their own cards, pick favorite tools, and schedule practice on a weekly calendar.

Content is adapted into plain language from the IHPTP Brief Health Psychology Treatment Tools.

## What's inside

40 interactive worksheets, each with a clinical diagram and a printable handout that fills in with the patient's answers:

| Tool | Topic | Tool | Topic |
|---|---|---|---|
| My Stress Map | Stress | The Pain Gate | Pain |
| Square Breathing (with a no-hold option) | Stress | Grounding 5-4-3-2-1 | Pain |
| Window of Tolerance | Stress | Better Sleep Plan | Sleep |
| Thinking Traps | Thinking | My Craving Plan (4 Ds) | Habits |
| Reverse the Cycle of Depression | Mood | My SMART Goal | Goals |
| Reverse the Cycle of Anxiety | Mood | Values Compass | Goals |
| Muscle Relaxation | Stress | Pain Pacing | Pain |
| Self-Compassion | Mood | Blood Pressure and Stress | Health |
| Fight, Flight, Freeze | Stress | Panic in the Body | Mood |
| Core Beliefs | Thinking | Wise Mind | Thinking |
| Ride the Emotion Wave | Thinking | Grief and Loss | Mood |
| Drop the Rope | Mindfulness | Headaches and Migraines | Pain |
| Diabetes: Sugar, Stress and Mood | Health | My Quit Plan | Habits |
| Problem-Solving | Goals | The Four Horsemen and Their Antidotes | Goals |
| Stress and Resilience | Stress | ACCEPTS: Get Through a Hard Moment | Thinking |
| Behavioral Chain Analysis | Thinking | Seven Attitudes of Mindfulness | Mindfulness |
| Acceptance and Persistence | Mindfulness | Pain, Thoughts and Feelings | Pain |
| How Sleep Works | Sleep | Healthy Plate and Heart-Healthy Eating | Health |
| Starting a Medicine for Mood | Health | Assertive Communication | Goals |
| GIVE and FAST | Goals | Building Strong Relationships | Goals |

Every worksheet follows the same five steps: **Learn → Notice → Reflect → Try → Make it mine**.

Tools are organized into **8 groups** that follow the IHPTP toolkit sections: Stress and Relaxation; Mood and Anxiety; Thoughts and Feelings; Mindfulness and Self-Compassion; Pain and Headaches; Sleep; Health and Habits; Goals and Relationships.

Other features:
- **First-open screen** explaining what MindTools is and is not (not a crisis service; adults 18+)
- **Safety prompts:** if a patient types words suggesting thoughts of suicide or self-harm, a caring message with 988 and 911 appears (checked on the device only)
- **Practice now:** jump straight to the exercise in any tool already completed
- **My plan:** focus areas, favorites, saved cards, today's list, and **My data** (backup, restore, erase)
- **My week:** add tools from the calendar itself (any day, any time of day, every day), tap a planned tool to start it, mark it done, or change it; a day-by-day list on phones; in-app reminders
- **Help now:** 911, 988, Crisis Text Line, and one-tap calming tools
- **Accessibility:** read-aloud, text-size button, large tap targets, light and dark mode
- **Works offline**, **installs as an icon**, and uses no outside services (fonts and icons are included)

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

## Clinical review

Content is a draft pending review by the IHPTP clinical team. Safety wording, cautions (for example, the breathing caution and the onboarding text) and medical notes on the handouts should be checked before wide use.

## Licenses

Icons: Lucide (ISC). Fonts: Atkinson Hyperlegible and Lexend (SIL Open Font License 1.1). Full texts are in the `licenses` folder.

## Important

MindTools teaches self-help skills. It is not a substitute for care from a clinician and is not a crisis service. In the US, call 911 for emergencies or call or text 988 for the Suicide & Crisis Lifeline.
