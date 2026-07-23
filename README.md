# Chocolate Sales — Power BI Report

An interactive Power BI report analyzing chocolate sales performance across products, regions, and sales teams, built from a sample shipment dataset (Jan 2023 – Oct 2024).

## Overview

This report explores ~7,900 chocolate shipment records to answer questions like:
- Which regions and products drive the most revenue and profit?
- How is the sales team performing, individually and by team?
- What does the sales trend look like across categories and months?

## Data Model

Built as a star schema with one fact table and four dimension tables:

- **Shipment** (fact) — individual shipment records: date, amount, boxes, order status, and foreign keys to product, geography, and salesperson
- **Product** — product name, category (Bars / Bites / Other), cost per box
- **Location** — country, region (APAC / Americas / Europe)
- **People** — salesperson name, team (Yummies / Delish / Jucies / Tempo)
- **Calendar** — full date table (marked as an official Date Table for time-intelligence support)

Relationships: `Shipment` connects to each dimension table in a one-to-many relationship (dimension = "one" side, `Shipment` = "many" side).

## Data Preparation

Basic cleanup done in Power Query: corrected column data types (e.g., Calendar Year set to Whole Number, SPID checked as Text on both sides of the relationship to match keys) and removed a stray/unused column. No deeper transformation pass (blank-row removal, trimming, renaming) was done beyond this.

## Measures

Core DAX measures, kept in a dedicated `_Measures` table:

- `Total Sales`, `Total Boxes`
- `Total Cost`, `Total Profit`, `Profit Margin %`

Time-intelligence measures (YoY, YTD, MTD) were explored but not included in the final report — kept out by choice to keep the report simple.

## Report Pages

**1. Sales Overview**
KPI cards (Total Sales, Total Profit, Profit Margin %, Total Boxes), sales by region, sales by month, with slicers for Year, Category, and Team.

**2. Product Analysis**
Product-level breakdown table (sales, boxes, profit margin) sorted by top performers, plus sales by category.

**3. Sales Team**
Sales by individual salesperson and by team, sorted to highlight top performers.

All pages share a consistent neutral background, title style, and slicer panel.

## Data Source

Sample chocolate sales dataset — shipment records spanning January 2023 through October 2024.

## Tools

- Power BI Desktop (Power Query for basic cleanup, DAX for measures, Report view for visuals)
