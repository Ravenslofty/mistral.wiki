## Cyclone V

|  die   |    model   | SKU (part number) |  ALMs  | notes |
|--------|------------|-------------------|--------|-------|
| gx25f | gx25b_v | | |
| gx25f | gx25f | | |
| gx25f | gx25f_sc_v | | |
| e50f | e25b_v | | |
| e50f | e25f_sc_v | | |
| e50f | e25f_v | | |
| e50f | e50b_v | | |
| e50f | e50f | | |
| e50f | e50f_sc_v | | |
| e50f | gx50b_v | | |
| e50f | gx50f_sc_v | | |
| e50f | gx50f_v | | |
| gt75f | e75b_v | | |
| gt75f | e75f_sc_v | | |
| gt75f | e75f_v | | |
| gt75f | gt75f | | |
| gt75f | gt75f_sc_v | | |
| gt75f | gx75b_v | | |
| gt75f | gx75f_sc_v | | |
| gt75f | gx75f_v | | |
| gt150f | gx150b_v | | |
| gt150f | gx150f_sc_v | | |
| gt150f | gx150f_v | | |
| gt150f | gtf150 | | |
| gt150f | gtf150_sc_v | | |
| gt150f | e150b_v | | |
| gt150f | e150f_sc_v | | |
| gt150f | e150f_v | | |
| gt300f | e300b_v | | |
| gt300f | e300f_sc_v | | |
| gt300f | e300f_v | | |
| gt300f | gt300f | | |
| gt300f | gt300f_sc_v | | |
| gt300f | gx300b_v | | |
| gt300f | gx300f_sc_v | | |
| gt300f | gx300f_v | | |
| sx50f | se30b_sc_v | | |
| sx50f | se30bs_sc_v | | |
| sx50f | se30bs_v | | |
| sx50f | se30b_v | | |
| sx50f | se30m_sc_v | | |
| sx50f | se30m_v | | |
| sx50f | se50b_sc_v | | |
| sx50f | se50bs_sc_v | | |
| sx50f | se50bs_v | | |
| sx50f | se50b_v | | |
| sx50f | se50m_sc_v | | |
| sx50f | se50m_v | | |
| sx50f | sx30f_sc_v | | |
| sx50f | sx30f_v | | |
| sx50f | sx50f | | |
| sx50f | sx50f_sc_v | | |
| sx120f | se90b_sc_v | | |
| sx120f | se90bs_sc_v | | |
| sx120f | se90bs_v | | |
| sx120f | se90b_v | | |
| sx120f | se90m_sc_v | | |
| sx120f | se90m_v | | |
| sx120f | se120b_sc_v | | |
| sx120f | se120bs_sc_v | | |
| sx120f | se120bs_v | | |
| sx120f | se120b_v | | |
| sx120f | se120m_sc_v | | |
| sx120f | se120m_v | | |
| sx120f | st120f_sc_v | | |
| sx120f | st120f_v | | |
| sx120f | st90f_sc_v | | |
| sx120f | st90f_v | | |
| sx120f | sx90f_sc_v | | |
| sx120f | sx90f_v | | |
| sx120f | sx120f | | |
| sx120f | sx120f_sc_v | | |

Notes:
- sx-prefixed dies have hard ARM cores on them
  - bs-suffixed models have one ARM core
  - bm-suffixed models have a hard memory controller
- b suffixed models belong to a "base" family
- f suffixed models belong to a "transciever extended features" family
- sc suffixed models can [correct](https://www.intel.com/content/dam/www/programmable/us/en/pdfs/literature/an/an539.pdf) single-bit Config RAM CRC32 errors

## Arria V

Refer to: https://www.intel.com/content/dam/www/programmable/us/en/pdfs/literature/pt/arria-v-product-table.pdf

### Arria V GX (6 Gb/s XCVRs)

|   Model    | ALMs    | Die      | Notes |
|------------|---------|----------|-------|
| 5AGXA1     | 28,302  | arriava3 ||
| 5AGXA3     | 58,900  | arriava3 ||
| 5AGXA5     | 71,698  | arriava7 ||
| 5AGXA7     | 91,680  | arriava7 ||
| 5AGXB1     | 113,208 | arriavd3 ||
| 5AGXB3     | 136,880 | arriavd3 ||
| 5AGXB5     | 158,491 | arriavb7 ||
| 5AGXB7     | 190,240 | arriavb7 ||

### Arria V GT (10 Gb/s XCVRs)

|   Model    | ALMs    | Die      | Notes |
|------------|---------|----------|-------|
| 5AGTC3     | 58,900  | arriava3 ||
| 5AGTC7     | 91,680  | arriava7 ||
| 5AGTD3     | 136,880 | arriavd3 ||
| 5AGTD7     | 190,240 | arriavb7 ||

### Arria V GZ  (12.5 Gb/s XCVRs)

|   Model    | ALMs    | Die            | Notes |
|------------|---------|----------------|-------|
| 5AGZE1     | 83,020  | stratixv_gsf2c ||
| 5AGZE3     | 135,840 | stratixv_gsf2c ||
| 5AGZE5     | 150,960 | stratixv_gsf2d ||
| 5AGZE7     | 169,800 | stratixv_gsf2d ||

### Arria V SX SoC (6 Gb/s XCVRs)

|   Model    | ALMs    | Die            | Notes |
|------------|---------|----------------|-------|
| 5ASXB3     | 132,075 | arriav_soc_b5 ||
| 5ASXB5     | 174,340 | arriav_soc_b5 ||

### Arria V ST SoC (10 Gb/s XCVRs)

|   Model    | ALMs    | Die            | Notes |
|------------|---------|----------------|-------|
| 5ASTD3     | 132,075 | arriav_soc_b5 ||
| 5ASTD5     | 174,340 | arriav_soc_b5 ||

## Cyclone 10 GX

| die | model | SKU (part number) | ALMs | notes |
|-----|-------|-------------------|------|-------|
| nightfury1 | | | Possibly for all C10GX chips? |