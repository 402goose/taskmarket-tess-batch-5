# NASA TESS M-Dwarf Transit Survey — High-Ecliptic-Latitude M-dwarfs (Batch 5/5) (`TSK-V7GC0K01`)

- **Manifest**: `batch-5.csv` (`202` targets: `200` unmined M-dwarfs + `2` blind canary planet hosts)
- **MAST Coverage**: `202 / 202` targets fetched (`0` failed/no-data), `7760` total target-sectors stitched
- **Blind Canaries Recovered**: `2 / 2` stars (`4` confirmed TESS TOI planets)
- **Novel Uncataloged (`not_listed`) Candidates**: `8` vetted candidates (`SNR >= 7.0`) with 4-panel vetting plots in `vetting_plots/`

## Recovered Blind Canaries (`known_toi`)

| Candidate ID | TIC ID | TOI / Planet | Period (d) | Epoch (BTJD) | Duration (h) | Depth (ppm) | SNR | Radius (R⊕) |
|---|---|---|---:|---:|---:|---:|---:|---:|
| `TESS-B5-TIC161032923-01` | `161032923` | TOI-1080.01 (TOI-1080 b) | 3.965254 | 1654.06064 | 1.218 | 3370.8 | 11.56 | 1.363 |
| `TESS-B5-TIC166648874-01` | `166648874` | TOI-1806.01 (TOI-1806 b) | 15.151205 | 1909.54344 | 2.344 | 4955.3 | 9.28 | 2.841 |
| `TESS-B5-TIC166648874-02` | `166648874` | TOI-1806.02 (TOI-1806 d) | 8.196076 | 1905.22825 | 1.488 | 4699.5 | 8.94 | 2.766 |
| `TESS-B5-TIC166648874-03` | `166648874` | TOI-1806.03 (TOI-1806 c) | 0.501903 | 1899.69866 | 0.947 | 1536.6 | 8.41 | 1.845 |

## Vetted Uncataloged Candidates (`not_listed`)

| Candidate ID | TIC ID | Type | Period (d) | Epoch (BTJD) | Dur (h) | Depth (ppm) | SNR | Rp (R⊕) | Odd-Even σ | Centroid (") | FPP | NFPP |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `TESS-B5-TIC219851943-01` | `219851943` | `periodic` | 0.23242 | 1955.8102 | 0.72 | 9958 | 25.74 | 2.79 | 0.27 | 0.34 | 0.0017 | 0.0003 |
| `TESS-B5-TIC259100107-01` | `259100107` | `periodic` | 0.48482 | 1683.7594 | 5.82 | 1517 | 20.34 | 1.71 | 1.14 | 0.34 | 0.0029 | 0.0003 |
| `TESS-B5-TIC233070089-01` | `233070089` | `periodic` | 0.66473 | 1683.6938 | 5.76 | 1294 | 16.35 | 0.84 | 0.90 | 0.34 | 0.0284 | 0.0255 |
| `TESS-B5-TIC230015169-01` | `230015169` | `periodic` | 0.27187 | 1683.4450 | 0.97 | 1097 | 8.78 | 0.68 | 0.82 | 0.34 | 0.0662 | 0.0609 |
| `TESS-B5-TIC259235729-01` | `259235729` | `periodic` | 12.03724 | 1694.1816 | 2.59 | 13137 | 14.97 | 2.81 | 0.16 | 0.34 | 0.0026 | 0.0003 |
| `TESS-B5-TIC219862996-01` | `219862996` | `periodic` | 1.45296 | 1684.4879 | 2.59 | 2074 | 13.70 | 1.32 | 1.19 | 0.34 | 0.0043 | 0.0003 |
| `TESS-B5-TIC219880086-01` | `219880086` | `periodic` | 0.49397 | 1683.5612 | 2.59 | 530 | 13.32 | 0.95 | 0.10 | 0.34 | 0.0028 | 0.0003 |
| `TESS-B5-TIC219898154-01` | `219898154` | `periodic` | 3.13667 | 1712.9115 | 1.84 | 2460 | 11.19 | 1.73 | 1.62 | 0.34 | 0.0062 | 0.0003 |

## Reproducibility

```bash
pip install -r requirements.txt
python pipeline.py --manifest batch-5.csv --output candidates.jsonl
```
