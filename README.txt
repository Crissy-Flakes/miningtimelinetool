GLOBAL MINING LAND, 1985–2022 — standalone website
====================================================

OPEN IT
  Unzip the folder, then double-click index.html. It opens in your web browser.
  Nothing to install. Keep all the files together: the page reads its data from
  the data/ folder and its code from vendor/.
  (Works fully offline; the only things that need internet are the web fonts,
  and the page falls back to your system fonts without them.)

PUT IT ONLINE (optional, free, gives you a link to share)
  Netlify:      go to https://app.netlify.com/drop and drag the whole
                mining-timeline folder onto the page. Create a free account to
                keep the site.
  GitHub Pages: create a repository, upload the folder's contents
                (git or GitHub Desktop, since there are ~360 files),
                then Settings → Pages → Deploy from branch → main / root.
  Any other static web host works too: upload the folder as-is.

WHAT THE PAGE SHOWS
  World view: one circle per country at its centre. Circle area = the country's
    share of the world total for the chosen layer, measure and period.
  Measure toggle: mined area (km²) or number of mines (Xu polygons with
    disturbance / reclamation in the period; polygon counts for extent and Maus).
  Ranking beside the map: countries ranked by the measure per 1,000 km² of
    territory (territory = sum of Natural Earth state/province areas). Top 10
    first; "Show 50 more" repeats until all are listed; "Collapse all" returns to
    the top 10. A selected country is pinned at the top in a bordered box.
  Second ranking: the selected country's states, provinces or other subnational
    regions (Natural Earth 1:10m admin-1), with the same controls.
  Polygon outlines do not change over time: Xu et al. publish one fixed outer
    boundary (1985–2022 envelope) per mine; the yearly figures are areas inside it.

WHAT'S INSIDE
  index.html          the website
  data/data.js        world grid (0.5° cells), country totals, period series
  data/world.js       country outlines (Natural Earth via world-atlas)
  data/c/ISO.js       exact mining polygons and subnational regions per country (ISO3 code)
  data/r/*.js         exact polygons per state/province for China, Russia,
                      United States, Australia, Indonesia, Brazil and Canada
  vendor/             d3 7.9.0 and topojson-client 3.1.0, with their licences

DATA SOURCES AND LICENCES
  Xu, S. et al. (2026) Global surface mining and land reclamation of time series
    from 1985–2022. Earth System Science Data 18, 6293–6320.
    https://doi.org/10.5194/essd-18-6293-2026
    Dataset v3: https://zenodo.org/records/22922125 (CC BY 4.0)
  Maus, V. et al. (2020) A global-scale data set of mining areas.
    Scientific Data 7, 289. https://doi.org/10.1594/PANGAEA.910894 (CC BY-SA 4.0)
  Maus, V. et al. (2022) An update on global mining land use.
    Scientific Data 9, 433. https://doi.org/10.1594/PANGAEA.942325 (CC BY-SA 4.0)
  Natural Earth country and state/province boundaries (public domain).
  Because the Maus data are CC BY-SA, the derived data files in data/ are shared
  under CC BY-SA 4.0 as well; credit the authors above if you share the site.

HOW THE DATA WERE PREPARED
  See "About the data" and "Differences found between the datasets" at the
  bottom of the page. Polygon coordinates are the datasets' own, stored to
  0.00001° (about 1 m).
