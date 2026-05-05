---
name: cobol-to-spring-mongo
description: Convert and modernize IBM/mainframe COBOL applications, copybooks, JCL-oriented batch flows, CICS-style service logic, VSAM/flat-file record structures, and COBOL data models into Java Spring Boot code with MongoDB persistence. Use when asked to translate COBOL to Java/Spring, produce Spring controllers/services/repositories from COBOL programs, map COBOL copybook fields or record layouts to MongoDB document models, define migration rules for PIC/COMP/COMP-3/OCCURS/REDEFINES, or generate validation and parity-test plans for mainframe modernization.
---

# COBOL to Spring Mongo

## Overview

Use this skill to modernize COBOL code into Java Spring Boot while preserving business behavior and producing explicit data-model mappings from COBOL records/copybooks to MongoDB documents.

Prioritize semantic equivalence over literal line-by-line translation. Preserve names and rules traceably, then refactor into idiomatic Spring layers only after behavior and data shape are understood.

## Workflow

1. Inventory the supplied artifacts: COBOL programs, copybooks, JCL, screen maps, DB2/VSAM/file definitions, sample inputs, expected outputs, and existing Java/Spring conventions.
2. Identify the program boundary: batch job, online transaction, callable subprogram, report, file transformer, or mixed flow.
3. Extract business rules from `PROCEDURE DIVISION`: calculations, validations, branching, file/database operations, error handling, commits, abends, and report formatting.
4. Extract data definitions from `DATA DIVISION` and copybooks: records, groups, elementary fields, keys, arrays, condition names, packed/binary fields, redefinitions, signed values, and date formats.
5. Read `references/data-model-mapping.md` before designing MongoDB documents or Java model classes.
6. Read `references/function-guide.md` before documenting function/paragraph conversion traceability.
7. Produce a traceability table from COBOL paragraphs/fields/files to Java classes/methods/Mongo fields.
8. Produce a function guide that lists every executable COBOL function, paragraph, or section and links it to the COBOL source and Java/Spring implementation.
9. Implement or propose Spring Boot structure using controllers or schedulers at the boundary, services for business rules, repositories for persistence, and DTO/domain classes for data contracts.
10. Add tests that compare migrated behavior with mainframe examples, including edge cases for numeric precision, signs, field padding, array cardinality, and file/status errors.

## Translation Rules

- Keep COBOL business names visible in Java using clear class, method, field, or annotation names; avoid losing traceability during cleanup.
- Translate `PERFORM` paragraphs into private service methods unless the paragraph is a reusable business capability that deserves a separate component.
- Translate `EVALUATE` to `switch` or structured strategy logic; translate nested `IF` chains only after simplifying conditions safely.
- Translate `88` condition names to enums, boolean helpers, or validation predicates.
- Translate fixed-width records through parser/serializer adapters; keep parsing separate from business logic.
- Preserve decimal precision with `BigDecimal`, never `double` or `float`, for COBOL monetary, rate, balance, packed decimal, or implied decimal fields.
- Preserve COBOL comparison semantics for padded alphanumeric values; be explicit when trimming is safe.
- Represent file status, abends, and validation failures with domain exceptions or result objects, not silent nulls.
- Treat `REDEFINES`, overlays, and variant records as a design decision; document the chosen Mongo shape and why.

## Spring Boot Shape

Prefer this layout unless an existing project already has conventions:

```text
src/main/java/<base>/
  api/          # REST controllers or request/response DTOs for online flows
  batch/        # Spring Batch jobs, schedulers, readers, processors, writers
  domain/       # migrated business concepts and enums
  service/      # COBOL paragraph/business-rule translations
  repository/   # Spring Data Mongo repositories
  mongo/        # @Document models and Mongo converters
  legacy/       # copybook parsers, fixed-width adapters, compatibility helpers
```

For batch COBOL, prefer Spring Batch when restartability, chunk processing, readers/writers, or job parameters matter. For simple callable transactions, prefer controller/service/repository layers.

## Function Guide

Always create a function guide when COBOL procedure logic is converted. Include every non-empty COBOL `SECTION`, paragraph, program entry point, and callable subprogram that carries behavior.

The guide must link each COBOL function to:

- The COBOL source location, preferably with file and line anchor.
- The generated Java/Spring class and method, preferably with file and line anchor.
- A business-language function description.
- Inputs, outputs, side effects, called/calling functions, and conversion status.
- Relevant data-model or Mongo mappings when persistence fields are read or written.

Read `references/function-guide.md` for the required document structure, link format, status values, and quality checks.

## Mongo Mapping

Always create a mapping table when COBOL data definitions are involved. Include:

- COBOL field path and PIC/usage.
- Java type and validation annotation.
- Mongo field path and BSON type.
- Transformation rule, including scale, padding, encoding, date parsing, enum mapping, or array handling.
- Key/index recommendation.
- Open questions or assumptions.

Read `references/data-model-mapping.md` for the default mapping rules and edge-case guidance.

## Output Checklist

When converting code, provide these deliverables when relevant:

- Migration summary: source artifacts, inferred boundaries, and target Spring components.
- Generated or patched Java/Spring code.
- COBOL-to-Java traceability table.
- Function guide document listing all COBOL functions/paragraphs with links to COBOL source and Java/Spring code.
- COBOL-to-Mongo data mapping table.
- Test plan with golden-master/sample-file comparisons.
- Assumptions and unresolved decisions, especially for `REDEFINES`, date formats, encoding, rounding, and database/file semantics.
