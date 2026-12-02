# Phase 0 Project Proposal — Draft

**Title:** Automotive Spare Parts Inventory, Purchasing, Sales and Vehicle Compatibility Management System  
**Student:** [YOUR FULL NAME]  
**Student ID:** [YOUR STUDENT ID]  
**Group:** [YOUR GROUP]  
**Course:** [COURSE NAME]  
**Instructor:** [INSTRUCTOR NAME]

## 1. Problem Statement

Automotive spare-parts shops manage a wide variety of products, suppliers, stock quantities, purchases and customer sales. When these activities are recorded using disconnected spreadsheets or manual methods, maintaining accurate stock information and tracking transactions can become difficult.

A further challenge is identifying spare parts compatible with particular vehicle makes and models. Incorrect part identification can result in unsuitable purchases, returns, wasted time and customer dissatisfaction.

This project proposes a centralized Oracle Database 21c system for a single automotive spare-parts shop. The system will organize catalogue and vehicle compatibility information, manage shop inventory, record supplier purchases and customer sales, and provide reports to support stock and sales decisions.

**Evidence to add:** Cite the two research papers and industry report after reading them. Do not present general observations as measured facts about every shop.

## 2. Proposed Solution

The proposed system will use a normalized Oracle relational database and PL/SQL business logic. It will provide:
- Spare-parts catalogue and category management.
- Vehicle make/model compatibility lookup.
- Inventory quantity and stock-movement tracking.
- Supplier and purchasing records.
- Customer sales and sale details.
- Low-stock reporting and sales analytics.
- Validation, audit logging and access control.

The Kaggle source contains marketplace listings and compatibility information. It does not contain the shop's actual stock quantities or completed shop purchases/sales. Such operational records used for demonstrations and tests will be clearly labelled as demonstration data.

## 3. Beneficiaries

- Shop owner/manager: improved visibility of inventory, purchases and sales.
- Inventory clerk: more organized stock records and stock movement history.
- Sales attendant: easier lookup of parts associated with a vehicle make/model.
- Purchasing staff: better information for replenishment decisions.
- Customers: reduced risk of selecting an incompatible part, where compatibility data is available and verified.

## 4. Main Objective

To design and implement an Oracle Database 21c-based automotive spare-parts management system integrating inventory, purchasing, sales and vehicle compatibility to support stock control and shop operations.

## 5. Specific Objectives

1. Design a normalized relational database for spare-parts catalogue, categories, vehicles, compatibility, suppliers, purchases and sales.
2. Implement inventory control mechanisms that update stock quantities when purchases and sales are processed.
3. Develop a vehicle compatibility lookup for spare parts associated with particular vehicle makes and models.
4. Develop PL/SQL procedures, functions, packages and triggers to automate transactions, enforce business rules and maintain audit records.
5. Implement analytical queries and reports for sales patterns, popular products and stock replenishment requirements.

## 6. Data Source

QubdiData, *Auto Parts Dataset*, Kaggle:
https://www.kaggle.com/datasets/qubdidata/auto-parts-dataset

The dataset contains related CSV files for listings, compatibility, vehicles, categories, sellers, statuses and vehicle types. The exact licence name and redistribution terms must be recorded from Kaggle. The student reports non-commercial use with attribution; this must be verified and cited accurately.

## 7. Planned Database Components

Preliminary entities include parts/listings, categories, vehicles, vehicle compatibility, shop suppliers, purchases, purchase details, sales, sale details, stock movements, holidays and audit records. Final entities, keys and attributes will be determined from Phase II normalization and the actual business process.

## 8. Planned PL/SQL Features

- Procedures to receive purchases and process sales.
- Functions to calculate sale totals and available stock.
- A package to group inventory and sales operations.
- Explicit cursor processing for inventory/reorder checks.
- Analytic/window-function queries for ranking and sales trends.
- Triggers and audit logging, including the lecturer's weekday/public-holiday restrictions.

## 9. Innovation

Proposed innovation: [SELECT AFTER CORE DATABASE WORKS — Oracle APEX is a candidate]. The innovation must connect to the live Oracle database, use actual project data and leave business rules in PL/SQL.

## 10. References

Complete the APA reference list in `docs/research/research_log.md` after reading each source. This is a draft, not yet ready for submission.
