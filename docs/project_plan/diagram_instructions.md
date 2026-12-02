# Student-Created Diagrams — Guidance

The lecturer requires you to draw diagrams manually. Do not import AI-generated Mermaid, XML, PlantUML or copied diagrams.

## Phase I business-process diagram
Recommended process: supplier purchase is received, checked, recorded and added to stock; later a customer sale is checked, recorded and deducted from stock.

Suggested swimlanes:
- Supplier
- Purchasing/receiving staff
- Inventory clerk
- Sales attendant
- Customer
- Database/system

Draw the actual shapes yourself. Include start/end events, tasks, decisions, alternative paths and data-touching activities. Mark create/update/retrieve/delete/archive operations and explain the information created or used.

## Phase II ERD
Use crow's-foot notation. Show entities, primary keys, foreign keys, cardinality and optionality at both ends. Resolve every many-to-many relationship with a junction table. Derive the final entities from the actual inspected data and business requirements.

## Phase VII data-pipeline diagram
Show source data, quality assessment, normalization/design, PDB/tablespaces, staging/cleaning/loading, PL/SQL logic, rules/auditing, innovation connection and final outputs.

Keep editable source files and export PDFs/PNGs for submission.
