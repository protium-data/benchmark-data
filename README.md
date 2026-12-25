# protium-data

Large public tables for the benchmarks of [Protium](https://github.com/vectorsss/protium), a
columnar file format. They are here, and not in its repository, so that a clone of the code stays
small.

Protium's script downloads and unpacks them, all or only some:

```bash
scripts/fetch-fixtures.sh --donext <dir>
scripts/fetch-fixtures.sh --donext <dir> H-Bahn/cell_data.csv Mobile/iperf_data.csv
```

## DoNext

[`donext-v2/`](donext-v2) is version 2, of July 2026, of a dataset with 5G/4G measurements on a
suspension railway, in vehicles and at fixed places in Dortmund: signals, neighbour cells, bit
rates and latencies. [`donext-v2/Readme.md`](donext-v2/Readme.md) is the description by its
authors, with all columns.

| Table | Rows × columns | CSV, MB | Here, MB | Pieces |
|---|---:|---:|---:|---:|
| `H-Bahn/cell_data.csv` | 498,020 × 34 | 100.4 | 14.9 | 1 |
| `H-Bahn/datarate_data.csv` | 71,393 × 46 | 22.4 | 4.3 | 1 |
| `H-Bahn/iperf_data.csv` | 71,835 × 45 | 22.3 | 4.3 | 1 |
| `H-Bahn/latency_data.csv` | 1,828,634 × 41 | 440.4 | 29.3 | 2 |
| `H-Bahn/neighboring_data.csv` | 1,029,696 × 19 | 112.3 | 16.4 | 1 |
| `Mobile/cell_data.csv` | 2,382,602 × 32 | 455.4 | 57.1 | 2 |
| `Mobile/iperf_data.csv` | 276,525 × 48 | 84.5 | 14.6 | 1 |
| `Mobile/latency_data.csv` | 1,465,929 × 46 | 415.2 | 41.8 | 2 |
| `Mobile/neighboring_data.csv` | 1,950,514 × 23 | 256.5 | 31.8 | 1 |
| `static/cell_data.csv` | 9,725,885 × 37 | 1,792.6 | 65.9 | 7 |
| `static/latency_data.csv` | 4,373,649 × 47 | 1,061.5 | 107.9 | 4 |
| all | | 4,763.7 | 388.4 | 23 |

**Authors:** Hendrik Schippers, Melina Geis, Stefan Böcker, Christian Wietfeld, TU Dortmund
University: *DoNext: An Open Measurement Data Set for Machine Learning-driven 5G Mobile Network
Analysis*, <https://doi.org/10.17877/TUDODATA-2026-T6MYPO>. If you use the data, they ask you to
cite their article, <https://doi.org/10.1109/TMLCN.2025.3564239>. They have no part in this
repository.

**License:** [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/),
with its text in [`donext-v2/License-CC_BY_4.0.txt`](donext-v2/License-CC_BY_4.0.txt). If you pass
the data on, name the authors, link to the license and say what you changed.

**Changes:** The tables are compressed with zstd. Before that, those over 256 MiB were cut into
pieces, between two lines. Nothing in them was changed: unpacked and joined, they are the
published files, byte by byte. The other three files are as they were published.

### Unpack without the script

Every piece can be read by itself, but only the first one has the names of the columns.

```bash
cd donext-v2
for first in */*.csv.1.zst; do
    table="${first%.1.zst}"
    mkdir -p "$HOME/DoNext/$(dirname "$table")"
    cat "$table".?.zst | zstd -d > "$HOME/DoNext/$table"
done
sums="$PWD/SHA256SUMS"
cd "$HOME/DoNext" && sha256sum -c "$sums"        # macOS: shasum -a 256 -c "$sums"
```

### How the pieces were made

```bash
split -C 256M -a 1 --numeric-suffixes=1 cell_data.csv cell_data.csv.
zstd --ultra -22 --long=27 cell_data.csv.?
```

## Other data

Files here do not change once they are published, because Protium's script expects them. A new
version of a dataset gets a new directory.
