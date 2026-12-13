---
type: clip
date: 2026-12-13
source: https://x.com/eCom_Amin/status/2132150180514243058
author: eCom_Amin
title: Google Ads audit framework using Claude 4 steps
---

honestly feels illegal how fast claude audits a google ads account once you give it the right 4 exports

we spend over $100k a day for ecom brands with google ads and you can literally run our first 4 audit checks in 5 minutes

here's the exact setup and prompt

first make a claude project and upload 4 csv exports from the last 30 days:

- campaigns
- search terms
- shopping products
- conversion actions (goals > conversions > summary)

same date range on every file. clear all filters before you download, or paused campaigns that burned budget never show up

then give claude your shopify revenue, break-even roas and brand name. claude only reads. you make the calls

step 1: tracking

everything else reads off this. look at your conversion actions. if 2 purchase actions are set to primary, the same sale is being counted twice (usually the shopify google & youtube app plus an old tag)

and if add to cart is primary, google chases cart-adders instead of buyers

compare google's conversion value to shopify revenue. if google claims more than the whole store made, something's double-counting

fix: ONE purchase action as primary, everything else secondary

step 2: brand vs non-brand

when pmax shows a 3.5 roas, check how much came from people searching your brand name. if half is brand, your real prospecting roas is closer to 1.8

put brand in its own search campaign on manual cpc and exclude it from pmax and every other prospecting campaign. judge google on non-brand only

step 3: search terms

the most honest report in google ads and most owners never open it

pull every search with spend and 0 sales that was never going to buy (unrelated terms, "how to", research searches) and put them on a negative keyword list

keep the converting buying searches. those are the words your shopping titles should start with

step 4: products

a few products usually eat clicks for months with 0 sales

in standard shopping, subdivide by item ID so every product gets its own line and you can exclude the bleeders. give a product about 100 clicks from the right searches before you call it dead. if nobody bought after 100 good clicks, the issue is the page, offer or price

the starter prompt:

"you're auditing my ecom google ads account. read the files i uploaded and don't change anything

i'll give you my 30-day shopify revenue, break-even roas and brand name in this chat

1. tracking. list every conversion action and flag if more than one purchase action is primary, or if anything other than purchase is primary. compare total google conversion value to my store revenue

2. brand vs non-brand. tag every search term with my brand name, domain or misspelling. for each prospecting campaign, show roas with brand removed vs my break-even roas

3. search terms. list non-brand searches with spend and 0 sales that were never going to buy, total wasted spend, and a negative keyword for each

4. products. list products with 100+ clicks and 0 sales, with clicks and spend

only use numbers from my files and name the file for every finding. if something is missing, tell me which report to export. never guess

end with the 3 things to fix first, biggest money at the top"

fix order: tracking first, then stop the waste (negatives, dead products, brand exclusions), then structure and budgets

watch out for 2 claude mistakes: it invents numbers if you don't make it cite the file, and without your rules it parrots google's advice to raise budgets and move everything to pmax. always check its first answer confirms the date ranges match

run these 4 checks and you'll see where the money is actually going
