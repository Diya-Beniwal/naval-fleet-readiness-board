
# Data Dictionary

This document describes the datasets used in the Naval Fleet Readiness Board.

All records are synthetic and created for educational and analytical purposes.

## Planned Datasets

### 1. Fleet Register
Stores the basic information of each fictional ship.

### 2. Maintenance Logs
Stores maintenance activities and their scheduled and actual completion dates.

### 3. Readiness History
Stores periodic readiness assessments for each ship.

### 4. Deployment Logs
Stores deployment periods and their associated ship IDs.

## Relationships

All four datasets will be connected using Ship_ID.

- Fleet Register: One record per ship.
- Maintenance Logs: Multiple records per ship.
- Readiness History: Multiple assessment records per ship.
- Deployment Logs: Multiple deployment records per ship.

Detailed column definitions, data types and valid values will be added before data generation.
