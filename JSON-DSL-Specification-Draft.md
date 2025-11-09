## 1. Overview

This document specifies the syntax and semantics for a JSON-based Domain-Specific Language (DSL) designed to represent decision tables. The DSL is intended to be human-readable, platform-independent, and easily parsable by a decision engine. It provides a structured way to define inputs (conditions), outputs (conclusions), and the logical rules that connect them.

The primary design goals are:
*   **Clarity:** The structure should be self-documenting and easy for both developers and business analysts to understand.
*   **Explicitness:** All components, including data types and logical operators, are explicitly defined to reduce ambiguity and prevent parsing errors.
*   **Validation:** The structure is designed to be easily validated against a formal schema (like a JSON Schema).
*   **Conciseness:** The DSL avoids unnecessary repetition to keep the file size manageable and improve readability.

## 2. File Format & Root Object

A decision table is represented as a single JSON object. The file encoding must be UTF-8.

The root object is named `decisionTable` and contains all other elements of the specification.

```json
{
  "decisionTable": {
    // Top-level properties defined below
  }
}
```

## 3. Top-Level Properties

The `decisionTable` object has the following properties:

| Property      | Type   | Required? | Description                                                                                              |
|---------------|--------|-----------|----------------------------------------------------------------------------------------------------------|
| `name`        | String | Yes       | A unique, machine-readable identifier for the decision table (e.g., `loanEligibilityCheck`).              |
| `description` | String | No        | A human-readable explanation of the table's purpose.                                                     |
| `policies`    | Object | Yes       | An object defining the execution behavior of the table. See Section 4.                                     |
| `columns`     | Array  | Yes       | An array of objects defining the schema for each column in the table. See Section 5.                       |
| `rules`       | Array  | Yes       | An array of rule objects, where each object represents a row in the decision table. See Section 6.       |
| `defaultRule` | Object | No        | A rule object that defines the outcome when no other rule matches. See Section 7.                      |

## 4. The `policies` Object

The `policies` object defines how the decision engine should behave.

| Property      | Type   | Allowed Values                     | Description                                                                                                                              |
|---------------|--------|------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| `matchPolicy` | String | `FIRST`, `ALL`, `UNIQUE`           | **`FIRST`**: Returns the conclusion from the first matching rule. **`ALL`**: Returns conclusions from all matching rules. **`UNIQUE`**: Expects exactly one rule to match; throws an error otherwise. |
| `noMatchPolicy` | String | `RETURN_DEFAULT`, `THROW_ERROR` | **`RETURN_DEFAULT`**: Executes the `defaultRule`. **`THROW_ERROR`**: Throws an error if no rule matches and no `defaultRule` is defined. |

## 5. The `columns` Array

The `columns` array defines the structure of the table, with each object in the array representing a column. The order of these objects is critical as it dictates the order of values in the `rules`.

| Property   | Type   | Required? | Description                                                                                                         |
|------------|--------|-----------|---------------------------------------------------------------------------------------------------------------------|
| `name`     | String | Yes       | A unique, machine-readable identifier for the column (e.g., `creditScore`).                                           |
| `label`    | String | No        | A human-readable name for the column (e.g., "Credit Score").                                                          |
| `type`     | String | Yes       | The role of the column. Allowed values: `CONDITION`, `CONCLUSION`, `METADATA`.                                        |
| `dataType` | String | Yes       | The data type of the column's values. See Section 8 for a list of supported data types.                             |

## 6. The `rules` Array

Each object in the `rules` array represents a single row or rule.

| Property      | Type   | Required? | Description                                                                                                                                                                 |
|---------------|--------|-----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `id`          | String | No        | A unique identifier for the rule (e.g., `rule-001`). Recommended for traceability.                                                                                            |
| `description` | String | No        | A human-readable explanation of the rule's logic.                                                                                                                           |
| `when`        | Array  | Yes       | An array of condition cells. The order **must** correspond to the columns defined with `type: "CONDITION"`. Each cell is an object containing an `operator` and a `value`.     |
| `then`        | Array  | Yes       | An array of conclusion cells. The order **must** correspond to the columns defined with `type: "CONCLUSION"` and `type: "METADATA"`. Each cell is a direct value.           |

A **"don't care"** condition in the `when` array can be represented by `null` or an empty object `{}`.

## 7. The `defaultRule` Object

The `defaultRule` object provides a fallback result. Its structure is a simplified version of a rule object.

| Property      | Type   | Required? | Description                                                                                                                                |
|---------------|--------|-----------|--------------------------------------------------------------------------------------------------------------------------------------------|
| `description` | String | No        | A comment explaining why this default is triggered.                                                                                          |
| `then`        | Array  | Yes       | An array of conclusion values, corresponding to `CONCLUSION` and `METADATA` columns, to be returned when no other rule matches.            |

## 8. Supported Data Types (`dataType`)

| `dataType`      | JSON Representation         | Description                                                        |
|-----------------|-----------------------------|--------------------------------------------------------------------|
| `STRING`        | String                      | A sequence of characters.                                          |
| `INTEGER`       | Number (no decimal)         | A whole number.                                                    |
| `DECIMAL`       | Number                      | A number with a fractional part.                                   |
| `BOOLEAN`       | `true` or `false`           | A binary true/false value.                                         |
| `DATE`          | String (ISO 8601: YYYY-MM-DD) | A specific date.                                                   |
| `DATETIME`      | String (ISO 8601)           | A specific date and time, optionally with timezone.                |
| `LIST_STRING`   | Array of Strings            | An ordered collection of strings.                                  |
| `LIST_INTEGER`  | Array of Numbers            | An ordered collection of integers.                                 |

