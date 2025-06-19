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

```javascript
borrower_first_name + borrower_last_name
```

## Operators

| Operator | Symbol | Example |
| :### Text Functions

| Function | Description | Format | Example |
| :------- | :---------- | :----- | :------ |
| CONCAT | Combine text | CONCAT("text1", "text2", …) | CONCAT("apple", ", ", "orange") == "apple, orange" |
| LEFT | Leftmost characters | LEFT(value, num_chars) | LEFT("apple", 3) == "app" |
| LEN | Character count | LEN(value) | LEN("apple") == 5 |
| LOWER | Convert lowercase | LOWER("text") | LOWER("APPLE") == "apple" |
| UPPER | Convert uppercase | UPPER("text") | UPPER("convert THIS text") == "CONVERT THIS TEXT" |

---

### Table Functions

| Function | Description | Example |
| :------- | :---------- | :------ |
| TABLEAVG | Finds average of column | TABLEAVG(income_details, "income") |
| TABLESUM | Sums column values | TABLESUM(income_details, "income") |
| TABLECOUNT | Counts column rows | TABLECOUNT(income_details, "income") |
| TABLEMAX | Finds maximum of column | TABLEMAX(income_details, "income") |
| TABLEMIN | Finds minimum of column | TABLEMIN(income_details, "income") |

------- | :----- | :------ |
| Add | + | `a + b` |
| Subtract | - | `a - b` |
| Multiply | * | `a * b` |
| Divide | / | `a / b` |
| Equal | == | `a == b` |
| Greater Than | > | `a > b` |
| Logical And | && | `a && b` |
| Logical Or | \|\| | `a \|\| b` |

---

## Functions

### Date Functions

| Function | Description | Format | Example |
| :------- | :---------- | :----- | :------ |
| DATE | Returns a full date | DATE(year, month, day) | DATE(1980, 4, 23) |
| DAY | Day of month | DAY("MM/DD/YYYY") | DAY("12/25/2008") |
| MONTH | Month number | MONTH("MM/DD/YYYY") | MONTH("12/25/2008") |
| YEAR | Year from date | YEAR("MM/DD/YYYY") | YEAR("7/5/2008") |

### Logical Functions

| Function | Description | Format | Example |
| :------- | :---------- | :----- | :------ |
| AND | Returns TRUE if all arguments are TRUE | AND(logical1, logical2, …) | AND(1==1, 2==2) == true |
| IF | Performs logical test | IF(logical_test, value_if_true, value_if_false) | IF(3>2, "bigger", "smaller") == "bigger" |
| INCLUDES | Checks if text is in array | INCLUDES("text", ["test_text1", "test_text2", …]) | INCLUDES("apple", ["orange", "banana", "apple"]) == true |
| OR | Returns TRUE if any argument is TRUE | OR(logical1, logical2, …) | OR(1==2, 2==2) == true |

| Function | Description | Format | Example |
| :------- | :---------- | :----- | :------ |
| ABS | Absolute value | ABS(number) | ABS(-3) == 3 |
| AVERAGE | Average of arguments | AVERAGE(number1, number2, …) | AVERAGE(1,2,3,4) == 2.5 |
| MAX | Maximum value | MAX(value1, value2, …) | MAX(12, 24, 13, 82) == 92 |
| MIN | Minimum value | MIN(value1, value2, ...) | MIN(12, 24, 13, 82) == 1 |
| SUM | Add arguments | SUM(number1, number2, ...) | SUM(10, 20, 11, 14) == 55 |

Text Functions:
- CONCAT: Combine text
- LEFT: Leftmost characters
- LEN: Character count
- LOWER: Convert lowercase
- UPPER: Convert uppercase

## System Fields

System fields can be referenced as follows:

| System Field | Reference |
| :----------- | :-------- |
| Application ID | $application_id |
| Application Display ID | $application_display_id |
| Application Product ID | $application_product_id |
| Application Status ID | $application_status_id |
| Application Borrower ID | $application_borrower_id |