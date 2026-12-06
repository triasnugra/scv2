# Laporan Backtest (60 hari)

Sinyal: 496 | Trade tertutup: 161 | Batal/expired: 335
Win rate 19.3% | Expectancy -0.518R | Total -83.36R | Max DD 87.71R | PF 0.35

## Per trigger
| grup | n | win% | exp(R) | total(R) | maxDD(R) |
|---|---|---|---|---|---|
| T1 | 145 | 16.6 | -0.588 | -85.32 | 89.97 |
| T2 | 16 | 43.8 | 0.122 | 1.96 | 6.54 |

## Per simbol
| grup | n | win% | exp(R) | total(R) | maxDD(R) |
|---|---|---|---|---|---|
| BTCUSDT | 34 | 14.7 | -0.646 | -21.95 | 21.95 |
| ETHUSDT | 64 | 17.2 | -0.605 | -38.72 | 39.13 |
| SOLUSDT | 63 | 23.8 | -0.36 | -22.69 | 29.53 |

## Per sisi
| grup | n | win% | exp(R) | total(R) | maxDD(R) |
|---|---|---|---|---|---|
| long | 11 | 27.3 | -0.318 | -3.5 | 6.46 |
| short | 150 | 18.7 | -0.532 | -79.86 | 82.5 |

## Walk-forward (per periode)
| periode | n | win% | exp(R) |
|---|---|---|---|
| 2026-10-08..2026-10-22 | 35 | 25.7 | -0.272 |
| 2026-10-22..2026-11-06 | 36 | 11.1 | -0.696 |
| 2026-11-06..2026-11-20 | 47 | 27.7 | -0.346 |
| 2026-11-20..2026-12-04 | 43 | 11.6 | -0.756 |

## Catatan
- Expectancy <= 0R setelah biaya: aturan ini belum punya edge pada data ini.
- Ada fold dengan expectancy <= 0: hasil tidak stabil antar periode.
- Parameter [C] adalah hipotesis; jangan memakai uang nyata sebelum forward-test lolos.