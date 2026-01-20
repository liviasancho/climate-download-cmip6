# climate-download-cmip6

A modular and parallelized Python environment to download and preprocess CMIP6 datasets using cloud-hosted catalogs from [Pangeo](https://pangeo.io/) in AWS and Google Cloud. The pipeline reads the CSV catalog at https://pangeo-data.github.io/pangeo-cmip6-cloud/accessing_data.html, filters by user-defined models, experiments, variables, and frequency, and then downloads and saves the datasets incrementally in Zarr format.

This repository was created within a research project funded by CNPq, focused on creating georeferenced maps that classify the areas of the country most vulnerable to extreme weather events, identify the type of event associated with each region, and classify the type of vulnerability (social, environmental, or socio-environmental).

---

## 🌐 Overview

This tool provides a reproducible and efficient workflow for accessing CMIP6 climate model outputs from cloud storage (AWS or Google Cloud). It is particularly suited for researchers who need:

* A flexible and customizable pipeline
* Preprocessed and cropped outputs
---

## 🏆 Features

* ✅ Parallel download using `ThreadPoolExecutor`
* ✅ Custom filters: model, experiment, variable, frequency
* ✅ Support for AWS or Google Cloud Pangeo catalogs
* ✅ Preprocessing: time/calendar fix, coordinate normalization, South America cropping for atmospheric variables
* ✅ Incremental Zarr writing to minimize memory usage

---

## 🚀 Installation

### 1. Clone the repository

```bash
git clone https://github.com/liviasancho/climate-download-cmip6.git -> change path in github
cd cmip6_downloader
```

### 2. Create the environment

```bash
conda env create -f env_cmip6_download.yml
conda activate env_cmip6_download
```

---

## 📚 Folder Structure

```text
climate-download-cmip6/
├── catalog/                  # Pangeo intake-esm catalogs
├── downloads/                # Output .zarr files and logs
├── filtered_catalog/         # Generated using explorer.ipynb in ./notebooks csv files to download
├── scripts/                  # CLI script to launch the pipeline
    ├── src/                  # Modular Python source code
├── notebooks/                # notebooks to develop the python pipeline 
├── env-cmip6-downloader.yml  # Conda environment
├── readme_to_download.txt    # tutorial to help scholarship holders to use this pipeline for download 
└── README.md                 # This file
```

---

## 🔧 Usage

Run the download pipeline using:

```bash
python scripts/run_download.py
```

This will:

* Load the AWS CMIP6 catalog (editable in `src/config.py`)
* Filter according to your selected `source_id`, `experiment_id`, `table_id`, `variable_id`
* Open each Zarr dataset via fsspec
* Preprocess time, calendar, and coordinates
* Save incrementally to `downloads/*.zarr`

Logs will be saved to:

```text
downloads/log_download_results.csv
```

You can also run the catalog comparison tool for validation:

```bash
python scripts/compare_catalogs.py
```

This will:

* Load both AWS and Google CMIP6 catalogs
* Apply the same filters defined in src/config.py
* Normalize, sort, and compare entries
* Save two filtered catalog files based on src/config.py (1) 
* Save two CSV files showing what is present in Google but not in AWS, and vice versa (2)

Output files:

```text
(1)
downloads/catalog_cnpq_aws.csv
downloads/catalog_cnpq_google.csv
```

```text
(2)
downloads/catalog_diff_google_vs_aws.csv
downloads/catalog_diff_aws_vs_google.csv
```

### Optional: Limit number of threads or rows

To avoid overloading your system, modify:

* Number of threads in `run_download.py` -> defaults is max_workers = max(1, cpu_count - 2)
* Limit of rows (e.g., `catalog_df.tail(5).copy()`) to download fewer entries  # insert tail in line 35 of run_download.py

---

## 📂 Configuration

Edit the file `src/config.py` to:

* Choose **CMIP6 models** (source\_id)
* Choose **experiments** (`historical`, `ssp245`, etc.)
* Choose **variables** (`tas`, `tos`, etc.)
* Choose **frequency** (`day`, `3hr`, etc.)
* Set **chunk size** for saving (default: 5760 time steps)

---

## 🔄 Preprocessing Steps

For each dataset:

* Sort time, fix calendar, and drop duplicates
* Shift longitudes to \[-180, 180]
* Crop to Brazil/South America (optional)

All preprocessing is handled in `src/preprocessing.py`

---

## 🔎 Output Format

Each file is saved as:

```text
<source>_<experiment>_<member>_<table>_<variable>_<version>.zarr
```

Example:

```text
EC-Earth3_ssp585_r1i1p1f1_day_tasmax_gn_20220101.zarr
```

---

## ❓ Troubleshooting

* ❌ **ZarrError**: check write permissions or chunk overlap.
* ❌ **Missing variable**: check `variable_id` matches `table_id`.
* ❌ **Memory issues**: reduce thread count or chunk size.
* ❌ **Connection error**: try switching the catalog between AWS/Google.

---

## 👥 Authors

Developed by Galves, V. L. V.; Sancho, L.; da Fonseca Aguiar, L.; Esposte Coutinho, P.; Guida, A.; Cataldi, M. 2025.

Climate System Monitoring and Modeling Laboratory (LAMMOC), Federal Fluminense University (UFF), Brazil

---

## 📄 License

MIT License. See `LICENSE` file. -> check if this is correct for our case

---

## 🙏 Acknowledgments

* [Pangeo CMIP6 Catalog](https://pangeo-data.github.io/pangeo-cmip6-cloud/index.html)
* [Zarr](https://zarr.readthedocs.io/en/stable/)
* [Xarray](https://docs.xarray.dev/en/stable/)
* [Dask](https://docs.dask.org/en/stable/)



