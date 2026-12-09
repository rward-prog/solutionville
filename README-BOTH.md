# Solutionville: two versions

Upload BOTH folders to your GitHub repo (rward-prog) next to each other so they sit side by side:

    solutionville/         Classic: matches the paper Academy activity (one budget, one plan, then Run the Year)
    solutionville-mayor/   Mayor mode: a running clock, taxes, roads and build times

The Mayor intro has a "Classic version" button that links to ../solutionville/ (so keep the folders side by side).
No hub entry has been added for either.

## Mayor mode in one minute
- Goal: coal at 5% or less of the town's power for a full 12 months, within 20 game years.
- Clock runs by month (about 5 real seconds per month at 1x). Pause / 1x / 2x / 4x buttons, Space pauses.
- Town fund starts at $12M. Property tax and beach fees bring money in; coal fuel and building cost money.
- Plants take months to build (geothermal 12, dam 8, wind 4, solar 1) and need a road (Road tool: tap a spot, it links to the nearest street, $0.25M per tile, 2 months).
- Homes near big plants (1 mile for geothermal, 0.5 mile for wind) get upset and some move away. A $0.5M community fund halves the range.
- Families ask for rooftop solar (sun bubbles). A rebate slider sets how many ask and what the town pays.
- Anger: small complaints level off; serious ones keep climbing until the mayor is fired.
- Weather is the same for every student: cloudy week, heat wave, calm spell, drought each year, plus a flood, storm or plant outage in later years.
- Leaderboard: fewest game months to win; ties go to lower peak anger. Path: leaderboards/SOLUTIONVILLE_MAYOR.
- Save codes start with SV2 (Mayor) or SV1 (Classic). They are not interchangeable.
- Difficulty (tested with a bot): a careful bot player wins in roughly 12 to 20 game years (about 12 to 20 real minutes at 1x, much less at 4x). A greedy 10% tax gets the mayor fired in about a year and a half. A wind-only plan never reaches the goal.

## Firebase
- Merge firebase-rules-both.json into your existing rules (do not replace them). It lets students add a time but not edit or delete one.
- Database URL assumed: https://psquare-5025d-default-rtdb.firebaseio.com (check it against another game; change FB_URL near the top of the UI section of index.html if different).
- Reset a board: Firebase console > Realtime Database > delete leaderboards/SOLUTIONVILLE or leaderboards/SOLUTIONVILLE_MAYOR.

## Teacher view
Add ?teacher=1 to either URL. Mayor mode adds "+$5M" and "Skip ahead 6 months" buttons (they mark the town as practice so it can't hit the leaderboard).

## Deploy (manual)
1. GitHub: Add file > Upload files, drag in solutionville-mayor/ (and solutionville/ if it is not already there). Commit.
2. Vercel redeploys on its own. Check /solutionville-mayor/ and /solutionville/.

## Before class
- Try it on an iPad: build, the Build button, Road tool, map layers, speed buttons, Money tab sliders, solar bubbles, Save code, Plan card.
- First visit on each device plays a tutorial students cannot skip. It remembers completion in the browser.
- Murphy photos load from murphy-photos.vercel.app; if blocked a drawn cartoon Murphy appears.
- Plant output, cost and space come from the Academy spreadsheet. Maps are traced from the Academy maps. Taxes, fees, build times, roads, anger, neighbors, jobs and CO2 are game estimates.
