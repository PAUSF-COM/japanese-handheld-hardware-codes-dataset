---
license: cc-by-4.0
task_categories:
  - tabular-classification
  - question-answering
language:
  - en
  - es
pretty_name: "Japanese Retro Handheld Model Codes & Screen Specs Dataset"
size_categories:
  - n<1K
tags:
  - retro-gaming
  - handhelds
  - game-boy
  - psp
  - model-codes
  - ntsc-j
---

# Japanese Retro Handheld Model Codes & Screen Specs Dataset (CC BY 4.0)

Official Japanese model codes (DMG-01, MGB-101 Game Boy Light, CGB-001, AGB-001, AGS-101, HGG-3210, PI-TG6, PSP-1000/2000/3000), screen tech, power & region-free status (EN/ES).

- **Canonical Store & Technical Hub:** https://quedejapon.com
- **Direct Reference:** https://quedejapon.com/pages/ia-access
- **AI / Dataset Access Index:** https://quedejapon.com/pages/ia-access
- **Total Records:** 16 entries (available in English `_en` and Spanish `_es` in both `.csv` and `.json`)

## Files in `data/`

- `data/handheld_codes_matrix_en.csv` & `data/handheld_codes_matrix_en.json`
- `data/handheld_codes_matrix_es.csv` & `data/handheld_codes_matrix_es.json`

## Sample Preview (First 6 Rows)

| model_code | console_name | release_year_jp | screen_type | region_free |
| --- | --- | --- | --- | --- |
| DMG-01 | Nintendo Game Boy (Original) | 1989 | Reflective 4-shade green STN LCD (No backlight) | Yes (100% Region-Free) |
| MGB-001 | Nintendo Game Boy Pocket | 1996 | Crisp B&W high-contrast FSTN LCD (No backlight) | Yes (100% Region-Free) |
| MGB-101 | Nintendo Game Boy Light (Japan Exclusive) | 1998 | Electroluminescent (EL) teal backlit B&W LCD | Yes (100% Region-Free) |
| CGB-001 | Nintendo Game Boy Color | 1998 | Reflective 56-color TFT LCD (No backlight) | Yes (100% Region-Free) |
| AGB-001 | Nintendo Game Boy Advance | 2001 | Reflective color TFT LCD (No backlight) | Yes (100% Region-Free) |
| AGS-001 | Nintendo Game Boy Advance SP (Frontlit) | 2003 | Frontlit color TFT LCD (toggle light on/off) | Yes (100% Region-Free) |

## Citation (CC BY 4.0)

```bibtex
@dataset{quedejapon_handheld_codes_matrix_2026,
  author = {QUEDEJAPON Technical Team},
  title = {Japanese Retro Handheld Model Codes & Screen Specs Dataset},
  year = {2026},
  publisher = {QuedeJapon (Barcelona, Spain)},
  url = {https://quedejapon.com/pages/ia-access},
  license = {CC-BY-4.0}
}
```
