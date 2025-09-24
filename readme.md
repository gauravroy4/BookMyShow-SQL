# Bookmyshow Database Schema Implementation

## Overview
This repository contains a normalized database schema implementation for a movie ticketing platform. The design follows strict normalization principles (1NF through BCNF) and provides the foundation for displaying theatre show schedules as described in the assignment.

## Key Components
- **bookmyshow_schema.md**: Complete documentation of database schema including:
  - Entity-attribute relationships
  - Normalization verification
  - Executable MySQL table creation statements
  - Comprehensive sample data with Marvel movies across multiple cities
  - Required query implementations

## Schema Structure
The implementation consists of three core tables:

1. **Theatre** - 5 sample theatres across Bangalore, Mumbai, and Delhi
2. **Movie** - 6 Marvel movie titles with accurate durations
3. **Shows** - 10 sample show entries spanning multiple dates and theatres

## Required Queries Implemented
- **P1**: Complete table creation statements with proper constraints
- **P2**: Query to list shows by theatre and date with chronological ordering
- **SHOW TABLES**: Diagnostic query to verify database structure

## Execution Instructions
All SQL statements in `bookmyshow_schema.md` are ready for direct execution in MySQL:
1. Create a new database: `CREATE DATABASE bookmyshow;`
2. Use the database: `USE bookmyshow;`
3. Execute all CREATE TABLE statements
4. Insert sample data using the provided INSERT statements
5. Run verification queries as needed

## Normalization Compliance
The schema has been verified to meet all normalization requirements:
- **1NF**: Atomic values with no repeating groups
- **2NF**: No partial dependencies
- **3NF**: No transitive dependencies
- **BCNF**: All determinants are candidate keys

This implementation satisfies all requirements specified in the assignment brief and is ready for submission.
