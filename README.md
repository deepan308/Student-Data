<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>README — Student Management System (Manual & AI-Assisted Testing)</title>
  <style>
    :root {
      --primary: #1a5276;
      --bg: #f4f6f9;
      --card: #ffffff;
      --text: #2c3e50;
      --muted: #5f6c7b;
      --border: #dfe6e9;
      --accent: #eaf2f8;
      --code-bg: #1e272e;
      --code-text: #f5f6fa;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Oxygen, Ubuntu, sans-serif;
      background-color: var(--bg);
      color: var(--text);
      line-height: 1.6;
      padding: 2rem 1rem;
    }

    .container {
      max-width: 900px;
      margin: 0 auto;
      background: var(--card);
      border-radius: 10px;
      padding: 2.5rem;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.06);
    }

    h1 {
      color: var(--primary);
      font-size: 2rem;
      margin-bottom: 0.4rem;
    }

    .subtitle {
      color: var(--muted);
      font-size: 1.05rem;
      margin-bottom: 1.5rem;
      border-bottom: 2px solid var(--border);
      padding-bottom: 1rem;
    }

    h2 {
      color: var(--primary);
      font-size: 1.35rem;
      margin: 2rem 0 0.75rem;
      padding-bottom: 0.3rem;
      border-bottom: 1px solid var(--border);
    }

    h3 {
      font-size: 1.05rem;
      margin: 1.2rem 0 0.5rem;
      color: #34495e;
    }

    p {
      margin-bottom: 0.85rem;
    }

    ul, ol {
      margin: 0.5rem 0 1rem 1.5rem;
    }

    li {
      margin-bottom: 0.35rem;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      margin: 1rem 0 1.5rem;
      font-size: 0.95rem;
    }

    th, td {
      border: 1px solid var(--border);
      padding: 0.65rem 0.8rem;
      text-align: left;
    }

    th {
      background-color: var(--accent);
      color: var(--primary);
      font-weight: 600;
    }

    .callout {
      background: var(--accent);
      border-left: 4px solid var(--primary);
      padding: 1rem 1.2rem;
      border-radius: 4px;
      margin: 1rem 0;
    }

    pre {
      background: var(--code-bg);
      color: var(--code-text);
      padding: 1rem;
      border-radius: 6px;
      overflow-x: auto;
      font-size: 0.9rem;
      margin: 0.75rem 0 1.25rem;
    }

    code {
      font-family: "Consolas", "Courier New", monospace;
    }

    .badge {
      display: inline-block;
      padding: 0.15rem 0.5rem;
      font-size: 0.78rem;
      font-weight: 600;
      border-radius: 4px;
      background: var(--accent);
      color: var(--primary);
      margin-right: 0.3rem;
    }

    footer {
      margin-top: 2.5rem;
      padding-top: 1rem;
      border-top: 1px solid var(--border);
      color: var(--muted);
      font-size: 0.88rem;
      text-align: center;
    }
  </style>