## 9. Supported Operators

Operators are specified in the `when` cells of a rule. The engine must validate that the operator is compatible with the column's `dataType`.

| `operator`           | Applicable `dataType`s                | Description                                        |
|----------------------|---------------------------------------|----------------------------------------------------|
| `equal`              | All                                   | `value` is equal to the input.                     |
| `notEqual`           | All                                   | `value` is not equal to the input.                 |
| `greaterThan`        | `INTEGER`, `DECIMAL`, `DATE`, `DATETIME` | Input is greater than `value`.                       |
| `lessThan`           | `INTEGER`, `DECIMAL`, `DATE`, `DATETIME` | Input is less than `value`.                        |
| `greaterThanOrEqual` | `INTEGER`, `DECIMAL`, `DATE`, `DATETIME` | Input is greater than or equal to `value`.         |
| `lessThanOrEqual`    | `INTEGER`, `DECIMAL`, `DATE`, `DATETIME` | Input is less than or equal to `value`.            |
| `in`                 | `STRING`, `INTEGER`                   | Input is present in the `value` array.             |
| `notIn`              | `STRING`, `INTEGER`                   | Input is not present in the `value` array.         |
| `matchesRegex`       | `STRING`                              | Input matches the regular expression in `value`. |
| `isNull`             | All                                   | Input is null. The `value` property should be `true`. |
| `isNotNull`          | All                                   | Input is not null. The `value` property should be `true`. |


## 10. Complete Example

This example defines a decision table for a simplified loan approval process.

```json
{
  "decisionTable": {
    "name": "loanEligibilityCheck",
    "description": "Determines loan eligibility and interest rate based on credit score and debt-to-income ratio.",
    "policies": {
      "matchPolicy": "FIRST",
      "noMatchPolicy": "RETURN_DEFAULT"
    },
    "columns": [
      { "name": "creditScore", "label": "Credit Score", "type": "CONDITION", "dataType": "INTEGER" },
      { "name": "dtiRatio", "label": "Debt-to-Income Ratio", "type": "CONDITION", "dataType": "DECIMAL" },
      { "name": "customerCategory", "label": "Customer Category", "type": "CONDITION", "dataType": "STRING" },
      { "name": "isApproved", "label": "Is Approved?", "type": "CONCLUSION", "dataType": "BOOLEAN" },
      { "name": "interestRate", "label": "Interest Rate (%)", "type": "CONCLUSION", "dataType": "DECIMAL" },
      { "name": "ruleId", "label": "Matched Rule ID", "type": "METADATA", "dataType": "STRING" }
    ],
    "rules": [
      {
        "id": "rule-001-premium",
        "description": "Excellent credit score and low DTI for premium customers.",
        "when": [
          { "operator": "greaterThanOrEqual", "value": 780 },
          { "operator": "lessThan", "value": 0.30 },
          { "operator": "in", "value": ["PREMIUM", "VIP"] }
        ],
        "then": [ true, 3.5, "rule-001-premium" ]
      },
      {
        "id": "rule-002-good",
        "description": "Good credit score and acceptable DTI.",
        "when": [
          { "operator": "greaterThanOrEqual", "value": 700 },
          { "operator": "lessThanOrEqual", "value": 0.40 },
          {} 
        ],
        "then": [ true, 4.8, "rule-002-good" ]
      },
      {
        "id": "rule-003-fair",
        "description": "Fair credit score requires a very low DTI.",
        "when": [
          { "operator": "greaterThanOrEqual", "value": 640 },
          { "operator": "lessThan", "value": 0.35 },
          {}
        ],
        "then": [ true, 6.2, "rule-003-fair" ]
      },
      {
        "id": "rule-004-high-risk",
        "description": "High DTI leads to rejection.",
        "when": [
          {},
          { "operator": "greaterThanOrEqual", "value": 0.50 },
          {}
        ],
        "then": [ false, null, "rule-004-high-risk" ]
      }
    ],
    "defaultRule": {
      "description": "Default rejection for all other cases.",
      "then": [ false, null, "default-rejection" ]
    }
  }
}
```

Visualize:

|                        | <center>**conditions**</center>    |                                            |                                        | <center>**conclusions & metadata**</center> |                                         |                                        |
| :--------------------- | :--------------------------------- | :----------------------------------------- | :------------------------------------- | :------------------------------------------ | :-------------------------------------- | :------------------------------------- |
| **rule identifier**    | **credit score** <br/> `[integer]` | **debt-to-income ratio** <br/> `[decimal]` | **customer category** <br/> `[string]` | **is approved?** <br/> `[boolean]`          | **interest rate (%)** <br/> `[decimal]` | **matched rule id** <br/> `[metadata]` |
| **rule-001-premium**   | `>= 780`                           | `< 0.30`                                   | `IN ["PREMIUM", "VIP"]`                | **true**                                    | **3.5**                                 | `rule-001-premium`                     |
| **rule-002-good**      | `>= 700`                           | `<= 0.40`                                  | -                                      | **true**                                    | **4.8**                                 | `rule-002-good`                        |
| **rule-003-fair**      | `>= 640`                           | `< 0.35`                                   | -                                      | **true**                                    | **6.2**                                 | `rule-003-fair`                        |
| **rule-004-high-risk** | -                                  | `>= 0.50`                                  | -                                      | **false**                                   | **null**                                | `rule-004-high-risk`                   |
| **default-rejection**  | -                                  | -                                          | -                                      | **false**                                   | **null**                                | `default-rejection`                    |

