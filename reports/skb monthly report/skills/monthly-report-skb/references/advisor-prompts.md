# Google Ads Advisor prompts

Replace bracketed dates with the requested reporting periods. Keep the SKB-only restriction.

## Performance analysis

> Give me a concise performance analysis for [current month] versus [previous month], including only campaigns with the word SKB in the campaign name. Cover spend, impressions, clicks, CPC, CTR, leads, CPL, campaign-level drivers, and a short recommendation. Do not include any non-SKB campaigns.

## Keyword analysis

> Give me a concise [current month] keyword analysis for campaigns whose name contains SKB. Structure it as: 1) Top SKB Keywords, 2) Search Intent & Competition, 3) Ad Engagement. Use the account data available to Ask Advisor. Keep the analysis brief enough for one presentation slide and do not include non-SKB campaigns.

## Age and gender

> Give me a concise age and gender performance analysis for [current month], including only campaigns whose name contains SKB. Use Google Ads demographic data, cover clicks and conversions by age and gender, identify the strongest segments, and provide one short recommendation. Keep it brief enough for one presentation slide and do not include non-SKB campaigns.

## Devices

> Give me a concise device performance analysis for [current month], including only campaigns whose name contains SKB. Use Google Ads device data, covering clicks, cost, conversions and efficiency across mobile phones, computers and tablets, with one recommendation. Keep it brief enough for one presentation slide and do not include non-SKB campaigns.

## Ad schedule

> Give me a concise ad schedule performance analysis for [current month], including only campaigns whose name contains SKB. Use day-of-week and hour-of-day data, identify the strongest and weakest times by clicks and conversions, and provide one recommendation. Keep it brief enough for one presentation slide and do not include non-SKB campaigns.

## Advisor output checks

- Confirm the prompt requests the intended reporting dates and SKB-only scope. Use the response directly; do not cross-check its metrics against tables or cards.
- Remove statements based on external web sources unless the user requests them.
- Replace vague superlatives with measured comparisons.
- Shorten prose without changing numbers or causal uncertainty.

## Matched locations

> Give me a concise matched-location analysis for [current month], only campaigns whose names contain SKB, including every in-scope campaign with Cost > 0 during the reporting period, regardless of current status. Use Matched locations at Regions level. Cover cost, conversions, grouped cost/conversion, non-converting spend and measured geographic opportunities. Use combined SKB Region data available to Advisor, not all-account or a single campaign as the combined total.

## Campaign scope for every prompt

Include every SKB campaign with Cost > 0 during the requested period, regardless of status, including paused, ended, removed or archived campaigns when historical data is available. Apply this to every analysis prompt and comparison period; never limit analysis to currently active campaigns.
