# Laporan Backtest (60 hari)

Sinyal: 536 | Trade tertutup: 173 | Batal/expired: 363
Win rate 19.7% | Expectancy -0.482R | Total -83.38R | Max DD 95.65R | PF 0.39

## Per trigger
| grup | n | win% | exp(R) | total(R) | maxDD(R) |
|---|---|---|---|---|---|
| T1 | 160 | 17.5 | -0.535 | -85.65 | 97.91 |
| T2 | 13 | 46.2 | 0.174 | 2.26 | 6.54 |

## Per simbol
| grup | n | win% | exp(R) | total(R) | maxDD(R) |
|---|---|---|---|---|---|
| BTCUSDT | 41 | 22.0 | -0.391 | -16.04 | 22.82 |
| ETHUSDT | 67 | 16.4 | -0.637 | -42.66 | 44.5 |
| SOLUSDT | 65 | 21.5 | -0.38 | -24.68 | 32.53 |

## Per sisi
| grup | n | win% | exp(R) | total(R) | maxDD(R) |
|---|---|---|---|---|---|
| long | 13 | 15.4 | -0.664 | -8.63 | 9.45 |
| short | 160 | 20.0 | -0.467 | -74.75 | 88.02 |

## Walk-forward (per periode)
| periode | n | win% | exp(R) |
|---|---|---|---|
| 2026-10-15..2026-10-30 | 44 | 13.6 | -0.599 |
| 2026-10-30..2026-11-13 | 29 | 10.3 | -0.77 |
| 2026-11-13..2026-11-28 | 66 | 22.7 | -0.479 |
| 2026-11-28..2026-12-13 | 34 | 29.4 | -0.09 |

## Catatan
- Expectancy <= 0R setelah biaya: aturan ini belum punya edge pada data ini.
- Ada fold dengan expectancy <= 0: hasil tidak stabil antar periode.
- Parameter [C] adalah hipotesis; jangan memakai uang nyata sebelum forward-test lolos.