census-data-outside-us tutorial data: saved International Data Base requests

Each file is the result of one request to the US Census Bureau's
International Data Base, made once with idbr 1.2 and saved so that the
tutorial renders without the web. The exact request for each is recorded,
commented, in the tutorial's setup chunk. Students make the live requests in
their own analysis.qmd. Both files are saved with xz compression.

world_lex.rds       get_idb(country = "all", variables = "e0", year = 2021):
                    life expectancy at birth in 2021. 16,865 rows: 227
                    countries and areas (226 with a value; the United States
                    has none) and 16,638 subnational areas, which have no
                    life expectancy.
fertility_data.rds  The same request shape for the total fertility rate,
                    "tfr", with geometry = TRUE: a simple features (sf)
                    object of 177 low-resolution country shapes, 12 of them
                    with no rate.
