# Oman — OpenStreetMap places and cities

The named places and the cities of **Oman** (OM), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 37,293 places in 4 part(s) of this repository
- 3,924 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- 355 transport stops and 5 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **33 cities**, **78 towns** and 3,813 smaller settlements, 3,924 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| إبراء | city | 22.7082 | 58.5410 |
| البريمي | city | 24.2592 | 55.7838 |
| الخابورة | city | 23.9709 | 57.0911 |
| الدقم | city | 19.6230 | 57.6340 |
| الرستاق | city | 23.3886 | 57.4264 |
| السويق | city | 23.8244 | 57.4238 |
| السيب | city | 23.6548 | 58.2058 |
| العامرات | city | 23.5189 | 58.5051 |
| العين | city | 24.2249 | 55.7452 |
| الكامل و الوافي | city | 22.1807 | 59.2244 |
| المدام | city | 24.9120 | 55.7763 |
| المنترب | city | 22.4339 | 58.8006 |
| بركاء | city | 23.6666 | 57.8821 |
| بهلاء | city | 22.9985 | 57.3168 |
| بوشر | city | 23.5694 | 58.4073 |
| جعلان بني بو حسن | city | 22.0893 | 59.2927 |
| جعلان بني بو علي | city | 22.0255 | 59.3409 |
| حتا | city | 24.8013 | 56.1297 |
| خصب | city | 26.1841 | 56.2470 |
| دبا الحصن | city | 25.6177 | 56.2689 |
| دبا الفجيرة | city | 25.5993 | 56.2843 |
| سمائل | city | 23.2960 | 57.9569 |
| شناص | city | 24.7426 | 56.4633 |
| صحار | city | 24.3420 | 56.7298 |
| صحم | city | 24.1425 | 56.8758 |
| صلالة | city | 17.0175 | 54.1011 |
| صور | city | 22.5693 | 59.5296 |
| عبري | city | 23.2162 | 56.5153 |
| قريات | city | 23.2650 | 58.9186 |
| مربح | city | 25.2761 | 56.3606 |
| مسقط | city | 23.6124 | 58.5938 |
| مطرح | city | 23.6234 | 58.5589 |
| نزوى | city | 22.9324 | 57.5311 |
| Al Bidi | town | 25.6732 | 56.2198 |
| Al Subaygha | town | 24.8772 | 55.9893 |
| As Sumayni | town | 24.6699 | 55.9254 |
| Dar al Qil | town | 23.1110 | 57.3991 |
| Majhal | town | 24.4832 | 56.3192 |
| Zikt | town | 23.0941 | 57.4303 |
| آفي | town | 23.4406 | 57.8090 |
| أدم | town | 22.3840 | 57.5240 |
| إزكي | town | 22.9321 | 57.7623 |
| إزكي | town | 22.9372 | 57.7571 |
| الأشخرة | town | 21.8500 | 59.5700 |
| البداية | town | 23.9229 | 57.1694 |
| الثيب | town | 25.2368 | 56.3552 |
| الجير | town | 26.0357 | 56.0979 |
| الحاجر | town | 23.4060 | 58.5086 |
| الحمراء | town | 23.1183 | 57.2937 |
| الخوالد | town | 24.9766 | 55.8378 |
| السودة | town | 25.2098 | 56.3554 |
| الشويب | town | 24.7470 | 55.8156 |
| الصاروج | town | 24.1977 | 55.7947 |
| الظاهرة | town | 23.9900 | 55.5319 |
| العامرات | town | 23.5066 | 58.5006 |
| العوابي | town | 23.3113 | 57.5205 |
| الغورة | town | 25.2194 | 56.2077 |
| القابل | town | 22.5705 | 58.6933 |
| القوع | town | 23.4152 | 55.4293 |
| المزيونة | town | 17.8414 | 52.6617 |
| المصنعة | town | 23.7396 | 57.6454 |
| المضيبي | town | 22.5696 | 58.1150 |
| المضيرب | town | 22.6138 | 58.6745 |
| الملدة | town | 23.7496 | 57.5714 |
| النحوة | town | 25.2737 | 56.2844 |
| الهير | town | 24.5889 | 55.7442 |
| بخا | town | 26.1446 | 56.1462 |
| بدبد | town | 23.4100 | 58.1300 |
| بركة الموز | town | 22.9173 | 57.6724 |
| ثمريت | town | 17.6168 | 54.0458 |
| حارة عوالي | town | 26.0172 | 56.1300 |
| حبراء | town | 23.4823 | 57.8367 |
| حج | town | 20.7623 | 58.2910 |
| حلف | town | 20.6600 | 58.8730 |
| دفتا | town | 25.2672 | 56.1778 |
| دفتا | town | 25.2672 | 56.1780 |
| رأس الحد | town | 22.5094 | 59.7944 |
| رميلة | town | 26.0242 | 56.1102 |
| سدح | town | 17.0519 | 55.0711 |
| سمد الشأن | town | 22.8209 | 58.1602 |
| سناو | town | 22.5044 | 58.0332 |
| سيح قطنة | town | 23.0810 | 57.6747 |
| سيما | town | 26.0686 | 56.3141 |
| شريات | town | 26.0431 | 56.1080 |
| شعم | town | 26.0289 | 56.0858 |
| شليم | town | 18.1073 | 55.6501 |
| شناص | town | 24.7442 | 56.4598 |
| شيص | town | 25.2914 | 56.2455 |
| صهبان | town | 24.2261 | 56.3257 |
| ضنك | town | 23.5522 | 56.2440 |
| طاقة | town | 17.0440 | 54.3914 |
| عز | town | 22.7192 | 57.5638 |
| فلج المشايخ | town | 22.1354 | 59.1732 |
| فنجاء | town | 23.4635 | 58.1114 |
| قدفع | town | 25.3024 | 56.3632 |
| قرية | town | 25.2603 | 56.3612 |
| قفعة | town | 26.0382 | 56.1093 |
| لوى | town | 24.5186 | 56.5610 |
| ليماء | town | 25.9426 | 56.4227 |
| محضة | town | 24.4004 | 55.9678 |
| محلاح | town | 23.0413 | 58.5996 |
| مدحاء | town | 25.2863 | 56.3345 |
| مرباط | town | 16.9821 | 54.6933 |
| مربح | town | 25.2776 | 56.3616 |
| مزيرع | town | 22.5714 | 59.0983 |
| مزيرع | town | 24.8307 | 56.0360 |
| منح | town | 22.7876 | 57.6111 |
| نخل | town | 23.3955 | 57.8289 |
| هيلي | town | 24.2871 | 55.7675 |
| هيماء | town | 19.9547 | 56.2813 |
| ينقل | town | 23.5913 | 56.5547 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
