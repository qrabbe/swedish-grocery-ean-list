# Swedish grocery EANs

EANs (GTIN-13) seen listed in the assortment of Swedish grocery stores at any point in the past.
Use the codes to look products up elsewhere.

## Files

| File | Contents |
| --- | --- |
| `eans.txt` | Every EAN from every store, sorted, one per line. |
| `stores/ica.txt` | EANs seen in ICA's online shop. |
| `stores/coop.txt` | EANs seen in Coop's online shop. |

An EAN can appear in both store files.

## Format

- One 13-digit GTIN per line, sorted, LF line endings.
- Shorter codes (8 and 10 to 12 digits) are left-padded with zeros. EAN-8
  `96385074` is `0000096385074`. A US-style UPC-A `036000291452` is `0036000291452`.
  Leading zeros are padding. To look up the printed EAN-8 or UPC-A, try the 13-digit code first.
- Codes that are not globally unique (in-store codes) are left out.
- Case and pack codes (GTIN-14 with a non-zero indicator digit) are left out.
- Book and serial codes (prefixes 977, 978 and 979) are left out.

## Updates

Updated from time to time with the latest commit date showing the last update.

## Not affiliated

This project is not affiliated with GS1, ICA or Coop.
