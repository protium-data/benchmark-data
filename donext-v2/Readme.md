# DoNext: An Open Measurement Data Set for Machine Learning-driven 5G Mobile Network Analysis

## Table of Contents

- [AUTHORS](#authors)
- [CONTACT](#contact)
- [DATASET DOI](#dataset-doi)
- [DATASET CITATION](#dataset-citation)
- [RELATED PUBLICATION](#related-publication)
- [DATASET DESCRIPTION](#dataset-description)
    - [Getting started](#getting-started)
    - [File Format](#file-format)
    - [Time Data Columns](#time-data-columns)
    - [Location Data Columns](#location-data-columns)
    - [Cell Data Columns](#cell-data-columns)
    - [Neighboring Data Columns](#neighboring-data-columns)
    - [General Data Columns](#general-data-columns)
    - [Iperf Data Columns](#iperf-data-columns)
    - [Latency Data Columns](#latency-data-columns)
- [METHODOLOGICAL INFORMATION](#methodological-information)
- [ACKNOWLEDGEMENTS](#acknowledgments)
- [LICENSE](#license)
## AUTHORS

Schippers, Hendrik (TU Dortmund University)

Geis, Melina (TU Dortmund University)

Böcker, Stefan (TU Dortmund University)

Wietfeld, Christian (TU Dortmund University)

## CONTACT

hendrik.schippers@tu-dortmund.de

melina.geis@tu-dortmund.de

stefan.boecker@tu-dortmund.de

christian.wietfeld@tu-dortmund.de

## DATASET DOI

https://doi.org/10.17877/TUDODATA-2026-T6MYPO

## DATASET CITATION

Schippers, Hendrik, 2026, "DoNext", https://doi.org/10.17877/TUDODATA-2026-T6MYPO, TUDOdata

## RELATED PUBLICATION

This dataset is a supplement to the following TMLCN article.
If you use the data or the *ConMon Android* application, please cite the TMLCN article:

```tex
@Article{Schippers.etal/2025a,
    Author = {Hendrik Schippers and Melina Geis and Stefan B{\"o}cker and Christian Wietfeld},
    Title = {{DoNext: A}n Open-Access Measurement Dataset for Machine Learning-Driven {5G} Mobile Network Analysis},
    Journal = {{IEEE} Transactions on Machine Learning in Communications and Networking},
    Volume = {3},
    Number = {},
    Pages = {585-604},
    Year = {2025},
    Month = {apr},
    Doi = {10.1109/TMLCN.2025.3564239},
    Url = {https://ieeexplore.ieee.org/document/10976440},
    Keywords = {5G new radio; 6G; dataset; machine learning; predictive QoS; multi-MNO; channel modelling; transfer learning},
    Project = {6GEM, CC5G.NRW, VIZIT},
} 
```

## DATASET DESCRIPTION

This dataset has been published in conjunction with an article in IEEE Transactions on Machine Learning in Communications and Networking.
All data files have been compressed due to space constraints on this server.
Usernames and exact timestamps have been removed from the mobile data for privacy reasons.

### Getting started

The dataset can be divided into mobile and static measurements.
Mobile measurements consist of passive, latency and data rate measurements.
They were conducted with Android phones in vehicles around Dortmund, Germany (folder: mobile) and a dedicated modem on a suspension railroad
track at TU Dortmund University (folder: mobile hbahn).
While the static measurements only contain passive and latency measurements, they are taken over an extended period of time and cover all
times of day (folder: static).

### File Format

The files are stored in human-readable .csv files.
Semicolons (";") are used as separators.
Common spreadsheet software like 'MS Excel' or 'Libre Office Calc' can open these files.
However, the size of the files may affect performance.
The associated article describes and analyzes the data in detail.
CSV columns and data types used are described in the following subsections.

### Time Data Columns

Due to privacy concerns, the exact time and measurement user is stripped of the mobile measurements with android phones.
<style>
table {
    border-collapse: collapse;
}
table td, table th {
    padding: 8px;
}
</style>

<table border="1">
    <tr>
        <td>Column</td>
        <td>Data Type</td>
        <td>Short Description</td>
    </tr>
    <tr>
        <td>timestamp_day</td>
        <td>Float</td>
        <td>Elapsed seconds of day</td>
    </tr>
    <tr>
        <td>week_of_year</td>
        <td>Integer</td>
        <td>Number of the week of the year</td>
    </tr>
    <tr>
        <td>day_of_week</td>
        <td>Integer</td>
        <td>Whether the day of the week was a workday (Monday to Friday) &lt;br/&gt;or at the weekend (Saturday and Sunday)</td>
    </tr>
    <tr>
        <td>timestamp</td>
        <td>Integer</td>
        <td>Unix Timestamp in seconds</td>
    </tr>
</table>

### Location Data Columns:
<table border="1">
    <tr>
        <td>Column</td>
        <td>Data Type</td>
        <td>Short Description</td>
    </tr>
    <tr>
        <td>latitude</td>
        <td>Float</td>
        <td>WGS84 latitude</td>
    </tr>
    <tr>
        <td>longitude</td>
        <td>Float</td>
        <td>WGS84 longitude</td>
    </tr>
    <tr>
        <td>altitude</td>
        <td>Float</td>
        <td>GPS altitude above WGS 84 reference ellipsoid [m]</td>
    </tr>
    <tr>
        <td>location_accuracy</td>
        <td>Float</td>
        <td>Android location accuracy</td>
    </tr>
    <tr>
        <td>velocity</td>
        <td>Float</td>
        <td>Current velocity [m/s]</td>
    </tr>
    <tr>
        <td>velocity_accuracy</td>
        <td>Float</td>
        <td>Android velocity accuracy</td>
    </tr>
    <tr>
        <td>bearing</td>
        <td>Float</td>
        <td>Current bearing angle [degree]</td>
    </tr>
    <tr>
        <td>bearing_accuracy</td>
        <td>Float</td>
        <td>Android bearing accuracy [degree]</td>
    </tr>
</table>

In the case of static measurements, there is a separate table specifying the location of each static measurement.

### Cell Data Columns:
<table border="1">
    <tr>
        <td>Column</td>
        <td>Data Type</td>
        <td>Short Description</td>
    </tr>
    <tr>
        <td>network</td>
        <td>String</td>
        <td>Connected network technology (2G, 4G, 5G NSA, 5G SA)</td>
    </tr>
    <tr>
        <td>cell_index</td>
        <td>Integer</td>
        <td>Connected base station E-UTRAN Cell Identifier (ECI)</td>
    </tr>
    <tr>
        <td>physical_cellid</td>
        <td>Integer</td>
        <td>Physical Cell ID</td>
    </tr>
    <tr>
        <td>tracking_area_code</td>
        <td>Integer</td>
        <td>Tracking Area Code (TAC)</td>
    </tr>
    <tr>
        <td>earfcn</td>
        <td>Integer</td>
        <td>(E-UTRA) Absolute Radio Frequency Channel Number</td>
    </tr>
    <tr>
        <td>rsrp</td>
        <td>Integer</td>
        <td>Reference Signal Received Power [dBm]</td>
    </tr>
    <tr>
        <td>rsrq</td>
        <td>Integer</td>
        <td>Reference Signal Received Quality [dB]</td>
    </tr>
    <tr>
        <td>rssi</td>
        <td>Integer</td>
        <td>Radio Signal Strength Indicator [dBm]</td>
    </tr>
    <tr>
        <td>sinr</td>
        <td>Integer</td>
        <td>Signal-to-Interference-plus-noise ratio [dB]</td>
    </tr>
    <tr>
        <td>ta</td>
        <td>Integer</td>
        <td>Timing Advance</td>
    </tr>
    <tr>
        <td>cqi</td>
        <td>Integer</td>
        <td>Cell Quality Indicator</td>
    </tr>
    <tr>
        <td>primary_bandwidth</td>
        <td>Integer</td>
        <td>Bandwidth of the connected cell [kHz]</td>
    </tr>
    <tr>
        <td>ul_bandwidth</td>
        <td>Integer</td>
        <td>Bandwidth in uplink direction [kHz]</td>
    </tr>
    <tr>
        <td>mcc</td>
        <td>Integer</td>
        <td>Mobile Country Code (262 = Germany)</td>
    </tr>
    <tr>
        <td>MNO</td>
        <td>String</td>
        <td>Connected Mobile Network  (A, B, C)</td>
    </tr>
    <tr>
        <td>ss_rsrp</td>
        <td>Integer</td>
        <td>Secondary Synchronization Signal RSRP (5G RSRP for 5G NSA) [dBm]</td>
    </tr>
    <tr>
        <td>ss_sinr</td>
        <td>Integer</td>
        <td>Secondary Synchronization Signal SINR [dB]</td>
    </tr>
    <tr>
        <td>ss_rsrq</td>
        <td>Integer</td>
        <td>Secondary Synchronization Signal RSRQ [dB]</td>
    </tr>
    <tr>
        <td>passive_id</td>
        <td>Integer</td>
        <td>Unique ID for each cell measurement</td>
    </tr>
</table>

### Neighboring Data Columns:

Data of neighboring cells is indicated with the suffix "_neighboring".
Neighboring measurement columns are a subset of the cell data columns.

### General Data Columns:

<table border="1">
    <tr>
        <td>Column</td>
        <td>Data Type</td>
        <td>Short Description</td>
    </tr>
    <tr>
        <td>device</td>
        <td>String</td>
        <td>architecture, modem name or phone name</td>
    </tr>
    <tr>
        <td>twog/fourg/fiveg_nsa/sa_possible</td>
        <td>Boolean</td>
        <td>Whether 2G/4G/5G is currently possible</td>
    </tr>
    <tr>
        <td>username</td>
        <td>String</td>
        <td>Measurement User (Not available in *mobile* data</td>
    </tr>
    <tr>
        <td>session_start</td>
        <td>Integer</td>
        <td>Start timestamp of the measurement session (Unix, [s])</td>
    </tr>
</table>

### Iperf Data Columns:

<table border="1">
    <tr>
        <td>Column</td>
        <td>Data Type</td>
        <td>Short Description</td>
    </tr>
    <tr>
        <td>duration</td>
        <td>Float</td>
        <td>Duration in seconds</td>
    </tr>
    <tr>
        <td>timestamp_start</td>
        <td>Integer</td>
        <td>Unix start timestamp of the iperf3 measurement</td>
    </tr>
    <tr>
        <td>timestamp_end</td>
        <td>Integer</td>
        <td>Unix end timestamp of the iperf3 measurement</td>
    </tr>
    <tr>
        <td>protocol</td>
        <td>String</td>
        <td>TCP or UDP</td>
    </tr>
    <tr>
        <td>direction</td>
        <td>Boolean</td>
        <td>Downlink: 1, Uplink: 0</td>
    </tr>
    <tr>
        <td>filesize</td>
        <td>Integer</td>
        <td>Transmitted File size in Byte</td>
    </tr>
    <tr>
        <td>datarate</td>
        <td>Float</td>
        <td>Measured Data Rate [Bit/s]</td>
    </tr>
    <tr>
        <td>packet_error_rate</td>
        <td>Float</td>
        <td>Error rate in percent</td>
    </tr>
    <tr>
        <td>retransmissions</td>
        <td>Integer</td>
        <td>Number of retransmissions in case of TCP</td>
    </tr>
    <tr>
        <td>parallel_streams</td>
        <td>Integer</td>
        <td>Number of parallel streams</td>
    </tr>
    <tr>
        <td>tcp_max_cwnd_0</td>
        <td>Integer</td>
        <td>TCP maximum congestion window of stream 0</td>
    </tr>
    <tr>
        <td>tcp_mean_rtt_0</td>
        <td>Integer</td>
        <td>TCP mean RTT in microseconds</td>
    </tr>
</table>

### Latency Data Columns:

<table border="1">
    <tr>
        <td>Column</td>
        <td>Data Type</td>
        <td>Short Description</td>
    </tr>
    <tr>
        <td>packet_loss</td>
        <td>Float</td>
        <td>Packet loss percentage</td>
    </tr>
    <tr>
        <td>server_ip</td>
        <td>String</td>
        <td>server, which is &quot;pinged&quot;</td>
    </tr>
    <tr>
        <td>mean_latency</td>
        <td>Float</td>
        <td>Mean of all ICMP RTT measurements</td>
    </tr>
    <tr>
        <td>min_latency</td>
        <td>Float</td>
        <td>Minimum of all ICMP RTT measurements</td>
    </tr>
    <tr>
        <td>max_latency</td>
        <td>Float</td>
        <td>Maximum of all ICMP RTT measurements</td>
    </tr>
    <tr>
        <td>mean_dev_latency</td>
        <td>Float</td>
        <td>Standard Deviation from the mean latency</td>
    </tr>
    <tr>
        <td>no_pings</td>
        <td>Integer</td>
        <td>Number of ICMP RTT measurements</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td></td>
    </tr>
</table>

## METHODOLOGICAL INFORMATION

Please see the [Related Publication](#related-publication) for closer methodological information.

## ACKNOWLEDGEMENTS

The data acquisition was funded by the Federal Ministry of Transport and Digital Infrastructure (BMVI) in the context of the project
*Virtual integration of
decentralized charging infrastructure in cab stands* (VIZIT) under the funding reference 16DKVM006B and by the Ministry of Economic Affairs,
Industry, Climate Action and Energy of the state of North Rhine–Westphalia (MWIKE NRW) under the grant number 005–01903–0047.

## LICENSE

This work is licensed under Creative Commons Attribution 4.0 International (CC-BY 4.0). To view a copy of this license,
visit https://creativecommons.org/licenses/by/4.0/

This license requires that reusers give credit to the creator. It allows reusers to distribute, remix, adapt, and build upon the material in
any medium or format, even for commercial purposes.