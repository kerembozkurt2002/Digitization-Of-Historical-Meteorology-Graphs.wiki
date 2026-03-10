# Thermogram Template Classification

This document describes the classification of thermogram images in the `data-final/` folder by template type.

---

## Summary

| Chart Type | Template Count | Total Files |
|------------|----------------|-------------|
| Daily      | 3              | 714         |
| Weekly     | 2              | 106         |
| 4-Day      | 4              | 540         |
| **Total**  | **9**          | **1360**    |

---

## Daily (Günlük) - 3 Templates

### gunluk-1 (365 files)
- **Period:** 1990s
- **Grid Color:** Yellow/cream
- **Features:**
  - Clean, modern appearance
  - No border text
  - Black ink curve

<img width="800" alt="1990_AĞUSTOS-01" src="https://github.com/user-attachments/assets/b9aa9493-c717-4a67-a8d6-dc5b2c9b2d0c" />

### gunluk-2 (61 files)
- **Period:** 1980
- **Grid Color:** Green/olive
- **Features:**
  - French text on left edge: "A METTRE SOUS L'AUTRE EXTREMITE"
  - Blue/purple ink curve
  - Handwritten temperature notes

<img width="800" alt="1980_ARALIK-01" src="https://github.com/user-attachments/assets/73a19fe0-8d65-49a4-91ab-9530ce0f6342" />

### gunluk-3 (288 files)
- **Period:** 1980s
- **Grid Color:** Orange
- **Features:**
  - German text on left edge: "Blatt Nr. 110-2 g"
  - Hour numbers on top edge (7-24-7)
  - Diagonal "Temperatur in Celsiusgrad" label

<img width="800" alt="1980_AĞUSTOS-01" src="https://github.com/user-attachments/assets/309f7a33-8f86-4efe-87e1-22e31f5a3662" />

---

## Weekly (Haftalık) - 2 Templates

### haftalik-1 (53 files)
- **Period:** 1940s
- **Grid Color:** Orange
- **Features:**
  - German day names: Montag, Dienstag, Mittwoch, Donnerstag, Freitag, Sonnabend, Sonntag
  - Manufacturer: "R. Fuess Berlin-Steglitz"
  - "Blatt N°103" in bottom right corner
  - 7-day period

<img width="800" alt="1940_AĞUSTOS-05" src="https://github.com/user-attachments/assets/ebc850c5-75c4-4110-8027-c42c2c89b03c" />

### haftalik-2 (53 files)
- **Period:** 1970s
- **Grid Color:** Orange/pink
- **Features:**
  - French day names: Mardi, Jeudi, Samedi, Lundi
  - Date format on top: "12 Ocak 1970"
  - 7-day period

<img width="800" alt="1970_AĞUSTOS-03" src="https://github.com/user-attachments/assets/e04197dd-593a-49b4-8b75-82cb4f698cc8" />

---

## 4-Day (4 Günlük) - 4 Templates

### 4_gunluk-1 (92 files)
- **Period:** 1940s
- **Grid Color:** Orange
- **Features:**
  - French text on left edge: "A METTRE SOUS L'AUTRE EXTREMITE"
  - French text on right edge: "CETTE PARTIE BLANCHE DOIT ÊTRE PLACÉE SOUS LA LAME RESSORT"
  - "C.S. S.D. 5379-116(64-2)" in bottom left corner
  - Dense handwritten notes

<img width="800" alt="1940_AĞUSTOS-04" src="https://github.com/user-attachments/assets/b0a5545f-b021-4bc3-b026-7e95d8be95c1" />

### 4_gunluk-2 (35 files)
- **Period:** 1955
- **Grid Color:** Orange
- **Features:**
  - Turkish text on left edge: "DİĞER TARAFIN ALTINA GELECEKTİR"
  - Simpler appearance
  - Fewer handwritten notes

<img width="800" alt="1955_AĞUSTOS-03" src="https://github.com/user-attachments/assets/7e83debc-5d3e-44e6-b24b-ff9c396b5415" />

### 4_gunluk-3 (392 files)
- **Period:** 1945-1950s
- **Grid Color:** Orange
- **Features:**
  - No border text
  - Dense handwritten temperature notes
  - Standard 4-day format

<img width="800" alt="1945_AĞUSTOS-01" src="https://github.com/user-attachments/assets/7d0f1538-36bf-4b7f-ad46-76867fc5396e" />

### 4_gunluk-4 (21 files)
- **Period:** 1950s
- **Grid Color:** Orange/red
- **Features:**
  - Turkish header: "KONULDU"
  - Different temperature scale (0-100)
  - Turkish text on left edge: "YÜZÜN ALTINA GELECEKTİR"

<img width="800" alt="1950_ARALIK-14" src="https://github.com/user-attachments/assets/41f391f4-6205-42b1-937e-a55f9a3f5d95" />

---

## Folder Structure

```
data-final/
├── gunluk/
│   ├── gunluk-1/     (365 tif)
│   ├── gunluk-2/     (61 tif)
│   └── gunluk-3/     (288 tif)
├── haftalik/
│   ├── haftalik-1/   (53 tif)
│   └── haftalik-2/   (53 tif)
└── 4_gunluk/
    ├── 4_gunluk-1/   (92 tif)
    ├── 4_gunluk-2/   (35 tif)
    ├── 4_gunluk-3/   (392 tif)
    └── 4_gunluk-4/   (21 tif)
```

---

## Notes

1. All files are preserved in original TIFF format.
2. Classification was performed using color histogram and edge region analysis.
3. Each template may require separate processing parameters (grid color, curve color, etc.).
