# Final-Project: Housing Price Analysis in Rust

Final project for DS210 (Programming for Data Science) at Boston University. A Rust program that analyzes a Kaggle housing dataset to find patterns in what drives housing prices. This was my first project on GitHub.

## What It Does

- **Loads the data** ([`src/data_loader.rs`](src/data_loader.rs)): reads [`data/house.csv`](data/house.csv) (about 4,300 homes, with bedroom count, net square meters, distance to the city center and metro, floor, age, and price) into typed `HouseRecord` structs.
- **Analyzes it** ([`src/data_analysis.rs`](src/data_analysis.rs)): computes summary statistics, price per square meter, and the correlation between price and living area.
- **Visualizes it** ([`src/visualization.rs`](src/visualization.rs)): draws histograms, such as the price distribution, with the `plotters` crate.
- **Tests it** ([`src/tests.rs`](src/tests.rs)): unit tests check the statistics and correlation functions on small datasets with known answers.

**Result:** price and living area have a correlation of 0.68, and the average home costs about 1,414 per square meter.

More detail is in [`Final Project Writeup.pdf`](Final%20Project%20Writeup.pdf).

## How to Run

Requires [Rust](https://www.rust-lang.org/tools/install).

```bash
cargo run    # run the analysis
cargo test   # run the unit tests
```
