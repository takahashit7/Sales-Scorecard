# README - SLS Scorecard Raw

---

## Overview (English)

This notebook, "SLS Scorecard Raw," is designed for extracting and aggregating POS (Point of Sale) and SF (Sales Force) data for business scorecard analysis. It processes and removes duplicate data at various granularities, and aggregates sales and field metrics by customer attributes and product categories over specified periods.

### Key Features
* POS Data: Aggregates by day, week, and month, generating sales values for each customer, category, and manufacturer.
* SF Data: Aggregates field metrics like facings and shelf shares by store, period, category, and manufacturer.
* Parameterization: Time period, fiscal year, customer segments, and product categories are adjustable via notebook parameters.

Customize the queries and parameters to fit your analytical needs and generate flexible scorecards.

---

## 概要と使い方 (日本語)

このノートブック「SLS Scorecard Raw」は、営業スコアカード作成のため、POSおよびSFデータの集計・抽出処理をまとめています。データの粒度ごとに重複除去や事前集計を行い、指定した期間や顧客属性・商品区分に基づいたレポートを作成可能です。

### 主な内容
* POSデータ：日次・週次・月次単位で集計し、顧客／カテゴリ／メーカー別の売上額を算出します。
* SFデータ：営業現場指標（フェイシング数、陳列量等）を店舗・期間・カテゴリ・メーカー毎に集計処理します。
* パラメータ設定：集計期間や決算年度、顧客・商品区分などをノートブックパラメータとして可変指定可能です。

分析ニーズに応じてパラメータやSQLロジックを調整し、柔軟な営業スコアカード作成に活用してください。

---

## Useful Notebook Links
- [Parameters setting cell](#cell-d8ea2f68-33ab-4b54-a5e4-4de5e9efe4e8)
- [POS Aggregation Logic](#cell-3b2dde69-2d01-4804-9be8-ead048b3abf1)
- [SF Aggregation Logic](#cell-9e735748-e540-4c37-9d6f-1d2f33c73554)

---

## Asset Links
- [Open README.md file](#file-145737971648525)
- [View SLS Scorecard Raw notebook](#notebook-145737971648508)
