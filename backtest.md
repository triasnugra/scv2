# Laporan Backtest (60 hari)

Sinyal: 606 | Trade tertutup: 197 | Batal/expired: 409
Win rate 21.8% | Expectancy -0.413R | Total -81.28R | Max DD 85.54R | PF 0.46

## Per trigger
| grup | n | win% | exp(R) | total(R) | maxDD(R) |
|---|---|---|---|---|---|
| T1 | 185 | 20.5 | -0.442 | -81.71 | 86.97 |
| T2 | 12 | 41.7 | 0.035 | 0.42 | 5.54 |

## Per simbol
| grup | n | win% | exp(R) | total(R) | maxDD(R) |
|---|---|---|---|---|---|
| BTCUSDT | 54 | 29.6 | -0.215 | -11.62 | 19.38 |
| ETHUSDT | 74 | 16.2 | -0.647 | -47.91 | 47.91 |
| SOLUSDT | 69 | 21.7 | -0.315 | -21.75 | 28.91 |

## Per sisi
| grup | n | win% | exp(R) | total(R) | maxDD(R) |
|---|---|---|---|---|---|
| long | 13 | 15.4 | -0.693 | -9.01 | 9.01 |
| short | 184 | 22.3 | -0.393 | -72.27 | 77.53 |

## Walk-forward (per periode)
| periode | n | win% | exp(R) |
|---|---|---|---|
| 2026-10-21..2026-11-05 | 45 | 13.3 | -0.639 |
| 2026-11-05..2026-11-19 | 40 | 20.0 | -0.491 |
| 2026-11-19..2026-12-04 | 50 | 20.0 | -0.584 |
| 2026-12-04..2026-12-19 | 62 | 30.6 | -0.06 |

## Catatan
- Expectancy <= 0R setelah biaya: aturan ini belum punya edge pada data ini.
- Ada fold dengan expectancy <= 0: hasil tidak stabil antar periode.
- Parameter [C] adalah hipotesis; jangan memakai uang nyata sebelum forward-test lolos.