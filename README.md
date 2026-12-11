# UK hospital parking prices

An open dataset of visitor parking prices and free parking rules at UK hospitals. One row per hospital.

**Source: [visitinghospitals.com](https://visitinghospitals.com)**

This is an independent guide. It is not part of the NHS.

## What is in it

`uk-hospital-parking-prices.csv`

| Column | Meaning |
| --- | --- |
| `hospital` | Hospital name |
| `trust` | The NHS trust or health board that runs it |
| `town` | Town or city |
| `postcode` | Postcode |
| `price_1_hour_gbp` | Price in pounds for a stay of 1 hour |
| `price_2_hours_gbp` | Price in pounds for a stay of 2 hours |
| `price_4_hours_gbp` | Price in pounds for a stay of 4 hours |
| `price_24_hours_gbp` | Price in pounds for a stay of 24 hours |
| `free_parking_blue_badge` | Who qualifies for free parking as a Blue Badge holder, as the hospital says it |
| `free_parking_carers` | Free parking for carers, if the hospital says so |
| `free_parking_frequent_visitors` | Free or reduced parking for people who attend often, if the hospital says so |
| `source_url` | The hospital or trust page the prices come from |
| `last_checked` | The date we last confirmed the facts against their source (YYYY-MM-DD) |
| `page_url` | Our page for the hospital, with full details and how to claim free parking |

## How the prices are worked out

* Every value comes from the hospital's own published price list, which we check and date.
* A price for a stay of N hours is the price of the band on the hospital's list that covers N hours. For example, if the list says "Up to 2 hours: £3.00", a 1 hour stay is £3.00.
* **A cell is left blank when the hospital's list does not cover that stay, or we could not read it safely.** We never estimate or fill gaps.
* `0.00` means the hospital's list says parking is free for that stay.
* Prices can change without notice. The date in `last_checked` shows how fresh each row is. Always check the hospital's own page before you travel.
* Free parking columns are short summaries. Some rules have conditions, and the `page_url` page explains how to claim each one.

## Updates

The data is rechecked against its sources every month, and this file is refreshed after each run.

## Licence

[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You can copy, share, and use it for any purpose, including commercially, as long as you give credit.

## How to credit us

> Source: [visitinghospitals.com](https://visitinghospitals.com), UK hospital parking prices (CC BY 4.0).

A link back to <https://visitinghospitals.com> is all we ask.
