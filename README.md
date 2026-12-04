# 🚙 Mokka-e archive

A static archive of four years of data from my Vauxhall Mokka-e, owned from new from **21 Oct 2021** until it went back on **5 Nov 2025**.

**Live:** [mokka.bonxy.org](https://mokka.bonxy.org)

## What's on the page

- **Headline totals:** miles, charges, kWh, charging cost, efficiency and cost per mile
- **Month / Year view:** daily miles and every charge for a month, or a month-by-month summary for a year (arrows, arrow keys or swipe)
- **Charts:** miles and charging cost per month, efficiency over time, and efficiency against outside temperature
- **Cost by tariff:** cost per mile on each electricity tariff, from E.ON flat rate to Octopus Intelligent Go
- **Records:** longest day, biggest month, most and least efficient months, biggest and dearest charges
- **Photos:** gallery with a full-size viewer
- **Light / dark theme**

## The numbers

| | |
|---|---|
| Miles driven | ~52,800 |
| Charges logged | 800 |
| Energy charged | ~19,600 kWh |
| Charging cost | ~£2,270 |
| Average efficiency | 2.70 mi/kWh |
| Readings logged | 90,795 |

## Where the data came from

My own tracker polled the car's API every few minutes and logged odometer, battery %, charging status, outside temperature and the tariff rate. It ran as two apps over the years, merged here:

- `fillup.status`: 28 Mar 2022 to 3 Oct 2023
- `psa.status`: 3 Oct 2023 to 5 Nov 2025

Where both apps were running, the newer one is used from 3 Oct 2023 so readings aren't double-counted.

## How it's worked out

- **Battery:** 50 kWh. A charge's kWh is the battery % gained × 50.
- **Charges:** a rise in battery % counts as a charge if the car was plugged in or the rise was at least 5%. The charge goes on the day it was plugged in. Sessions the old app split into small chunks are joined back together.
- **Home charging cost:** each battery rise is priced at the tariff in force at the time, by time of day. Rates come from the Octopus API and bills:
  - Octopus Go: off-peak 00:30–04:30
  - Intelligent Go: overnight smart-charging slots at the off-peak rate
  - E.ON and Flexible: flat rate
- **Public charging:** uses the price logged at the time. Rapid charges with no price logged are estimated at **60p/kWh**.
- **21 Oct 2021 – 27 Mar 2022 (before tracking):** the 5,932 miles already on the clock are spread across those months using seasonal averages from later years. kWh comes from each month's average efficiency, priced at 20.21p/kWh. These months show as faded bars and are tagged *est.*

## Privacy

- No GPS or location data is included.
- Number plates are blurred in all photos.
- The source database dumps are **not** in this repo.

## Files

```
index.html                    the whole page: data, styles and scripts in one file
photos/mokka-NN.jpg           full-size photos (1600px)
photos/mokka-NN-thumb.jpg     gallery thumbnails (520px)
```

Plain HTML with [Chart.js 4.4.1](https://www.chartjs.org/) and W3.CSS from CDNs. No build step and no backend. Hosted on GitHub Pages.
