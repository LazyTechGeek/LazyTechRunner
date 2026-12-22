# Phone app guide

The phone app does two jobs. It is where you plan routes and look at your reports, and it can also guide a run by itself if you don't have a watch.

## Home

<img src="images/phone-home.png" alt="The phone app's home screen" width="270" align="right">

The home screen shows your last outing, a big **Start a run** button and four tiles: **Race**, **Routes**, **Heart rate** and **Reports**.
The cog at the top opens **Settings**. The bar at the bottom shows whether your watch is connected, with a **Sync** button.

## Starting a run

Tap **Start a run**, then choose what kind:

<img src="images/phone-run-menu.png" alt="Choosing a type of run" width="270">


| Choice | What it does |
|---|---|
| **Route** | Follow a route you planned, with spoken turn directions |
| **Distance** | Go a set distance, anywhere |
| **Time** | Go for a set time, anywhere |
| **Free run** | Just go. Stop when you like |
| **Treadmill** | Indoors, counted by steps, time or distance |
| **Programmes** | Run/walk interval plans, including a nine-week beginner plan |

You then see a **Ready** screen. It waits for a GPS fix, counts down, and says "Go".

<img src="images/phone-run-map.png" alt="A run in progress on the phone" width="270" align="right">

During a run the screen shows a live map with your time, distance and distance to go. Buttons on the map switch between flat and tilted views, and day and night colours. **Pause** and **Stop** are at the bottom.

It's called a run, but walking is fine. Afterwards the app labels each outing as a walk, jog, run or run/walk from your speed.

## Racing

**Race** works like Run, but you pick an opponent:

- **My best**: your own best time on that route, distance or time.
- **A pacer**: a virtual runner at a steady speed.
- **Just run it**: no opponent, to set your first record.

The voice tells you how far ahead or behind you are. Only a jog or a run can set a new best, so a stroll round your race route won't spoil your record.

## Planning a route

Open **Routes** and tap **+**.

1. The map opens where you are. Tap **Set start**, then tap the map.
2. Tap **Set end** and tap the map again. The route is drawn along roads and paths.
3. To steer it down a particular road, tap **Add via** and tap that road. Press and hold any pin to drag it.
4. **Loop back** adds the way home.
5. Switch **Snap to roads** off to draw straight lines, for parks and fields.
6. Tap a turn to check its wording, or to make the voice call it **Earlier** or **Later**.
7. Save it. It is sent to the watch automatically.

Open a saved route for more: **Edit**, **Duplicate**, **Duplicate reversed** (the same route the other way round), **Share** as a file, or **Save map for this route** so the watch has the map without signal.

You can also turn any finished outing into a route: open it in Reports and tap **Save as route**. Routes made this way follow exactly where you went and are never snapped to roads.

## Reports

<img src="images/phone-reports.png" alt="A weekly report" width="270" align="right">

**Reports** shows your outings by **Week** or **Month**, with totals for time, distance, steps and calories.

Tap an outing to see it on a map, with its pace. From there you can:

- **Correct the distance**, useful after a treadmill session.
- See **Turn timing**: how early or late each spoken turn was.
- **Delete** it. It is removed from the watch too.

### Weight and trends

The card at the top of Reports graphs your weight from the weigh-ins you enter in **Settings → Profile**.

- The line stays level between weigh-ins, with a dot for each one. A flat stretch with no dots means you didn't weigh in.
- Tap a dot, or slide your finger along the graph, to see that weigh-in. The big weight turns blue and shows its date. Tap anywhere else on the card to go back to today.
- Choose 7, 30, 60 or 90 days, or 1 year. It shows the change in pounds or kg and as a percentage.
- Set a **Goal** on your profile (lose weight, gain weight, build muscle, lose fat and keep muscle, or stay the same). The change shows green when it's going your way and amber when it isn't.
- Body fat is optional. If you enter a body fat % with a weigh-in, you can also graph body fat, lean mass and fat mass.
- **Copy prompt** copies your goal, weigh-ins and daily activity as text, ready to paste into any AI chat. **Edit prompt** changes the question it asks.

### AI integration (optional)

In **Settings → AI integration** you can add your own Claude or OpenAI API key. You then get an **AI summary** button on the Weight and trends card. The summary appears in the app, and **Read aloud** reads it out. Choose **Weekly report** for a personal-trainer style review of the last 7 days: activity, weight and, if you log it, food, with suggestions for next week. There's also a free **Local summary**, worked out on your phone with nothing sent anywhere.

- Your provider charges your own account a small amount for each summary.
- The key is stored encrypted on your phone only.
- Without a key, the app sends nothing anywhere, and Copy prompt still works.

## Food

The **Food** tile on the home screen is a food diary for calories, protein, carbs and fat. It's kept on your phone only.

