# Keep Fit App - Build Plan

Single-file web app (index.html, inline CSS + JS, no frameworks, no backend, no internet, no image files). All data is saved in localStorage (key `keepfit.v1`). Target user: complete gym beginners, with a path to intermediate. Tone is friendly and simple; explanations use plain language.

Status legend: **[BUILT]** = already in index.html (v1/v2), keep working. **[V3]** = new or changed in "Version 3 changes" (section 8).

## 1. Onboarding profile [BUILT]
- On first launch, ask for gender (Male / Female / Other), age, and weight (kg, with an optional lb toggle). Goal (lose / gain / strength) is also chosen.
- Validate inputs and save. The profile is editable later.
- Use the profile to tailor suggestions (starting weights scaled by body weight and gender; beginners start light).

## 2. Training plan options [BUILT structure, V3 changes the content]
User picks:
- **Level:** Beginner or Intermediate
- **Weekly schedule:** Daily (7 days), 3-day split, or 4-day split

Pre-built plans for every combination (`SPLIT` + `TPL`):
- 3-day: Full Body A/B/A, then B/A/B the next week (Mon/Wed/Fri)
- 4-day: Upper A / Lower A / Upper B / Lower B (Mon, Tue, Thu, Fri)
- Daily: Mon Push, Tue Pull, Wed Legs, Thu Core, Fri Cardio, Sat Full Body A/B (alternating weeks), Sun Active Recovery

Each exercise has: name, target muscle, sets x rep range, "how to" tip, rest time. A plan preview is shown before committing.
- ~~Beginner plans use machines~~ **Superseded by V3**: both levels are free-weight-first; machines exist only as optional swaps (section 8.3).

## 3. Start a plan and daily workout logging [BUILT]
- "Start this plan" records the start date and chosen plan.
- Weekly calendar (Mon-Sun) marks each day: scheduled, rest, completed, missed, today.
- Workout screen lists exercises. Each set logs reps/value and weight (kg), prefilled from last session. Sets can be ticked done; exercises and the whole workout can be marked complete.
- Rest timer starts when a set is ticked.
- User can switch plans (with confirmation); old history is kept.

## 4. Continuous weekly tracking and goal check [BUILT]
- Weekly goal comes from the plan (3-day = 3 workouts). Progress bar and motivating message. End-of-week Achieved / Not achieved, streak of consecutive achieved weeks.
- History / Progress page: week-by-week results, per-exercise logs, chart of weight over time for a chosen exercise, progress ring, 8-week chart, calendar (replaced the heatmap in V3.1).
- Missed days detected automatically from the date.

## 5. UX and technical requirements [BUILT unless noted]
- Mobile-first, responsive. Bottom nav (5 tabs; see 8.2 for the V3 change). Large tap targets.
- Home dashboard: greeting, today's workout, weekly progress, streak.
- "Beginner Guide": gym etiquette, warm-up, choosing a weight, rest. V3 adds a deload/safety paragraph (8.3).
- Clean commented code; data (EX, TPL, SPLIT, GOALS) separate from UI code. Empty states, reset, starting mid-week.

## 6. Version 2 features already built [BUILT - must not regress]
- Goals `GOALS` (lose / gain / strength) with tips and `tplFor(level,key,goal)` adjusting templates; `restFor(id)` adjusts rest (strength +30 s, lose -15 s, min 30 s).
- Progression bump: when every set hits the top of the rep range, suggest +2.5 kg next time.
- Export / import JSON backup (with validation + confirm), reset modal requiring the word RESET, demo data (4 past weeks incl. one missed session), kg/lb unit toggle, progress ring, 8-week chart, calendar (replaced the heatmap in V3.1).

## 7. Build steps (original, done)
Data layer, onboarding/profile, plan selection, logging + rest timer, calendar/goal/streak, progress, guide + polish, seed data + testing.

---

# 8. Version 3 changes

Order of work for the build agent: 8.1 theme, 8.3 data (EX/TPL), 8.4 images, 8.2 Workouts page, 8.5 acceptance run. Do not rename existing exercise ids (logs are keyed by them); unknown ids found in logs/imports must render with the raw id as name, never crash.

## 8.1 Light / Dark / Auto theme

