# Best Time to Post — US Audience

Lesson 2 in `learn-to-code`. A tiny tool that tells you the next best time to post a clip for viewers in the US — shown in WAT, so you never convert time zones by hand.

## How to use it

1. Open `index.html` in any browser — double-click it, no server or install needed.
2. Type your clip idea, e.g. `Grandma Peggy steals a scooter`.
3. Pick a channel.
4. Click **Find my posting time**.
5. Post inside the window it shows, or pick another time from the upcoming list.

## The windows

Your US audience is most online 11am–2pm and 5pm–9pm New York time. In WAT that is 5pm–8pm and 11pm–3am (in November, when New York is 6 hours behind Lagos; in summer it is 5 hours behind, and the tool works that out from the clocks, so it stays right all year).

## What I learned building it

- **HTML** is the structure: the input box, the channel dropdown, the button.
- **CSS** is the styling: fonts, spacing, colours, the grey result box.
- **JavaScript** is the behaviour:
  - `WINDOWS` — the two good windows, stored as minutes after midnight so times are easy to compare.
  - `clockReading(when, timeZone)` — asks the browser what the clock says in a time zone.
  - `minutesWatAheadOfNewYork(when)` — compares the Lagos and New York clocks, so daylight saving is handled for you.
  - `nextWindow(nowMinutes)` — finds the next window: later today, right now, or tomorrow morning.
  - `toWat(minutesNewYork, shift, dayOffset)` — turns a New York time into a WAT time, rolling past midnight when needed.
  - `dateParts(when, timeZone)` / `watDateObject(when, dayOffset)` — works out the Lagos date for a window from the New York calendar, so a late-night window gets the right day.
  - `upcomingWindows(when)` — the next few windows, so you can pick another time.
  - `findTime()` — reads the boxes, calls the functions above, and shows the result.
  - `escapeHtml(text)` — keeps typed text safe to show on the page.

## Tested

- A Node test ran the real page script with a fixed clock and checked 21 things, all passing: `nextWindow()` at 10:00am, 11:40am, 3:00pm, 6:20pm and 9:40pm New York time; the WAT conversion at 11:00am New York → 5:00pm WAT and the evening window rolling past midnight to 3:00am WAT; and the full page answer at 10:00am, 12:30pm, 6:30pm and 9:30pm New York time, including the right day name when a window crosses midnight.
- The page was opened in a browser and checked to render with the example result showing.

## Try changing it

- Change the windows in `WINDOWS` — times are minutes after midnight, so 10:30am is `10 * 60 + 30`.
- Add a third window, e.g. a late-night one, by adding another line to `WINDOWS`.
- Add a channel in the `<select>` in `index.html` and a matching name in `CHANNEL_NAMES`.
