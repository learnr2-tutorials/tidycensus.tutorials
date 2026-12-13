other-government-data tutorial data: saved downloads

Each file is the result of one request, made once and saved so that the
tutorial renders without the web. The exact request for each is recorded,
commented, in the tutorial's setup chunk. Students make the live requests in
their own analysis.qmd. All are saved with xz compression.

us_youth_sahie.rds    censusapi::getCensus() on the Small Area Health
                      Insurance Estimates API (timeseries/healthins/sahie):
                      percent uninsured (PCTUI_PT) among people under 19
                      (AGECAT = 4) in every US county, 2019, with NAME and
                      STABREV, as a tibble sorted by GEOID. 3,142 rows.
us_counties.rds       tigris::counties(cb = TRUE, resolution = "20m",
                      year = 2019), passed through
                      shift_geometry(position = "outside"). An sf object
                      with 3,220 rows, Puerto Rico included.
microsoft_lodes8.rds  lehdr::grab_lodes(): 2018 LODES origin-destination
                      data for Washington, aggregated to tracts,
                      state_part = "main", in lehdr's default version
                      (LODES8, 2020 tracts), filtered to the workplace tract
                      53033022803, which holds the Microsoft campus.
                      1,504 rows.
microsoft.rds         The same request with version = "LODES7" (2010
                      tracts). 1,269 rows. This is the one the map uses.
seattle_adults.rds    tidycensus::get_acs(): population age 18 and up
                      (S0101_C01_026) for every tract in King, Kitsap,
                      Pierce, and Snohomish counties, Washington, 2014-2018
                      5-year ACS, with geometry. An sf object, 776 rows.
