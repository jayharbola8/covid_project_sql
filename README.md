# 🦠 COVID-19 Data Exploration (SQL)

A SQL portfolio project analyzing global COVID-19 data — infection rates, mortality trends, and vaccination progress — using **SQL Server**.

## 📌 What This Covers

- Total cases vs. total deaths (death percentage by country)
- Total cases vs. population (percentage of population infected)
- Countries with the highest infection rate relative to population
- Countries and continents with the highest death counts
- Global daily case/death totals
- Rolling vaccination totals per country using **window functions**
- Reusable **CTEs**, **temp tables**, and a **SQL view** for downstream visualization

## 🛠️ Techniques Used

- Joins across `CovidDeaths` and `CovidVaccinations` tables
- Window functions (`SUM() OVER (PARTITION BY ...)`)
- Common Table Expressions (CTEs)
- Temporary tables
- Views for reusable reporting queries
- Type casting and aggregate functions

## 📂 Files

- [`COVID Portfolio Project - Data Exploration.sql`](<COVID Portfolio Project - Data Exploration.sql>) — full set of exploratory queries, in order from basic aggregates to advanced window-function analysis

## 📊 Dataset

Based on the public [Our World in Data COVID-19 dataset](https://ourworldindata.org/covid-deaths), split into `CovidDeaths` and `CovidVaccinations` tables.

## 🧰 Tech Stack

![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=for-the-badge&logo=microsoft-sql-server&logoColor=white)