- Tap **Add food**. There's no breakfast, lunch or dinner to pick: each item is logged with the time you ate it, and the day sorts itself into **morning**, **afternoon**, **evening** and **late**.
- **Eaten** at the top is "Now" unless you change it: tap **30 min ago**, **1 hr ago**, **2 hrs ago**, or **Change** for any day and time (handy if you scan a wrapper later).
- Ways to add:
  - **Scan barcode** looks the product up in [Open Food Facts](https://world.openfoodfacts.org), a free food database. Pick how many grams you had. Foods you've had before come up straight away.
  - **Take photo** or **Choose from gallery** (up to 3 photos, plus an optional note like "large portion") asks the AI to estimate what's on the plate. You can untick or change items before they're added. This needs your own AI key (see AI integration below), and photo estimates can be well off, so check them.
  - For a packet, photograph the **nutrition label**. The AI copies the label's figures exactly instead of guessing. Take the front and the label together and they count as one item. It's logged as the whole pack (use − and + for less or more) and saved to **My foods**.
  - **Type it in** from the label. It's remembered for next time.
- One tap adds an item. You then see what's been added, with **Undo**, and can add another or tap **Done**. Scanned foods show portions with − and +, and **Change grams** if you want exact weights.
- Photo results show the total calories first, with a likely range (for example "somewhere between 470 and 620"). Choose **Low**, **Middle** or **High** to decide which end to log; it remembers your choice. Packets in a photo use the calories printed on them, or the product's values from Open Food Facts, and are marked in green.
- The week overview shows how much of your week came from AI photo estimates, and the rough range that gives your weekly total.
- One photo can have several items in it, such as a few snacks laid out on a table. Each item the AI finds gets a numbered circle on the photo. Tap a circle, or untick it in the list, to leave out anything that isn't yours.
- Tap an item to change the amount or the time, or delete it.
- If a scanned product's numbers don't match the label (the food database is written by volunteers and can be out of date), tap **Edit** next to "Per 100 g", type the label's figures, or tap **Photo of label** and the AI reads them for you (it assumes the whole pack, so change the portion if you had less). Check them and tap **Save correct values**. That product then always uses your numbers.
- **My foods** (bottom of the Food page) lists every food you've scanned, photographed from the label or typed in. Tap one to fix its calories, protein, carbs, fat or usual portion, or delete it. Food you've already logged doesn't change.
- **See day and week overview** breaks the day down (where the calories came from, the time of day, the biggest items) and shows the week as a bar per day with your averages and when in the day most of your calories went in.
- **Food inspector** (top of the Food page) lets you check something before you eat it. Scan the barcode or take a photo to see its calories, protein, carbs and fat (plus sugar, salt and ingredients for scanned products), and what it would do to your day. Then tap **I'm having it** to add it, or **Not having it**. Nothing is saved unless you add it.
- A day counts as **logged** once it has food in at least two parts of the day. A day with nothing logged shows a **?** and counts as **unknown**, not zero, so a forgotten day can't make your week look better than it was. The week is judged on logged days only, and says "Not enough logged to tell" if fewer than about 4 in 7 are logged.
- Your calories work as a **weekly budget**: your daily figure × 7, starting on the day you choose (**Budget week starts on** in Settings → Profile, Monday by default). The **This week's budget** card shows what you've eaten, what's left and today's figure.
  - Eat over on some days and the rest of the week's daily figure drops to make up for it, but never below 1,000 a day. If that isn't enough, it tells you the week will end over, rather than telling you to starve.
  - Eat under and your daily figure stays the same. The spare builds up as a **Reserve**, ready for a meal out or a treat at the weekend.
  - A day you didn't log counts at your normal figure, not zero.
- Set your daily food targets in **Settings → Profile**. Add your sex, height, how active you are, your goal weight and how much you want to lose a week, and **Your calories** works out a daily figure for you (tap **Use … a day**). It's an estimate, so adjust it if your weight isn't moving after a few weeks.

## Settings

| Page | What's in it |
|---|---|
| **Profile** | Date of birth and weight (for calories), and the speeds that count as a jog and a run |
| **Your library** | Routes, programmes, records, pacers and heart rate zones |
| **Voice** | Voice on or off, milestones, turn announcements and the turn timing check |
| **Map and display** | Day, night or automatic map colours, miles or kilometres, and what the watch shows during a run |
| **Starting and recording** | Countdown length, GPS detail and step length |
| **Offline maps** | Map areas saved on the watch: add, re-download or remove |
| **Developer** | Simulation, for trying the app from the sofa |
| **Watch and sync** | Whether the watch is connected, and **Sync now** |
| **Help and about** | This guide, downloads and credits |
| **App updates** | Check for a new version, and update the watch too |

### Offline maps

Maps normally load over the internet as you go. An offline area stores the map on the watch, so it still shows when there's no signal.

Open **Offline maps** and add an area around where you are, or open a route and choose **Save map for this route**. Each area shows its size and when it was saved. The watch does the downloading, so do it on Wi-Fi with the watch on charge.

### Turn timing check

If spoken turns come too early or too late on a route, set **Turn timing check** to **Suggest**. After each outing the app measures every turn. Next time you edit the route it offers corrections, which you can apply to the watch, the phone or both. **Auto-fix** applies them for you.
