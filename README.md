# Web Traffic Analytics Dashboard

Analysis of website traffic, engagement and registration funnel using a synthetic dataset of 900 sessions (1 Jan 2026 to 28 Aug 2026).

## Objective

Analyze traffic channels, bounce rates and user conversion funnels to find where the website loses visitors and how performance can be improved.

## Files

| File | Description |
|------|-------------|
| `Web_Traffic_Analytics_Dashboard.pdf` | 3-page dashboard (overview, cohort engagement, trends and findings) |
| `web_traffic_analytics_v2.csv` | Source dataset (900 sessions, 12 columns) |

## What I Did

1. Loaded and checked the dataset (no missing values, no duplicate sessions).
2. Calculated bounce rate, average session duration and pageviews per session for each cohort (device, campaign, landing page).
3. Compared registration performance by traffic source.
4. Identified the funnel drop-off points by landing page.
5. Built a visual dashboard summarizing the results.

## Key Results

- **Sessions:** 900 | **Bounce rate:** 4.9% | **Avg session duration:** 4m 03s | **Pages per session:** 3.45
- **Funnel:** 900 sessions, then 277 started registration (30.8%), then 166 registered (18.4%).
- **Biggest drop-off:** 69.2% of sessions never start registration. Among those who start, 59.9% finish.
- **Sources:** Instagram (23.7%) and Email (23.6%) have the highest registration rate. Google Organic is lowest (15.5%) even though it is the largest source (265 sessions).
- **Landing pages:** `/login` registers best (22.9%). `/` is weakest (13.0%). `/verify` has the highest bounce rate (7.9%).
- **Devices:** Mobile is 66% of traffic and registers at 17.5%, compared with 21.8% on desktop.

## Recommendations

- Add a clear registration call to action on the home page (`/`) and other high-traffic pages.
- Review the registration form (fewer fields, progress indicator) for sources and pages with weak completion.
- Test shifting effort toward the best-performing sources and campaigns, and measure whether the lead holds.
- Check the `/verify` landing page experience for speed and relevance.

## Notes and Limitations

- The dataset has no paid-ads channel. Social is treated as LinkedIn + Instagram.
- Bounce rate uses the dataset's `Bounced` flag. 166 sessions had a single pageview, but only 44 are flagged as bounces.
- Chi-square tests found no statistically significant registration differences by source (p = 0.33), landing page (p = 0.37) or campaign (p = 0.15). The differences are useful hints, not proof, because each group has only 46 to 265 sessions.

## Tools

Python, pandas, matplotlib, SciPy