- New setting `S.settings.theme` in `'light' | 'dark' | 'auto'`. Default for brand-new users: `'auto'`.
- **Migration** (run once at load, and also on import of old backups): if `settings.theme` is missing, set `theme = settings.dark ? 'dark' : 'light'` (keeps existing users' choice), then `delete settings.dark`. Reset-data must keep `theme` (as it keeps `dark` today). Import default settings object becomes `{theme:'auto',unit:'kg'}`.
- `applyTheme()`: `dark = theme==='dark' || (theme==='auto' && matchMedia('(prefers-color-scheme: dark)').matches)`; toggles `body.dark` (existing CSS vars). Call it once at startup before first render (no flash) and inside `render()`.
- Auto must react live: register `matchMedia('(prefers-color-scheme: dark)').addEventListener('change', ...)` once at startup; handler re-applies only when `theme==='auto'`.
- **Profile page**: replace the single dark button with a 3-way segmented control "Light / Dark / Auto (follow device)", current choice highlighted, helper text showing what Auto currently resolves to ("Device is using dark").
- **Header**: add a slim sticky top bar on every page (including onboarding): app name "Keep Fit" left, quick theme button right (icon only, 44px tap target, aria-label). Icon shows the *action*: sun when currently effectively dark, moon when effectively light. Click sets `theme` explicitly to the opposite of the current *effective* theme (so from Auto it becomes an explicit Light or Dark), saves, re-renders; Profile selector updates to match. Header must not overlap the rest timer bar or bottom nav; add top padding to `#app`.

## 8.2 Workouts page (nav decision)

**Nav decision:** do NOT add a 6th tab (labels get cramped at 360px). **Replace the "Plan" tab with "Workouts"** (icon 📋). Justification: the old Plan tab only did plan selection + preview, which is a subset of the new page, so its content moves into a collapsible "Plan setup" panel at the top of Workouts. Tabs become Home, Workouts, Workout (today's logging), Progress, Profile. Rename route `plan` -> `workouts`; onboarding's "go to plan" lands here with the setup panel open.

Page layout (top to bottom):
1. **Plan banner**: active plan summary ("Beginner - 3-Day Split - Goal: Lose weight") with a button "Preview another plan". If no plan is started, the banner says "Pick a plan to preview" and the setup panel is open.
2. **Plan setup panel** (the old Plan-tab controls): level selector, split selector, goal selector, plan blurb, "Start this plan" (hidden while previewing the already active plan; shows confirmation if replacing). Changing level/split/goal here only changes `ui.sel` (preview) until Start is pressed. With no active plan, any level/split combo can be previewed. Goal for preview defaults to the profile goal.
3. **Session tabs**: horizontally scrollable chips, one per *distinct* session key used by the selected split, in schedule order. Labels: `tplFor(...).name` (d3: Full Body A, Full Body B; d4: Upper Body A, Lower Body A, Upper Body B, Lower Body B; daily: Push Day, Pull Day, Leg Day, Core Day, Cardio Day, Full Body A, Full Body B, Active Recovery). Under each label a small weekday line (see below). Default selected tab: today's session if the plan is active and today is a training day, otherwise the next scheduled session, otherwise the first.
4. **Weekday line** for the selected session: computed from `SPLIT[x].days`. For array entries (alternating weeks) show per week, e.g. d3 Full Body A: "Week 1: Mon, Fri - Week 2: Wed"; daily Saturday: "Sat (A on odd weeks, B on even weeks)". Non-alternating: "Mon" / "Tue, Fri". If the plan is active, mark the next occurrence date.
5. **Exercise cards** for the selected session, built from `tplFor(level,key,goal)` so goal adjustments (extra set, rep changes, cardio finisher) appear. Each card:
   - small SVG image (8.4), name, target muscle badge
   - "3 x 8-12" (cardio/mobility: "1 x 15-20 min"; plank: "3 x 20-30 sec"), "Rest 90 s" (via `restFor`, "no rest" for min kind), starting-weight hint if a profile exists (existing suggested-weight logic, "kg each hand" for dumbbell exercises, "per side" flagged)
   - "How to" numbered steps (collapsed by default; first card expanded), "Common mistakes" bullets
   - "Easier / machine alternative" line with a "Use this instead" toggle (see 8.3.4). Machine swaps are labelled "Machine option".
6. Footer note: deload tip (8.3.5).
A "Today" badge appears on the matching session. The Home page's "today's workout" card keeps working and may link to the right tab.

## 8.3 Exercise library and templates (free-weight first)

### 8.3.1 Data model (per exercise in `EX`; change the array to an object)
`EX[id] = {name, muscle, frac, load, kind, rest, tip, steps[], mistakes[], swap:{id,note}|null, img, main?:true, machine?:true}`
- `frac`: starting weight as a fraction of bodyweight (null = bodyweight/time, 0 = bodyweight with optional extra weight). `load`: `bb` total bar weight (incl. 20 kg bar), `db` per dumbbell, `bw`, `mach`, `none`. Existing weight-suggestion rounding/gender scaling is reused; first sessions are always light.
- `kind`: `reps` | `sec` | `min`. `rest` in seconds (0 for `min`). `main`: used by strength-goal rep rule. `machine`: swap-only, must never appear in `TPL`.
- Legacy ids kept (meaning may change): `calf` becomes single-leg dumbbell calf raise; `pushup` becomes "Push-Up" (incline = easier version); `treadmill`/`bike` renamed for outdoor use (ids unchanged).

### 8.3.2 Exercise library (all must have an image)
| id | Name | Muscle | frac | load | kind | rest | Tip |
|---|---|---|---|---|---|---|---|
| goblet | Goblet Squat | Quads & glutes | .15 | db(1) | reps | 90 | Hold one dumbbell at your chest, sit down between your knees, chest tall. The best way to learn the squat. |
| squat | Barbell Back Squat | Quads & glutes | .5 | bb | reps | 120 | Bar on upper back, brace your core, sit down between your hips. Set the safety bars at knee height or squat in a rack. |
| frontsquat | Front Squat | Quads & core | .35 | bb | reps | 120 | Bar rests on your front shoulders, elbows high. Upright torso. Drop the bar forward if you fail (no hands trap). |
| boxsquat | Box Squat | Quads & glutes | .4 | bb | reps | 120 | Sit back to a box at knee height, pause, stand. Great for learning depth and for a safe barbell squat. |
| lunge | Dumbbell Lunge | Legs & glutes | .1 | db | reps | 75 | Weight each hand. Step, drop the back knee toward the floor, push back up. Reps count per leg. |
| bss | Bulgarian Split Squat | Quads & glutes | .08 | db | reps | 75 | Rear foot on a bench, front foot far enough forward. Lower straight down. Per leg. |
| trapdl | Trap-Bar / Dumbbell Deadlift | Hamstrings, glutes, back | .4 | bb or db(2) | reps | 120 | Beginner-friendly hinge. Stand inside the bar (or hold dumbbells at your sides), push the floor away, stand tall. Total load shown. |
| deadlift | Conventional Deadlift | Back & hamstrings | .7 | bb | reps | 150 | Bar over mid-foot, flat back, push the floor away, lock hips and knees together. Never round your back. |
| rdl | Romanian Deadlift | Hamstrings & glutes | .5 | bb | reps | 105 | Soft knees, push hips back, bar slides down your thighs to mid-shin, flat back. |
| dbrdl | Dumbbell Romanian Deadlift | Hamstrings & glutes | .15 | db | reps | 90 | Same hip hinge with light dumbbells. Learn this before the barbell. |
| hipthrust | Hip Thrust | Glutes | .5 | bb (db to start) | reps | 90 | Upper back on a bench, drive hips up and squeeze glutes. Beginners start with one dumbbell on the hips. |
| glutebridge | Glute Bridge | Glutes | null | bw | reps | 60 | Lie on your back, knees bent, drive hips up, pause 1 second at the top. |
| calf | Single-Leg Dumbbell Calf Raise | Calves | .1 | db(1) | reps | 60 | Hold a wall for balance. Full stretch at the bottom, pause at the top. Per leg. |
| bench | Barbell Bench Press | Chest | .5 | bb | reps | 120 | Feet planted, shoulder blades squeezed, bar to mid-chest. Always use a spotter or safety arms. |
| dbbench | Dumbbell Bench Press | Chest | .2 | db | reps | 90 | Dumbbells over chest, lower until elbows are just below the bench, press up. Safer than the barbell for beginners (no spotter needed for light weights). |
| incdb | Incline Dumbbell Press | Upper chest | .15 | db | reps | 90 | Bench at 30 degrees, press up and slightly together. |
| dbpress | Dumbbell Shoulder Press | Shoulders | .1 | db | reps | 75 | Seated or standing, press overhead, ribs down, core tight. |
| ohp | Overhead Press | Shoulders | .3 | bb | reps | 105 | Squeeze glutes, press the bar straight up, head moves through at the top. |
| pushup | Push-Up | Chest & arms | null | bw | reps | 60 | Body in a straight line, chest to the floor. Hands on a bench to make it easier. |
| dips | Dips | Chest & triceps | 0 | bw | reps | 90 | Parallel bars, lean slightly forward, lower until upper arms are parallel to the floor. Weight = extra weight. |
| latraise | Lateral Raise | Side shoulders | .04 | db | reps | 60 | Soft elbows, raise to shoulder height, no swinging. |
| dbtri | Overhead Dumbbell Triceps Extension | Triceps | .08 | db(1) | reps | 60 | Hold one dumbbell with both hands overhead, lower behind your head, elbows pointing forward. |
| skull | Triceps Skull Crusher | Triceps | .2 | bb (EZ) | reps | 75 | Lower the bar toward your forehead, elbows pointing up. |
| row | Barbell Row | Back | .4 | bb | reps | 105 | Hinge at the hips, flat back, pull the bar to your lower ribs. |
| dbrow | One-Arm Dumbbell Row | Back | .2 | db(1) | reps | 75 | Hand and knee on a bench, pull the dumbbell to your hip, squeeze your shoulder blade. Reps per side. |
| pullup | Pull-Up (or Assisted) | Back & biceps | 0 | bw | reps | 105 | Pull your chest to the bar. Weight = extra weight. Use a band or the assist machine until you can do 5. |
| facepull | Band / Cable Face Pull | Rear shoulders | .15 | mach/band | reps | 60 | Pull toward your face, elbows high, pull the band apart. |
| dbrear | Rear-Delt Dumbbell Fly | Rear shoulders | .03 | db | reps | 60 | Hinge forward, raise arms out to the sides with soft elbows. |
| dbcurl | Dumbbell Curl | Biceps | .06 | db | reps | 60 | Elbows by your sides, curl up, lower slowly. |
| plank | Plank | Core | null | bw | sec | 45 | Forearms down, body in a straight line. Value logged = seconds. |
| deadbug | Dead Bug | Core | null | bw | reps | 45 | Lower opposite arm and leg slowly, lower back flat. |
| birddog | Bird Dog | Core & back | null | bw | reps | 45 | On hands and knees, reach opposite arm and leg out level. Per side. |
| crunch | Crunch | Abs | null | bw | reps | 45 | Small controlled lift of the shoulders. Do not pull on your neck. |
| hang | Hanging Knee Raise | Abs | null | bw | reps | 60 | Hang from a bar, raise knees to your chest slowly, no swinging. |
| treadmill | Brisk Walk / Easy Jog | Cardio | null | none | min | 0 | Outdoors or treadmill, a pace you can talk through. Value = minutes. |
| bike | Cycling (bike / stationary) | Cardio | null | none | min | 0 | Easy pace, light resistance. Value = minutes. |
| run | Run / Intervals | Cardio | null | none | min | 0 | Alternate 1 min fast / 2 min easy. Value = minutes. |
| stretch | Full-Body Stretch / Walk | Recovery | null | none | min | 0 | Gentle movement and stretching. Value = minutes. |
| **Machines (`machine:true`, swap-only, never in TPL):** | | | | | | | |
| legpress | Leg Press | Quads & glutes | .6 | mach | reps | 90 | Feet shoulder-width, push through heels, do not lock knees. |
| chestmach | Chest Press Machine | Chest | .3 | mach | reps | 75 | Handles at mid-chest, push forward, return slowly. |
| seatrow | Seated Row Machine | Back | .3 | mach | reps | 75 | Chest on the pad, pull handles to ribs. |
| shpmach | Shoulder Press Machine | Shoulders | .2 | mach | reps | 75 | Handles start at ear height, no arching. |
| legext | Leg Extension | Quads | .3 | mach | reps | 60 | Align knees with the pivot, lift smoothly. |
| legcurl | Leg Curl | Hamstrings | .25 | mach | reps | 60 | Curl heels to glutes, hips pressed down. |
| hamcurl | Seated Leg Curl | Hamstrings | .3 | mach | reps | 75 | Control the weight both ways. |
| latpd | Lat Pulldown | Back | .35 | mach | reps | 75 | Pull the bar to upper chest, elbows down, no swinging. |
| pushdown | Triceps Pushdown | Triceps | .2 | mach | reps | 60 | Elbows pinned to your sides, push down until straight. |

### 8.3.3 How-to, mistakes and swap text (shown on Workouts cards)
Steps are short imperative sentences; builder stores them as `steps[]`/`mistakes[]`. `swap` = easier or machine option.

| id | How-to steps | Common mistakes | Swap (id: note) |
|---|---|---|---|
| goblet | 1 Hold a dumbbell vertically at chest. 2 Feet shoulder-width, toes slightly out. 3 Sit down between your knees, elbows inside knees. 4 Stand by pushing the floor away. | Heels lifting; knees caving in; chest collapsing forward | legpress: machine for true first-timers |
| squat | 1 Bar on upper back (not neck), grip tight. 2 Unrack, two steps back, feet shoulder-width. 3 Breathe in, brace, sit down and back. 4 Drive up, keep chest tall. | Knees caving; heels up; rounding the lower back; no safety bars | goblet: lighter, safer; boxsquat: depth control |
| frontsquat | 1 Bar on front shoulders, elbows high. 2 Brace. 3 Sit straight down. 4 Stand without dropping elbows. | Elbows dropping; leaning forward | goblet: easier |
| boxsquat | 1 Box at knee height behind you. 2 Sit back until you touch it. 3 Pause, do not rock. 4 Stand up. | Dropping onto the box; rounding back | goblet: easier |
| lunge | 1 Dumbbells at sides. 2 Step forward (or back), torso tall. 3 Lower back knee near floor. 4 Push through front heel to stand. | Short steps; front knee past toes with heel up; wobbling sideways | legpress: machine |
| bss | 1 Rear foot on a bench. 2 Front foot 2 steps ahead. 3 Lower straight down. 4 Drive up through front heel. | Front foot too close; leaning forward | lunge: easier |
| trapdl | 1 Stand in the bar / dumbbells at sides, feet hip-width. 2 Hips back, grab handles, chest up. 3 Push the floor away. 4 Stand tall, squeeze glutes, lower under control. | Rounded back; jerking the weight; hips shooting up first | dbrdl: easier |
| deadlift | 1 Bar over mid-foot. 2 Hinge and grip just outside legs. 3 Chest up, back flat, brace. 4 Push floor away, bar stays touching legs. 5 Lock out, lower the same way. | Rounded back; bar drifting away; yanking | trapdl: easier on the back |
| rdl | 1 Stand holding the bar at the thighs. 2 Soft knees, push hips back. 3 Slide the bar to mid-shin. 4 Squeeze glutes to stand. | Rounding back; squatting it; bar away from legs | dbrdl: lighter; hamcurl: machine |
| dbrdl | 1 Dumbbells in front of thighs. 2 Hips back, soft knees. 3 Lower to mid-shin, flat back. 4 Stand tall. | Rounded back; bending knees too much | legcurl: machine |
| hipthrust | 1 Upper back on a bench, feet flat. 2 Weight on hips. 3 Drive hips up until body is straight. 4 Squeeze, lower slowly. | Overarching lower back; feet too far | glutebridge: easier |
| glutebridge | 1 Lie down, knees bent. 2 Press heels down. 3 Lift hips, squeeze 1 s. 4 Lower. | Pushing with the lower back | none |
| calf | 1 Hold wall, one foot raised. 2 Dumbbell in the other hand. 3 Rise on your toes. 4 Pause, lower fully. | Bouncing; short range | none |
| bench | 1 Lie with eyes under bar, feet flat. 2 Squeeze shoulder blades. 3 Unrack, lower to mid-chest. 4 Press up. | Bouncing bar; flared elbows; no spotter; butt lifting | dbbench: safer; chestmach: machine |
| dbbench | 1 Sit, dumbbells on thighs, lie back. 2 Press up over chest. 3 Lower slowly, elbows 45 degrees. 4 Press back up. | Elbows flared 90 degrees; uneven arms | chestmach: machine; pushup: no equipment |
| incdb | 1 Bench at 30 degrees. 2 Kick weights up. 3 Lower to upper chest. 4 Press up. | Bench too steep; arching | chestmach: machine |
| dbpress | 1 Dumbbells at shoulders, palms forward. 2 Brace. 3 Press up. 4 Lower to ears. | Arching back; pressing forward | shpmach: machine |
| ohp | 1 Bar at collarbone. 2 Glutes tight. 3 Press straight up. 4 Head through at top. | Leaning back; flaring ribs | dbpress: easier |
| pushup | 1 Hands under shoulders. 2 Body straight. 3 Lower chest to floor. 4 Push away. | Sagging hips; head dropping; half reps | Easier: hands on a bench; chestmach: machine |
| dips | 1 Support yourself on bars, arms straight. 2 Lean forward a bit. 3 Lower until upper arms are parallel. 4 Press up. | Shoulders rolling forward; dropping too low | pushup: easier; pushdown: machine |
| latraise | 1 Light dumbbells at sides. 2 Raise out to shoulder height. 3 Lower slowly. | Swinging; shrugging; too heavy | none |
| dbtri | 1 Hold one dumbbell overhead with both hands. 2 Bend elbows to lower behind head. 3 Extend. | Elbows flaring; arching back | pushdown: machine |
| skull | 1 Lie down, bar over chest. 2 Bend elbows, lower to forehead. 3 Extend. | Elbows drifting; too heavy | dbtri: easier; pushdown: machine |
| row | 1 Hinge to a flat back. 2 Pull bar to lower ribs. 3 Squeeze blades. 4 Lower under control. | Standing too upright; jerking; rounding | dbrow: easier on the back; seatrow: machine |
| dbrow | 1 Knee and hand on bench. 2 Dumbbell hangs straight down. 3 Pull to hip. 4 Lower fully. | Twisting torso; shrugging | seatrow: machine |
| pullup | 1 Hang with hands slightly wider than shoulders. 2 Pull shoulder blades down. 3 Chest to bar. 4 Lower slowly. | Kipping; half reps | latpd: lat pulldown, or use a band for assistance |
| facepull | 1 Anchor band at face height. 2 Pull to your face. 3 Elbows high, hands apart. 4 Return slowly. | Leaning back; low elbows | dbrear: free-weight |
| dbrear | 1 Hinge forward, flat back. 2 Raise arms out. 3 Squeeze blades. 4 Lower. | Swinging; shrugging | none |
| dbcurl | 1 Stand tall. 2 Curl up, elbows fixed. 3 Lower slowly. | Swinging; elbows forward | none |
| plank | 1 Forearms down. 2 Body straight. 3 Squeeze glutes and abs. 4 Breathe. | Sagging hips; hips high | Easier: knees down |
| deadbug | 1 On back, arms up, knees at 90. 2 Lower opposite arm and leg. 3 Return. | Back arching | none |
| birddog | 1 Hands and knees. 2 Reach opposite arm and leg. 3 Hold 2 s. 4 Return. | Hips rotating | none |
| crunch | 1 Knees bent. 2 Lift shoulders a few cm. 3 Lower slowly. | Pulling neck | none |
| hang | 1 Hang. 2 Raise knees to chest. 3 Lower slowly. | Swinging | crunch: easier |
| treadmill | 1 Warm up 3 min. 2 Steady pace. 3 Cool down. | Starting too fast | bike |
| bike | 1 Seat at hip height. 2 Easy pace. 3 Keep it steady. | Resistance too high | treadmill |
| run | 1 Warm up. 2 1 min fast, 2 min easy. 3 Repeat. | Sprinting too soon | bike |
| stretch | 1 Easy walk. 2 Gentle stretches 30 s each. | Forcing a stretch | none |
| machines | Short steps as in their tip. | - | - |

(Machines: steps = tip split into 3 sentences; mistakes = "Weight too heavy; jerking the weight". Swap field null. Machines show a "Machine option" label.)

### 8.3.4 Swap behaviour
- Workouts page: swap shown as text for every exercise with a `swap`.
- "Use this instead" toggle stores `S.settings.swaps[exId]=swapId` (empty = default). When set, the Workout (logging) screen and Workouts card use the swap exercise everywhere that exercise appears; logs are recorded under the effective id; toggle again to revert. Swap targets are not chained.
- `machine:true` exercises appear nowhere in `TPL`; check programmatically.

### 8.3.5 Safety and programming guidance (in Beginner Guide + Workouts footer)
- Learn the hinge and squat with light loads first (goblet squat, dumbbell RDL, trap-bar/dumbbell deadlift, dumbbell bench) before barbell variants. Barbell lifts are used in the intermediate plans only.
- Spotter for barbell bench and heavy overhead work; set safety bars/pins for squats and bench; never train to failure on bars without them.
- Sets/reps: compound lifts 6-12 reps beginner (double progression: add weight once top of range hit on every set), 5-10 intermediate; accessories 10-15; stop with 1-2 reps in reserve.
- Balanced volume: weekly push sets ~ pull sets; hamstring/glute volume >= quad volume.
- No heavy same-muscle work on consecutive days (see split schedules).
- Deload: every 5th-6th week, or after two weeks of stalled or declining reps, drop weights 10% or cut sets by half for one week. Sleep 7-9 h, rest days matter. Text-only (no automation).

### 8.3.6 Session templates (`TPL`)
Format: exercise id, sets x reps, rest in seconds (library rest). Reps in per-leg/per-arm/per-side where applicable. Session keys are shared across splits.

**BEGINNER**

| Key | Session | Exercises (sets x reps / rest) | Used by |
|---|---|---|---|
| fullA | Full Body A | goblet 3x8-12 /90; dbbench 3x8-12 /90; dbrow 3x8-12 /75; dbpress 2x10-12 /75; plank 3x20-30s /45 | d3, daily Sat |
| fullB | Full Body B | trapdl 3x6-8 /120; pushup 3x8-12 /60; pullup 3x4-8 /105 (assisted/band; swap latpd); lunge 2x8-10 /75; deadbug 3x8-10 /45 | d3, daily Sat |
| upper | Upper Body A | dbbench 3x8-12 /90; dbrow 3x8-12 /75; dbpress 2x10-12 /75; facepull 2x12-15 /60; dbcurl 2x10-12 /60; dbtri 2x10-12 /60 | d4 Mon |
| lower | Lower Body A | goblet 3x8-12 /90; dbrdl 3x8-12 /90; glutebridge 3x12-15 /60; calf 2x12-15 /60; plank 3x20-30s /45 | d4 Tue |
| upperB | Upper Body B | pushup 3x8-12 /60; pullup 3x4-8 /105; incdb 2x10-12 /90; dbrow 2x10-12 /75; latraise 2x12-15 /60; dbcurl 2x10-12 /60 | d4 Thu |
| lowerB | Lower Body B | trapdl 3x6-8 /120; lunge 3x8-10 /75; hipthrust 3x10-12 /90; calf 2x12-15 /60; deadbug 3x8-10 /45 | d4 Fri |
| push | Push Day | dbbench 3x8-12 /90; incdb 2x10-12 /90; dbpress 2x10-12 /75; latraise 2x12-15 /60; dbtri 2x10-12 /60 | daily Mon |
| pull | Pull Day | dbrow 3x8-12 /75; pullup 3x4-8 /105; facepull 3x12-15 /60; dbrear 2x12-15 /60; dbcurl 2x10-12 /60 | daily Tue |
| legs | Leg Day | goblet 3x8-12 /90; dbrdl 3x8-12 /90; lunge 2x8-10 /75; glutebridge 2x12-15 /60; calf 2x12-15 /60 | daily Wed |
| core | Core Day | plank 3x20-30s /45; deadbug 3x8-10 /45; birddog 2x8-10 /45; crunch 3x10-15 /45 | daily Thu |
| cardio | Cardio Day | treadmill 1x15-20 min; bike 1x10-15 min | daily Fri |
| recover | Active Recovery | stretch 1x15-30 min | daily Sun |

**INTERMEDIATE**

| Key | Session | Exercises (sets x reps / rest) | Used by |
|---|---|---|---|
| fullA | Full Body A | squat 4x6-8 /120; bench 4x6-8 /120; row 4x8-10 /105; ohp 3x8-10 /105; plank 3x45-60s /45 | d3, daily Sat |
| fullB | Full Body B | deadlift 3x5-6 /150; incdb 3x8-10 /90; pullup 4x6-8 /105; bss 3x8-10 /75; hang 3x10-12 /60 | d3, daily Sat |
| upper | Upper Body A | bench 4x6-8 /120; row 4x6-8 /105; ohp 3x8-10 /105; pullup 3x6-10 /105; dbcurl 3x10-12 /60; skull 3x10-12 /75 | d4 Mon |
| lower | Lower Body A | squat 4x6-8 /120; rdl 3x8-10 /105; bss 3x8-10 /75; calf 4x12-15 /60; plank 3x45-60s /45 | d4 Tue |
| upperB | Upper Body B | incdb 4x8-10 /90; pullup 4x6-10 /105; dips 3x8-12 /90; latraise 3x12-15 /60; facepull 3x12-15 /60; dbcurl 3x10-12 /60 | d4 Thu |
| lowerB | Lower Body B | deadlift 3x5-6 /150; frontsquat 3x6-8 /120; hipthrust 3x8-10 /90; calf 3x12-15 /60; hang 3x10-12 /60 | d4 Fri |
| push | Push Day | bench 4x6-8 /120; ohp 3x8-10 /105; incdb 3x8-12 /90; latraise 3x12-15 /60; skull 3x10-12 /75 | daily Mon |
| pull | Pull Day | row 4x6-8 /105; pullup 4x6-10 /105; dbrow 3x8-12 /75; facepull 3x12-15 /60; dbcurl 3x10-12 /60 | daily Tue |
| legs | Leg Day | squat 4x6-8 /120; rdl 3x8-10 /105; hipthrust 3x8-10 /90; lunge 3x10-12 /75; calf 3x12-15 /60 | daily Wed |
| core | Core Day | hang 4x10-12 /60; plank 3x45-60s /45; crunch 3x15-20 /45; deadbug 3x10-12 /45 | daily Thu |
| cardio | Cardio Day | run 1x20-30 min | daily Fri |
| recover | Active Recovery | stretch 1x20-30 min | daily Sun |

Tip for daily split Saturday (Full Body A/B): keep 1-2 reps in reserve since the week is already loaded; note shown on the Workouts page.

### 8.3.7 Split schedules (`SPLIT`, unchanged) and recovery check
| Split | Mon | Tue | Wed | Thu | Fri | Sat | Sun | Weekly goal |
|---|---|---|---|---|---|---|---|---|
| d3 | A (wk2 B) | rest | B (wk2 A) | rest | A (wk2 B) | rest | rest | 3 |
| d4 | upper | lower | rest | upperB | lowerB | rest | rest | 4 |
| daily | push | pull | legs | core | cardio | fullA/fullB alternate | recover | 7 |

Recovery check: d3 has rest days between sessions; d4 puts lower on Tue/Fri and upper on Mon/Thu (>= 48 h between same-region work); daily rotates regions, with only core (light) and cardio between legs (Wed) and Saturday full body, and a recovery Sunday.

### 8.3.8 Goal modifiers (`tplFor`, keep behaviour, with the V3 clarifications)
- **Strength:** exercises flagged `main` use heavier reps: intermediate `4-6` (deadlift `3-5`), beginner `8-10`, but never raise the reps of an exercise already at or below that range (e.g. trapdl stays 6-8). `restFor` +30 s. `main` = squat, frontsquat, boxsquat, goblet, bench, dbbench, ohp, deadlift, trapdl, rdl, row, hipthrust.
- **Gain:** intermediate only: +1 set on the first two exercises of each lifting session. Beginners unchanged.
- **Lose:** append a cardio finisher to lifting sessions (beginner treadmill 1x10-15 min, intermediate bike 1x10-15 min); `restFor` -15 s (min 30). Core/cardio/recovery sessions are never modified.

## 8.4 Exercise images (inline SVG)

- No external files. Every exercise (including machines) must render an image from data. A pose-building approach keeps the file small.
- **Renderer** `exImg(id)` returns `<svg viewBox="0 0 120 80" class="exsvg" role="img" aria-label="NAME start and end positions">`: two 60x80 panels side by side (left = start, right = end), a thin dashed divider and a small arrow between. Rendered at about 96x64 px on cards; full width (max 240 px) in the expanded how-to.
- **Colours only via CSS variables** so it works in light and dark: body/limbs `stroke:var(--text)`, weights/equipment `var(--pri)`, bench/floor/bar `var(--muted)`, panel background `var(--soft)`. Stroke width 3, `stroke-linecap:round`, `fill:none`. No hard-coded hex colours inside the SVG strings.
- **Pose block** (side-view stick figure, near-side limbs only): 14 numbers `[hx,hy, nx,ny, px,py, ex,ey, wx,wy, kx,ky, ax,ay]` = head centre, neck/shoulder, pelvis, elbow, wrist, knee, ankle, in a 60x80 panel; floor at y=72. Drawn as head circle r=5, line neck-pelvis, neck-elbow-wrist, pelvis-knee-ankle.
- **Props** (array after the pose): `['floor']`, `['bench',x1,y1,x2,y2]`, `['db',x,y]` (small filled rounded rect at wrist), `['bar',x,y]` (circle plate end-on), `['pbar',x,y]` (horizontal pull-up bar), `['box',x,y,w,h]`, `['band',x1,y1,x2,y2]`, `['wall',x]`.
- **Per-exercise data:** `IMG[id] = [ [pose, props], [pose, props] ]` (start, end). Reuse common base poses by name (`stand`, `squatBottom`, `hingeBottom`, `lieFlat`, `plankUp`, `plankDown`, `hang`, `bridgeUp`) and override only what differs, e.g. `IMG.goblet=[[P.stand,[['db',31,33]]],[P.squatBottom,[['db',34,40]]]]`. Illustrative coordinates (builder may tune to look right):
  - stand: `[30,12, 30,20, 30,44, 31,33, 31,45, 30,58, 30,72]`
  - goblet bottom: `[30,28, 30,36, 20,56, 33,48, 35,41, 38,58, 30,72]`
  - push-up start (arms straight): `[8,38, 14,40, 38,50, 14,52, 14,64, 48,58, 58,64]`; end (chest low): `[8,54, 14,56, 38,60, 24,60, 14,64, 48,63, 58,64]`
- Exercises that are mirrored by side (dbrow, lunge, bss, calf, birddog) draw one side only. Cardio: walking pose pair (legs apart / together), cycling pose pair, running pose pair; stretch: standing reach-up pair.
- **Fallback:** if `IMG[id]` is missing, `exImg` draws a generic dumbbell icon (two plates + bar, `var(--pri)`/`var(--text)`) in the same 120x80 box. A debug helper `missingImages()` (callable from console) returns ids with no `IMG` entry; it must return `[]`.
- Also use the small image in the Workout (logging) screen next to each exercise name (optional on Home).

## 8.5 Trainer review notes
The plan is deliberately free-weight-first: dumbbells and bodyweight teach balance, stability and range of motion, and cost almost nothing to load safely, so beginners start with goblet squat, dumbbell RDL, trap-bar/dumbbell deadlift and dumbbell bench/row/press, and graduate to barbell lifts only at intermediate level, with spotter/safety-bar rules. Every session pairs a squat/hinge or press/pull pattern, and weekly push and pull sets are balanced, with hamstring/glute work at least equal to quad work to protect knees and lower back. Heavy same-region days are never consecutive; 3-day full-body gives 48 h recovery, 4-day upper/lower trains each muscle twice a week (the best frequency for beginners and intermediates), and the daily split uses light core/cardio days between heavy leg days and a recovery Sunday. Rep ranges are 8-12 for learning (2-3 sets, low fatigue), 5-10 for intermediates, with double progression (+2.5 kg when top of range hit on every set) and a deload every 5th-6th week. Machines remain only as optional swaps for true first-timers, injuries or crowded gyms. Goals modify volume, rest and reps rather than the movement list, so form learning is identical for everyone.

## 8.6 Acceptance criteria (tester, in a browser)

Theme
1. Profile shows a 3-way Light / Dark / Auto control; each option changes the look immediately and highlights the current choice.
2. A header with a theme button is visible on every tab and during onboarding; clicking it flips between Light and Dark and stays in sync with Profile.
3. After reload, the chosen mode persists (check each of the three).
4. In Auto, changing the OS/browser colour scheme (or DevTools "Emulate prefers-color-scheme") switches the app live without reload; in Light/Dark it does not.
5. Old data with `settings.dark:true` (or false) loads as Dark (or Light), `dark` key is gone after save; importing an old backup does the same.
6. Header does not cover the rest timer or bottom nav; text and SVG images are readable in both themes.

Workouts page
7. Bottom nav shows Home, Workouts, Workout, Progress, Profile (no 6th tab); old Plan tab is gone and its controls are inside Workouts.
8. For each of the 6 combos (beginner/intermediate x d3/d4/daily), the session tabs match 8.3.6 (d3: 2 tabs; d4: 4 tabs; daily: 8 tabs) with correct exercise lists, sets x reps and rest.
9. Each tab shows its weekday(s) (alternating-week sessions show Week 1 / Week 2 days; daily Saturday shows alternation).
10. With no plan started, any level/split/goal can be previewed and nothing is saved until "Start this plan".
11. Switching goal (lose/gain/strength) changes the displayed sets/reps/rest/cardio finisher as in 8.3.8.
12. Each exercise card shows image, muscle, sets x reps, rest, how-to steps, common mistakes, and swap text where defined.
13. With a started plan, the Workouts tab opens on today's (or next) session and shows a "Today" badge.

Library and images
14. Every exercise id in `EX` (including machines) renders an SVG; `missingImages()` returns `[]`; images show start and end poses and are visible in light and dark.
15. Every exercise has non-empty steps (3+) and mistakes (1+).
16. Required free-weight exercises are all present and used in at least one template: barbell bench, dumbbell bench, incline dumbbell press, dumbbell shoulder press, overhead press, conventional deadlift, Romanian deadlift, trap-bar/dumbbell deadlift, barbell back squat, goblet squat, front squat (templates) and box squat (library/swap), barbell row, one-arm dumbbell row, pull-up (with lat pulldown swap), push-up, dips, lunges/split squat, hip thrust, lateral raise, face pull, curls, triceps work, plank/core, cardio.
17. No `machine:true` exercise appears in any `TPL` session; machines appear only as swap options.
18. Beginner sessions contain no barbell lifts except hip thrust started with a dumbbell; intermediate plans include barbell squat/bench/deadlift/row/OHP.
19. "Use this instead" swaps an exercise in both Workouts and the Workout logging screen, persists after reload, and can be reverted.

Regression (existing features)
20. Onboarding and profile edit still work, validation intact.
21. Starting a plan, weekly calendar states (scheduled/rest/completed/missed/today), switching plan with confirmation keeps history.
22. Logging: reps/weight prefill from last session; ticking a set starts the rest timer; exercise and whole-workout completion work; logs from before V3 (old exercise ids) still display.
23. Weekly goal progress bar, motivating message, Achieved/Not achieved, and streak work.
24. Export downloads JSON; import validates, previews and restores (including old-format backups); invalid files are rejected.
25. Reset requires typing RESET, clears data but keeps theme (and unit).
26. Demo data loads 4 past weeks with one missed session and the streak/ring/8-week chart/calendar reflect it.
27. kg/lb toggle converts displayed weights everywhere, including the new cards.
28. Goal tuning (lose/gain/strength) tips and plan effects work.
29. Progression bump suggests +2.5 kg after hitting the top of the rep range on all sets, and the new exercises (dumbbell, bodyweight) behave sensibly (no bump for bodyweight).
30. No console errors on any page in either theme at 360 px and 1024 px widths.

---

# 9. Version 3.1 changes [BUILT] - flexible weeks and calendar

## 9.1 Flexible training days (make-up sessions)
Problem: a session was tied to one weekday, so a missed Thursday could not be logged on Friday.
- The weekly goal is the number of scheduled sessions in the Mon-Sun week (3-day = 3, 4-day = 4, daily = 7). **A finished workout counts toward the week on any day**, scheduled or not. `weekInfo(ws).done` = number of done logs that week (only dates on/after the plan start).
- Day status (`weekInfo`): `done`, `today`, `planned`, `rest`, `missed` (scheduled past day with no done log), `madeup`. Done sessions on unscheduled days ("spare") cover the earliest missed scheduled days, which become `madeup` (not red).
- `weekRemaining(ws)` = scheduled sessions not yet done (a done log removes the matching session key, else the earliest slot).
- **Workout tab, scheduled day with an untouched log**: a "Need a different session on this day?" row of chips lists remaining sessions (label "Upper Body B · missed Thu"). Tapping calls `pickSession(date,key)`, which recreates the day's log for that session. It must refuse when the log is done or has any ticked set (never overwrite logged work).
- **Workout tab, rest day (today or past)**: shows a rest message plus the same chips ("Missed a session this week, or feeling strong? Do one today"), or "All of this week's sessions are done" if none remain. Future days stay preview-only. Days before the plan start say so.
- **Home**: on a rest day with missed sessions this week, a "Make up a missed session (N left this week)" button opens today.
- The Workout tab shows a one-line hint that only the number of sessions per week matters.
- Streak, ring, 8-week chart and weekly results all use the new `done` count.

## 9.2 Calendar on the Progress tab
- Replaces the old consistency heatmap. One row per week (Mon-Sun), oldest at top; toggle **Last 30 days** (5 weeks, default) / **Last 90 days** (13 weeks), state in `ui.calRange`.
- Each day cell shows the date (with month on the 1st) and the short session name (`short()`: "Upper Body A" -> "Upper A"). Colours: green = done (shows the session actually done), red = missed (shows the session that was due), light green with "↺" = missed day made up elsewhere, amber outline = today, faded = rest or before plan start. Tapping a day opens it in the Workout tab.
- A right-hand "Week" column shows `✓ n` (done sessions), `✗ n` (missed days) and `done/goal`. Made-up days must not be counted as an extra green.
- Legend under the calendar. Must stay legible at 375 px.

## 9.3 Acceptance checklist (V3.1)
31. 4-day plan, Thursday missed: on Friday the Workout tab offers "Upper Body B · missed Thu"; choosing it and finishing counts toward the week (3/4) and Thursday stays red.
32. Then on Saturday (rest day) the chips offer the remaining session; finishing it turns Thursday to "↺", the week shows 4/4 Achieved and the streak counts it.
33. `pickSession` does nothing once the day's log is done or has ticked sets.
34. Calendar shows the right session name, colour and ✓/✗ totals per week for 30 and 90 days; no double-counting of made-up days; readable at 375 px in light and dark.
35. Home shows the make-up button only on a rest day with missed sessions this week.
