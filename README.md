# Automotive Spare Parts Inventory, Purchasing, Sales and Vehicle Compatibility Management System

**Course project:** Oracle Database Development / PL/SQL Capstone  
**Database platform:** Oracle Database 21c  
**Project scope:** One automotive spare-parts shop

## Project purpose

This project will design and implement an Oracle 21c database to support a single automotive spare-parts shop. The planned system covers:

1. Spare-parts catalogue and categories.
2. Vehicle make/model compatibility.
3. Inventory and stock movements.
4. Supplier purchasing and goods receipt.
5. Customer sales.
6. Reporting, validation, auditing and security.

The Kaggle Auto Parts Dataset is the primary external source for catalogue, vehicle, category, seller/listing and compatibility information. Its records describe marketplace listings, not the actual inventory or completed transactions of the shop. Any shop stock, supplier, purchase and sales transactions created for testing must be clearly identified as demonstration data.

## Project identity

- Student: Mutabazi Rich
- Student ID: 28409
- Group: D
- Project short name: AutoPartsManagement
- PDB name: [TO BE DECIDED AND VERIFIED]
- GitHub repository: [PASTE REPOSITORY URL]

## Dataset and attribution

Source: QubdiData, **Auto Parts Dataset**, Kaggle  
URL: https://www.kaggle.com/datasets/qubdidata/auto-parts-dataset

The student reports that the Kaggle page specifies non-commercial use with attribution. Before publishing raw data in a public repository, verify the exact licence name and terms on the dataset page, and inspect the seller fields for personal or sensitive information. Keep the original downloaded archive unchanged locally.

## Important scope and data-integrity rules

- One shop only; no multi-branch functionality is required.
- Compatibility is based initially on vehicle make and model. Do not claim compatibility unless supported by a reliable source or clearly documented manual curation.
- Do not treat marketplace sellers as the shop's suppliers without evidence.
- Do not treat advertised listing prices as actual purchase or sale prices.
- Do not represent demonstration stock, purchases or sales as observations from Kaggle.
- Preserve raw source files unchanged. Perform cleaning in separate processed/staging copies.
- Final table design must be based on inspection, normalization and the lecturer's requirements.

## Repository map

See `docs/project_plan/repository_structure.md` for the planned folder layout and `docs/project_plan/phase_checklist.md` for the phase-by-phase work plan.

## How to use this starter pack

1. Fill in your identity placeholders.
2. Verify the dataset licence and attribution.
3. Review `data/dataset_card.md` and `docs/research/research_log.md`.
4. Create your GitHub repository using the lecturer's required naming convention.
5. Do not run setup scripts until your Oracle 21c CDB/PDB state, listener and privileges have been checked.
6. Complete each phase and commit the verified work.

## Academic integrity

This starter pack contains planning templates and preliminary project wording. It is not evidence that the database has been implemented or tested. Diagrams required to be drawn by the student must be created manually in draw.io, Lucidchart or Canva. Screenshots must come from the student's own Oracle 21c environment.
