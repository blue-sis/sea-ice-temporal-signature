# Ice Season Explorer

Interactive map of how sea ice evolves through the ice season (1 September to 31 August) at each
5 km cell of the Canadian Arctic, from the Canadian Ice Service weekly regional charts,
2010-11 to 2025-26.

**Open it:** https://blue-sis.github.io/sea-ice-temporal-signature/

- Click a cell for its sea ice concentration (SIC), stage of development (SOD) and floe size (FLOE)
  through each season, the chart polygons behind them, and its freeze-up and break-up dates.
- Maps of freeze-up, break-up, open-water days and year-to-year consistency per season.
- How alike the ice season is from year to year (0-1; the mean over all pairs of seasons or over
  consecutive years, or any two seasons you pick), for the whole season, each part of the year (Oct-Dec,
  Jan-Mar, Apr-Jun, Jul-Sep) or each month (means only).
- Animation: SIC or the dominant SOD / FLOE class week by week or day by day, summed over the
  whole area or a box drawn on the map.
- Every term has an explanation (hover or tap); sources are in the References section of the page.

This repository holds only the built page (`index.html`) and its data files (`data/`). It runs in
any recent browser; nothing to install.

## Data sources
- Canadian Ice Service, "Canadian Ice Service Arctic regional sea ice charts in SIGRID-3 format,
  Version 2 (G02171)," National Snow and Ice Data Center, 2026, doi:10.7265/9nbn-6a46.
- Natural Earth, 1:10m land (public domain), https://www.naturalearthdata.com.
