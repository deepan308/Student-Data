# Student Management System

A lightweight single-page web application for practicing **manual testing** skills—such as form validation, CRUD operations, search/filtering, and UI checks—supplemented lightly with AI tools to speed up test design and documentation.

---

## 1. Application Features

- **Add Student Form**
  - `Student Name *` (Required)
  - `Email *` (Required)
  - `Phone Number` (Optional)
  - `Course *` (Required)
- **Form Controls:** `Add Student` and `Clear` buttons
- **Student Records Table:** Displays `Name`, `Email`, `Phone`, `Course`, and `Actions` (shows *"No student records available."* when empty)
- **Search Bar:** Filters records by name, email, or course

---

## 2. Manual Testing Checklist

Execute these core test scenarios directly in the browser and record **Actual Result** vs. **Expected Result**.

| ID | Module | Test Scenario | Expected Result |
| :--- | :--- | :--- | :--- |
| TC-01 | Add Student | Submit form with all valid fields filled. | Record appears in the Student Records table; empty-state message disappears. |
| TC-02 | Validation | Submit with required fields (`Name`, `Email`, `Course`) blank. | Submission is blocked and appropriate validation message/highlight is shown. |
| TC-03 | Validation | Submit with optional `Phone Number` left blank. | Student record is added successfully without error. |
| TC-04 | Validation | Enter an invalid email format (e.g., `abc@` or `test.com`). | Form rejects invalid email format. |
| TC-05 | Clear Button | Fill in all fields and click `Clear`. | All input fields reset to empty without adding a record. |
| TC-06 | Search | Search by partial name, email, or course (case-insensitive). | Only matching student records are displayed. |
| TC-07 | Edge Cases | Enter special characters, leading/trailing spaces, or very long strings. | App handles input gracefully without breaking layout or executing scripts (XSS). |
| TC-08 | Persistence | Add a student and refresh the browser page. | Verify whether data persists (e.g., via `localStorage`) or clears as expected. |

---

## 3. How to Use AI Slightly (Human-in-the-Loop)

AI should **assist** your thinking—not replace executing tests, verifying UI behavior, or making final bug decisions.

- **Brainstorm:** Ask AI to suggest extra edge cases or negative test data you might have missed.
- **Format:** Turn rough testing notes into structured bug reports (Steps to Reproduce, Expected vs. Actual).
- **Review:** Verify every AI-generated test case against the actual app before executing it.

### Sample AI Prompts

```text
# 1. Generate boundary & negative test data
"Give me 5 valid and 5 invalid email/phone inputs to manually test a Student Management form."

# 2. Polish a bug report
"Rewrite these notes into a concise QA bug report with Title, Severity, Steps to Reproduce, Expected, and Actual:
[paste your raw observation here]"

# 3. Expand test coverage
"List 5 exploratory test ideas for a search bar that filters by name, email, or course."