</head>
<body>
  <main class="container">
    <h1>Student Management System</h1>
    <p class="subtitle">
      README &amp; Testing Guide for Manual Testing Practice (with Light AI Assistance)
    </p>

    <div class="callout">
      <strong>Overview:</strong> This is a lightweight single-page web application designed for practicing core <strong>manual testing</strong> skills—such as form validation, CRUD operations, search/filtering, and UI checks—supplemented lightly with AI tools to speed up test design and documentation.
    </div>

    <h2>1. Application Features</h2>
    <ul>
      <li><strong>Add Student Form:</strong>
        <ul>
          <li><code>Student Name *</code> (Required)</li>
          <li><code>Email *</code> (Required)</li>
          <li><code>Phone Number</code> (Optional)</li>
          <li><code>Course *</code> (Required)</li>
        </ul>
      </li>
      <li><strong>Form Controls:</strong> <code>Add Student</code> and <code>Clear</code> buttons.</li>
      <li><strong>Student Records Table:</strong> Displays <code>Name</code>, <code>Email</code>, <code>Phone</code>, <code>Course</code>, and <code>Actions</code>. Shows <em>"No student records available."</em> when empty.</li>
      <li><strong>Search Bar:</strong> Filters records by name, email, or course.</li>
    </ul>

    <h2>2. Manual Testing Checklist</h2>
    <p>Execute these core test scenarios directly in the browser and record Actual Result vs. Expected Result.</p>

    <table>
      <thead>
        <tr>
          <th>ID</th>
          <th>Module</th>
          <th>Test Scenario</th>
          <th>Expected Result</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>TC-01</td>
          <td>Add Student</td>
          <td>Submit form with all valid fields filled.</td>
          <td>Record appears in the Student Records table; empty-state message disappears.</td>
        </tr>
        <tr>
          <td>TC-02</td>
          <td>Validation</td>
          <td>Submit with required fields (<code>Name</code>, <code>Email</code>, <code>Course</code>) blank.</td>
          <td>Submission is blocked and appropriate validation message/highlight is shown.</td>
        </tr>
        <tr>
          <td>TC-03</td>
          <td>Validation</td>
          <td>Submit with optional <code>Phone Number</code> left blank.</td>
          <td>Student record is added successfully without error.</td>
        </tr>
        <tr>
          <td>TC-04</td>
          <td>Validation</td>
          <td>Enter an invalid email format (e.g., <code>abc@</code> or <code>test.com</code>).</td>
          <td>Form rejects invalid email format.</td>
        </tr>
        <tr>
          <td>TC-05</td>
          <td>Clear Button</td>
          <td>Fill in all fields and click <code>Clear</code>.</td>
          <td>All input fields reset to empty without adding a record.</td>
        </tr>
        <tr>
          <td>TC-06</td>
          <td>Search</td>
          <td>Search by partial name, email, or course (case-insensitive).</td>
          <td>Only matching student records are displayed.</td>
        </tr>
        <tr>
          <td>TC-07</td>
          <td>Edge Cases</td>
          <td>Enter special characters, leading/trailing spaces, or very long strings.</td>
          <td>App handles input gracefully without breaking layout or executing scripts (XSS).</td>
        </tr>
        <tr>
          <td>TC-08</td>
          <td>Persistence</td>
          <td>Add a student and refresh the browser page.</td>
          <td>Verify whether data persists (e.g., via <code>localStorage</code>) or clears as expected.</td>
        </tr>
      </tbody>
    </table>

    <h2>3. How to Use AI Slightly (Human-in-the-Loop)</h2>
    <p>AI should <strong>assist</strong> your thinking—not replace executing tests, verifying UI behavior, or making final bug decisions.</p>

    <ul>
      <li><span class="badge">Brainstorm</span> Ask AI to suggest extra edge cases or negative test data you might have missed.</li>
      <li><span class="badge">Format</span> Turn rough testing notes into structured bug reports (Steps to Reproduce, Expected vs. Actual).</li>
      <li><span class="badge">Review</span> Verify every AI-generated test case against the actual app before executing it.</li>
    </ul>

    <h3>Sample AI Prompts</h3>
    <pre><code># 1. Generate boundary &amp; negative test data
"Give me 5 valid and 5 invalid email/phone inputs to manually test a Student Management form."

# 2. Polish a bug report
"Rewrite these notes into a concise QA bug report with Title, Severity, Steps to Reproduce, Expected, and Actual:
[paste your raw observation here]"

# 3. Expand test coverage
"List 5 exploratory test ideas for a search bar that filters by name, email, or course."</code></pre>

    <h2>4. Defect Reporting Template</h2>
    <table>
      <thead>
        <tr>
          <th>Field</th>
          <th>Description</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><strong>Bug ID / Title</strong></td>
          <td>Short, clear summary of the issue.</td>
        </tr>
        <tr>
          <td><strong>Severity / Priority</strong></td>
          <td>Low / Medium / High / Critical</td>
        </tr>
        <tr>
          <td><strong>Steps to Reproduce</strong></td>
          <td>1. Open app &rarr; 2. Enter input &rarr; 3. Click button</td>
        </tr>
        <tr>
          <td><strong>Expected Result</strong></td>
          <td>What should happen according to requirements.</td>
        </tr>
        <tr>
          <td><strong>Actual Result</strong></td>
          <td>What actually happened (attach screenshot if helpful).</td>
        </tr>
      </tbody>
    </table>

    <h2>5. How to Run</h2>
    <ol>
      <li>Open <code>Student_Management_System_Manual_Testing.html</code> in any modern browser (Chrome, Edge, Firefox).</li>
      <li>Open DevTools (<code>F12</code>) &rarr; <strong>Console</strong> tab to monitor any JavaScript errors during manual testing.</li>
      <li>Execute the checklist above and log any defects found.</li>
    </ol>

    <footer>
      Created for manual QA practice &amp; light AI-assisted testing workflows.
    </footer>
  </main>
</body>
</html>
