# Bangladesh — OpenStreetMap places and cities

The named places and the cities of **Bangladesh** (BD), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 86,832 places in 11 part(s) of this repository
- 6,588 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **71 cities**, **431 towns** and 6,086 smaller settlements, 6,588 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Al Towfiqi City | city | 24.1878 | 90.6436 |
| Al Towfiqi Family | city | 24.1745 | 90.6568 |
| আদমদিঘী | city | 24.8209 | 89.0430 |
| কক্সবাজার | city | 21.4420 | 91.9813 |
| কিশোরগঞ্জ | city | 24.4340 | 90.7857 |
| কুড়িগ্রাম | city | 25.8130 | 89.6431 |
| কুমিল্লা | city | 23.4610 | 91.1812 |
| কুষ্টিয়া | city | 23.8988 | 89.1295 |
| খাগড়াছড়ি | city | 23.1078 | 91.9890 |
| খুলনা | city | 22.8172 | 89.5638 |
| গাইবান্ধা | city | 25.3313 | 89.5480 |
| গাজীপুর | city | 23.9997 | 90.4184 |
| গোপালগঞ্জ | city | 23.0050 | 89.8303 |
| চট্টগ্রাম | city | 22.3338 | 91.8344 |
| চাঁদপুর | city | 23.2260 | 90.6550 |
| চাঁপাইনবাবগঞ্জ | city | 24.5954 | 88.2708 |
| চুয়াডাঙ্গা | city | 23.6437 | 88.8465 |
| জয়পুরহাট | city | 25.1038 | 89.0229 |
| জামালপুর | city | 24.9256 | 89.9437 |
| ঝালকাঠী | city | 22.6426 | 90.1990 |
| ঝিনাইদহ | city | 23.5447 | 89.1732 |
| টাঙ্গাইল | city | 24.2508 | 89.9151 |
| ঠাকুরগাঁও | city | 26.0326 | 88.4628 |
| ঢাকা | city | 23.7644 | 90.3890 |
| দিনাজপুর | city | 25.6261 | 88.6346 |
| নওগাঁ | city | 24.8073 | 88.9445 |
| নরসিংদী | city | 23.9197 | 90.7153 |
| নাটোর | city | 24.4132 | 88.9867 |
| নারায়ণগঞ্জ | city | 23.6237 | 90.4988 |
| নীলফামারী | city | 25.9339 | 88.8535 |
| নেত্রকোনা | city | 24.8846 | 90.7328 |
| নোয়াখালী | city | 22.8642 | 91.1001 |
| নড়াইল | city | 23.1750 | 89.5050 |
| পঞ্চগড় | city | 26.3319 | 88.5559 |
| পটুয়াখালী | city | 22.3590 | 90.3311 |
| পাংশা | city | 23.7874 | 89.4166 |
| পাবনা | city | 24.0068 | 89.2448 |
| পিরোজপুর | city | 22.5786 | 89.9692 |
| ফরিদপুর | city | 23.6040 | 89.8415 |
| ফেনী | city | 23.0068 | 91.3965 |
| বগুড়া | city | 24.8501 | 89.3728 |
| বরগুনা | city | 22.1591 | 90.1178 |
| বরিশাল | city | 22.7048 | 90.3707 |
| বাগেরহাট | city | 22.6555 | 89.7942 |
| বান্দরবান | city | 22.1973 | 92.2218 |
| বিশনন্দী | city | 23.7738 | 90.7215 |
| বেতকান্দি | city | 24.3239 | 89.6070 |
| বোদা | city | 26.2007 | 88.5559 |
| ব্রাহ্মণবাড়িয়া | city | 23.9691 | 91.1105 |
| ভোলা | city | 22.6891 | 90.6406 |
| ময়মনসিংহ | city | 24.7482 | 90.4099 |
| মাগুরা | city | 23.4881 | 89.4202 |
| মাদারীপুর | city | 23.1675 | 90.2047 |
| মানিকগঞ্জ | city | 23.8696 | 89.9995 |
| মুন্সিগঞ্জ | city | 23.5484 | 90.5350 |
| মৌলভীবাজার | city | 24.4881 | 91.7630 |
| যশোর | city | 23.1665 | 89.2094 |
| রংপুর | city | 25.7570 | 89.2415 |
| রাঙ্গামাটি | city | 22.6509 | 92.1814 |
| রাজবাড়ী | city | 23.7539 | 89.6478 |

The other 442 towns are in the same files, in name order within their part.

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
