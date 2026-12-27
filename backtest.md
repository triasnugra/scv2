# Laporan Backtest (60 hari)

Sinyal: 664 | Trade tertutup: 207 | Batal/expired: 457
Win rate 23.7% | Expectancy -0.404R | Total -83.72R | Max DD 85.16R | PF 0.47

## Per trigger
| grup | n | win% | exp(R) | total(R) | maxDD(R) |
|---|---|---|---|---|---|
| T1 | 197 | 22.3 | -0.437 | -86.17 | 87.61 |
| T2 | 10 | 50.0 | 0.245 | 2.45 | 3.52 |

## Per simbol
| grup | n | win% | exp(R) | total(R) | maxDD(R) |
|---|---|---|---|---|---|
| BTCUSDT | 60 | 28.3 | -0.267 | -16.0 | 16.03 |
| ETHUSDT | 78 | 20.5 | -0.571 | -44.51 | 46.0 |
| SOLUSDT | 69 | 23.2 | -0.336 | -23.22 | 27.89 |

## Per sisi
| grup | n | win% | exp(R) | total(R) | maxDD(R) |
|---|---|---|---|---|---|
| long | 26 | 23.1 | -0.569 | -14.78 | 16.22 |
| short | 181 | 23.8 | -0.381 | -68.94 | 69.2 |

## Walk-forward (per periode)
| periode | n | win% | exp(R) |
|---|---|---|---|
| 2026-10-28..2026-11-12 | 35 | 8.6 | -0.822 |
| 2026-11-12..2026-11-27 | 64 | 25.0 | -0.414 |
| 2026-11-27..2026-12-11 | 36 | 25.0 | -0.186 |
| 2026-12-11..2026-12-26 | 72 | 29.2 | -0.303 |

## Catatan
- Expectancy <= 0R setelah biaya: aturan ini belum punya edge pada data ini.
- Ada fold dengan expectancy <= 0: hasil tidak stabil antar periode.
- Parameter [C] adalah hipotesis; jangan memakai uang nyata sebelum forward-test lolos.