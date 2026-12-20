# Student Management System

A lightweight single-page web application for practicing **manual testing** skills—such as form validation, CRUD operations, search/filtering, negative testing, and UI checks—supplemented lightly with AI tools to speed up test case creation, scenario brainstorming, and bug report writing.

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
- **AI-Assisted Testing:**
  - **Bug Report Writing:** Turn rough testing observations into structured bug reports (Title, Severity, Steps to Reproduce, Expected vs. Actual).
  - **Test Case & Scenario Creation:** Generate positive, negative, boundary, and end-to-end test cases and scenarios.

---

## 2. Manual Testing Checklist (Positive & Core)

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

## 3. Negative Testing Checklist

Test how the application handles invalid, unexpected, or abusive inputs to ensure it fails gracefully without crashing or storing corrupt data.

| ID | Module | Negative Test Scenario | Expected Result |
| :--- | :--- | :--- | :--- |
| NT-01 | Required Fields | Enter only spaces (`   `) in `Student Name` or `Course` and submit. | Whitespace is trimmed; submission is blocked with a validation message. |
| NT-02 | Email Format | Enter invalid emails: `user@`, `@domain.com`, `user name@mail.com`, `user@domain`. | Form rejects
