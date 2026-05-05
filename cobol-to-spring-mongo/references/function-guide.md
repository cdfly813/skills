# Function Guide and Traceability Document

Create this document whenever converting COBOL code to Java Spring Boot. The guide must let a reader move from a COBOL function/paragraph to the generated Java/Spring implementation and understand what behavior was preserved.

## Scope

Include every executable COBOL unit that carries business or integration behavior:

- Program entry points and callable subprograms.
- `SECTION` and paragraph names in `PROCEDURE DIVISION`.
- Paragraphs reached by `PERFORM`, `GO TO`, `CALL`, CICS commands, file I/O, database I/O, or report output.
- Validation, calculation, transformation, branching, error-handling, initialization, and termination routines.
- Exclude purely empty paragraphs only if they have no runtime effect; still list them if they are called as placeholders.

## Required Document Structure

Use Markdown unless the user asks for another format.

```markdown
# COBOL to Spring Function Guide

## Source and Target

| Item | Value |
|---|---|
| COBOL source | `<path or artifact name>` |
| Copybooks | `<copybook list>` |
| Java target | `<Spring Boot module/package>` |
| Conversion date | `<date>` |

## Function Inventory

| ID | COBOL function | Source link | Purpose | Inputs/outputs | Java/Spring target | Java link | Status |
|---|---|---|---|---|---|---|---|
| F001 | `1000-VALIDATE-CUSTOMER` | `program.cbl#L120` | Validates customer number and status flags. | In: `CUSTOMER-REC`; Out: `VALID-SW` | `CustomerValidationService.validateCustomer(...)` | `CustomerValidationService.java#L42` | Converted |

## Function Details

### F001 `1000-VALIDATE-CUSTOMER`

- COBOL source: `program.cbl#L120`
- Java source: `src/main/java/.../CustomerValidationService.java#L42`
- Called by: `0000-MAIN`, `2000-PROCESS-ACCOUNT`
- Calls: `1100-CHECK-STATUS`, `1200-CHECK-LIMITS`
- Business behavior: Describe the behavior in business language, not just syntax.
- Data used: List important COBOL fields and mapped Java/Mongo fields.
- Error/file status handling: Describe exceptional outcomes.
- Conversion notes: State refactors, assumptions, and semantic risks.
- Test coverage: Link or name parity tests and edge cases.
```

## Linking Rules

- Use repository-relative links when producing documentation inside a repo, such as `src/main/cobol/ACCT.cbl#L120` and `src/main/java/com/example/service/AccountService.java#L42`.
- Use absolute file paths only when the surrounding workspace or user request requires local clickable paths.
- If exact line numbers are not stable or the source was supplied as pasted text, use section anchors or artifact names and explain that line links are unavailable.
- Link the COBOL paragraph/function to the Java method that implements its behavior, not merely to a containing class.
- If one COBOL paragraph maps to multiple Java methods, list all targets and label the primary target.
- If multiple COBOL paragraphs are consolidated into one Java method, list each COBOL paragraph separately and point them to the same Java target with a consolidation note.

## Function Description Rules

For each function, describe:

- Purpose: one or two business-language sentences.
- Trigger/caller: how execution reaches this function.
- Inputs: key working-storage fields, linkage fields, file records, request DTOs, or Mongo documents read.
- Outputs: fields updated, files written, response DTOs, Mongo documents changed, return codes, or status flags.
- Side effects: file I/O, database access, MQ/CICS calls, commits, rollbacks, report lines, or abends.
- Java mapping: target class, method, layer, and why that layer is appropriate.
- Data mapping: important COBOL fields linked to Java fields and Mongo fields where relevant.
- Parity checks: sample cases or tests that prove the Java behavior matches COBOL.

## Status Values

Use these status values consistently:

| Status | Meaning |
|---|---|
| `Converted` | Java implementation exists and is linked. |
| `Consolidated` | Behavior was merged into another Java method; include the target link. |
| `Split` | Behavior was divided across multiple Java methods; include all target links. |
| `Deferred` | Not converted yet; explain why. |
| `Removed` | Obsolete or unreachable behavior intentionally omitted; justify with evidence. |
| `Needs review` | Ambiguous behavior, missing source, or unresolved business decision. |

## Quality Checks

Before delivering the guide, verify:

- Every non-empty COBOL paragraph/section appears in the inventory.
- Every inventory row has a purpose and a Java target or an explicit non-converted status.
- Every converted row has a COBOL source link and Java source link when files exist.
- Consolidated or split mappings are explained so reviewers do not assume missing code.
- Function descriptions call out data model and Mongo mappings for fields that affect persistence.
- The guide agrees with the generated code names and package structure.
