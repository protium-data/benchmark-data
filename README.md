# benchmark-data

Public tables of 4G/5G measurements for the benchmarks of
[Protium](https://github.com/protium-data/protium), a columnar file format. They are here, and not in
its repository, so that a clone of the code stays small.

| Directory | What it is | As published | Here |
|---|---|---:|---:|
| [`drive-tests/`](#drive-tests) | eight tables from four sources | 446 MB | 47 MB |
| [`donext-v2/`](#donext) | DoNext, eleven tables | 4.8 GB | 388 MB |

Protium's script downloads them:

```bash
scripts/fetch-fixtures.sh --drive-tests <dir>
scripts/fetch-fixtures.sh --donext <dir>           # unpacks them, too
scripts/fetch-fixtures.sh --donext <dir> H-Bahn/cell_data.csv Mobile/iperf_data.csv
```

**Every dataset has its own license**, given below. If you pass the data on, name the authors, link
to the license and say what you changed. The authors have no part in this repository.

## Drive tests

| File in `drive-tests/` | Rows × columns | What it is | License |
|---|---:|---|---|
| `vienna-phone-4g.csv.zst` | 596,543 × 20 | Signals and bit rates of a phone | CC BY 4.0 |
| `vienna-phone-5g.csv.zst` | 164,144 × 20 | The same in 5G | CC BY 4.0 |
| `vienna-scanner-4g.csv.zst` | 529,724 × 16 | Signals of all cells, from a radio scanner | CC BY 4.0 |
| `vienna-scanner-5g.csv.zst` | 1,602,718 × 18 | The same in 5G | CC BY 4.0 |
| `salzburg-4g.csv.zst` | 267,198 × 22 | Drive tests of a phone | Apache-2.0 |
| `ucc-4g.tar.zst` | 174,523 × 21 | 135 traces of a phone in the networks of two Irish operators, one row per second: position, signal, bit rates. On foot, in a car, bus and train, and without moving | CC BY 4.0 |
| `ucc-simulated-4g.tar.zst` | 196,000 × 15 | 100 traces of a simulation with ns-3 | CC BY 4.0 |
| `dtu-4g.csv.zst` | 22,877 × 28 | Signals of 4G cells around the campus of the Technical University of Denmark, received in a car with a radio scanner | CC BY 4.0 |

CC BY 4.0 is the
[Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).

- **Vienna**: TU Wien, Institute of Telecommunications, CD-Lab for Digital Twin Assisted AI for
  Sustainable Radio Access Networks: *The Vienna 4G/5G Drive-Test Dataset*, version 1.0.5,
  <https://doi.org/10.5281/zenodo.21372657>. The files are `phone/phone_data_{lte,5g}.csv` and
  `scanner/scanner_data_{lte,5g}.csv`.
- **Salzburg**: Copyright 2021 Salzburg Research: *An Open Mobile Communications Drive Test Data
  Set and its Use for Machine Learning*, <https://github.com/mherlich/wireless-data-set>, Apache
  License 2.0 in [`LICENSE-salzburg-4g`](drive-tests/LICENSE-salzburg-4g). The file is `SRFG-v1.csv`.
- **UCC**: Darijo Raca, Jason Quinlan, Ahmed Zahran, Cormac Sreenan: *Beyond Throughput: a 4G LTE
  Dataset with Channel and Context Metrics*, <https://doi.org/10.5281/zenodo.1219679>. The files
  are those of `LTE_Dataset.zip`, and of `sampling_interval/250ms/` in `ns3_dataset.zip`.
- **DTU**: Jakob Thrane, Henrik Lehrmann Christiansen, Markus Greve Bech: *Technical University of
  Denmark LTE drive test measurements*, IEEE Dataport, 2020, <https://doi.org/10.21227/keyt-8g44>.

**Changes:** The files have another name and are compressed with zstd. The archives of UCC were ZIP
files and are tar files here. Nothing in the CSV files was changed: `zstd -d` gives the published
bytes. [`SHA256SUMS`](drive-tests/SHA256SUMS) is for the files after that.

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
cite their article, <https://doi.org/10.1109/TMLCN.2025.3564239>.

**License:** [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/),
with its text in [`donext-v2/License-CC_BY_4.0.txt`](donext-v2/License-CC_BY_4.0.txt).

**Changes:** The tables are compressed with zstd. Before that, those over 256 MiB were cut into
pieces, between two lines. Nothing in them was changed: unpacked and joined, they are the
published files, byte by byte. The other three files are as they were published.

### Unpack DoNext without the script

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
