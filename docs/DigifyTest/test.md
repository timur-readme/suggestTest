---
title: Test
deprecated: false
hidden: false
metadata:
  robots: index
---
# DigiFi Formulas

DigiFi's formula language is a powerful tool for complex calculations.

## Basic Constructions

You can access variables within formulas by using their system name.

Example: borrower_first_name + borrower_last_name

## Operators

Basic operators include:
- Add: +
- Subtract: -
- Multiply: *
- Divide: /
- Equal: ==

## Functions

DigiFi includes many Excel-like functions:

Date Functions:
- DATE: Returns a full date
- DAY: Day of month  
- MONTH: Month number
- YEAR: Year from date

Math Functions:
- ABS: Absolute value
- AVERAGE: Average of arguments
- MAX: Maximum value
- MIN: Minimum value
- SUM: Add arguments

Text Functions:
- CONCAT: Combine text
- LEFT: Leftmost characters
- LEN: Character count
- LOWER: Convert lowercase
- UPPER: Convert uppercase

## System Fields

System fields can be referenced in formulas:
- Application ID
- Application Display ID  
- Application Product ID
- Application Status ID
- Application Borrower ID