# Welcome to the Skill-Radar wiki!

fdfd

# General Guidelines for Naming

- Avoid Abbreviations and Acronyms:
Only use abbreviations that are well-known within the organization or domain.
Avoid cryptic or overly shortened names (e.g., use CustomerAddress instead of CustAddr).

- Use Singular Names for Tables:
Table names typically represent a single entity (e.g., Customer, Order, Invoice).
This makes it easier to understand the purpose of the table and aligns with object-oriented paradigms.

- Using snake_case

- Use Descriptive Column Names:
Avoid generic names like data or value.
Example: Use birth_date instead of date.

- Prefix with Table Context:
For foreign keys or references, prefix the column with the table name or a logical abbreviation.
Example: Use customer_id in the Order table to reference the Customer table.

- No Repetition of Table Name:
Avoid repeating the table name in every column.
Example: In the Customer table, use id and name instead of customer_id and customer_name.

- Boolean Columns:
Use is_ or has_ prefixes for boolean attributes.
Example: is_active, has_discount.

- Consistent Data Types:
Use similar names for similar data types or concepts across tables.
Example: Always use created_at and updated_at for timestamps.

- No Ambiguous Synonyms:
Avoid using multiple words that mean the same thing (e.g., address and location).
