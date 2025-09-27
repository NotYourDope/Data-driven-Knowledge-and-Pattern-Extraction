# Unveiling Regional Patterns in the Global Spice Market

## Overview

This project applies a structured data science workflow (CRISP‑DM) to analyze global spice trade and per‑capita consumption. It includes data cleaning and feature engineering, exploratory analysis, and a univariate ARIMA forecast for European per‑capita consumption (2013–2023, forecast to 2026).

**Core questions**

* What is the spice trade balance of Europe vs. India and China?
* How does per‑capita consumption compare across these regions?
* Which European countries consume the most per capita?
* Which spices are most/least consumed per capita in Europe?
* Can we forecast European per‑capita consumption?

## Key Findings (high level)

* Europe shows a persistent negative trade balance (net importer), while India and China maintain surpluses.
* European per‑capita consumption trends upward; ARIMA(1,1,1) forecasts modest increases through 2026.
* Balkan countries lead European per‑capita consumption.
* Consumption is concentrated in a small set of spices; many remain niche.

## Data

* Large, multi‑country dataset on spice imports/exports, production, and consumption.
* Project augments data with a **Region** mapping and **Population** by country‑year to compute per‑capita metrics.
* Study window for core analysis: **2013–2023** (best completeness for Europe).

## Methods

**CRISP‑DM** phases used:

* Data Understanding – schema audit, type checks, missingness, outliers.
* Data Preparation – column pruning, region mapping, population join, filtering to Europe and 2013–2023.
* Modeling – ARIMA(1,1,1) on European per‑capita consumption; diagnostics (ADF, Ljung‑Box, JB, heteroskedasticity) for adequacy.

## Limitations

* Pre‑2013 records contain sizable gaps for several regions; core analysis focuses on 2013–2023.
* Forecast horizon is short and univariate; exogenous shocks (supply chains, climate, policy) are not modeled.

## Authors

* Vaag Mkrtchyan – data analysis, modeling
* Pedro Conceição – data preparation, EDA
* Ricardo Mororó – methodology, report
