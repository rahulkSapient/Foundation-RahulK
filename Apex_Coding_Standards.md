# Apex Coding Standards

- Use clear, descriptive names for classes, methods, and variables.
- Apply `with sharing` by default unless there is a documented reason otherwise.
- Write bulk-safe code; never place SOQL queries or DML statements inside loops.
- Enforce CRUD and field-level security before querying or updating data.
- Use bind variables in SOQL and validate external input.
- Handle exceptions explicitly and return safe, meaningful error messages.
- Avoid hard-coded IDs, secrets, and configuration values.
- Keep methods small and focused on one responsibility.
- Write tests for success, error, bulk, and security scenarios.
- Use `System.assert` statements that verify meaningful outcomes.