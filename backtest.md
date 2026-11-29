# Laporan Backtest (60 hari)

Sinyal: 498 | Trade tertutup: 157 | Batal/expired: 341
Win rate 18.5% | Expectancy -0.529R | Total -83.02R | Max DD 83.02R | PF 0.34

## Per trigger
| grup | n | win% | exp(R) | total(R) | maxDD(R) |
|---|---|---|---|---|---|
| T1 | 143 | 16.1 | -0.597 | -85.36 | 85.36 |
| T2 | 14 | 42.9 | 0.167 | 2.34 | 6.54 |

## Per simbol
| grup | n | win% | exp(R) | total(R) | maxDD(R) |
|---|---|---|---|---|---|
| BTCUSDT | 33 | 15.2 | -0.635 | -20.95 | 20.95 |
| ETHUSDT | 61 | 16.4 | -0.619 | -37.76 | 37.76 |
| SOLUSDT | 63 | 22.2 | -0.386 | -24.32 | 27.16 |

## Per sisi
| grup | n | win% | exp(R) | total(R) | maxDD(R) |
|---|---|---|---|---|---|
| long | 15 | 13.3 | -0.608 | -9.12 | 9.12 |
| short | 142 | 19.0 | -0.52 | -73.9 | 76.12 |

## Walk-forward (per periode)
| periode | n | win% | exp(R) |
|---|---|---|---|
| 2026-09-30..2026-10-15 | 19 | 26.3 | -0.196 |
| 2026-10-15..2026-10-29 | 41 | 12.2 | -0.635 |
| 2026-10-29..2026-11-13 | 30 | 13.3 | -0.688 |
| 2026-11-13..2026-11-27 | 67 | 22.4 | -0.487 |

## Catatan
- Expectancy <= 0R setelah biaya: aturan ini belum punya edge pada data ini.
- Ada fold dengan expectancy <= 0: hasil tidak stabil antar periode.
- Parameter [C] adalah hipotesis; jangan memakai uang nyata sebelum forward-test lolos.