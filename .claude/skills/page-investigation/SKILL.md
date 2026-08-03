---
name: page-investigation
description: Use when the user gives an ASP.NET page name (e.g. "Appraisal/OKRBSCApppraisalApprove.aspx") and asks for a full as-is investigation/analysis of that page — every field explained across frontend (.aspx), backend (.aspx.cs), BLL, DAL, stored procedures, and inline SQL queries. Trigger phrases: "full investigation", "as-is analysis", "field explaining", "frnt end backend sp analysis".
---

# Page Investigation (As-Is Full Analysis)

Given a page name, produce a complete as-is analysis of that page across all layers:
Presentation (.aspx) → Code-behind (.aspx.cs) → BLL → DAL → SQL (Stored Procedures / inline queries) → SQL Server tables.

Do NOT modify any code during this skill — this is read-only investigation/documentation. If the user separately asks for a fix, do that as a normal follow-up task, not inside this skill.

## Steps

1. **Locate the page.** Use Glob/Grep to find the `.aspx` and matching `.aspx.cs` under `MainSite/`. If the exact name given is ambiguous (e.g. multiple similar names like `OKRBSCAppraisalDashboardSelf.aspx` vs `MOKRBSCAppraisalDashboardSelf.aspx`), confirm which one before proceeding.

2. **Frontend (.aspx) pass.** Read the full `.aspx` markup. For every field/control (TextBox, DropDownList, GridView + its columns/templates, HiddenField, Button, Label, CheckBox, etc.), note:
   - Control ID
   - Control type
   - Bound field/column name (`DataField`, `Eval()`, `Bind()`) if any
   - Purpose inferred from label/context (Bangla + English short note is fine)
   - Any client-side validation (RequiredFieldValidator, RegularExpressionValidator, JS)

3. **Backend (.aspx.cs) pass.** Read the code-behind fully (use Grep to jump to relevant methods, but read enough surrounding context — don't guess from snippets). For each event handler tied to a control found in step 2 (`OnClick`, `OnSelectedIndexChanged`, `Page_Load`, etc.):
   - What it reads (which controls/fields)
   - What business object(s) it builds (DTO/DAO class + which properties get set — flag any DTO property that is declared but never set, since that's a common source of "field always 0/empty" bugs)
   - Which BLL/DAL method(s) it calls, with what parameters
   - Any ViewState/Session usage tied to that field
   - Any HiddenField whose value could be lost across UpdatePanel partial postbacks (check whether it's restored from ViewState before use)

4. **BLL/DAL pass.** For every DAL method invoked in step 3, open the DAL file (`DAL/**/*.cs`) and document:
   - Method signature
   - Whether it uses a Stored Procedure or inline SQL
   - If inline SQL: paste the exact query, list every parameter, check whether parameters are properly parameterized (`SqlParameter`) vs string-concatenated (flag SQL injection risk if concatenated)
   - Which table(s) it reads/writes
   - Insert vs Update decision logic (what condition decides which branch runs)

5. **Stored Procedure pass.** If a Stored Procedure is used, locate its `.sql` definition (search `Database/`, `SQL/`, or ask the user where SP scripts are kept if not found in repo) and document:
   - Full parameter list and types
   - What it selects/inserts/updates/deletes
   - Any business logic/branching inside the SP

6. **Table/schema cross-check.** For every table touched, note the relevant columns actually used (not the full schema) — enough to explain the field's journey end-to-end.

7. **Assemble the report** as a single structured document, one section per field/control, in this shape:

   ```
   ### <Control ID> (<Control Type>)
   - Frontend: <.aspx location/line, binding>
   - Backend: <.aspx.cs method + line, what happens to this field's value>
   - BLL/DAL: <method name, file:line>
   - SQL: <SP name OR inline query, file:line> — <table.column>
   - Notes: <any bug risk, inconsistency, or dead code spotted>
   ```

   Group by logical section of the page (e.g. "Functional Grid fields", "Master hidden fields", "Behavioral Grid fields") rather than dumping a flat list, so it reads top-to-bottom like the page itself.

8. Do not fabricate SP contents or table columns you haven't actually read — if a stored procedure file cannot be found in the repo, say so explicitly rather than guessing its internals.

## Output language
Match the user's mixed Bangla/English style in framing ("ei field ta ei jonno" etc.) is fine for a quick chat answer, but the structured per-field report itself should stay in clear English + exact identifiers so it's copy-pasteable as documentation.
