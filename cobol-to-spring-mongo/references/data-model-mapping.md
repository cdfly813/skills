# COBOL Data Model to MongoDB Mapping

Use these rules when converting COBOL `DATA DIVISION`, copybooks, fixed-width records, VSAM records, or DB2-oriented structures into Java Spring Data MongoDB models.

## Default Mapping Table

| COBOL construct | Java/Spring type | MongoDB representation | Rule |
|---|---|---|---|
| `01` record | `@Document` class or embedded class | document | Use `@Document` for aggregate roots and embedded classes for subordinate groups. |
| Group item | Java class or nested object | embedded document | Preserve hierarchy unless flattening is required for existing APIs or indexes. |
| `PIC X(n)` | `String` | string | Preserve padding in parser layer; store trimmed value only if business semantics allow it. |
| `PIC A(n)` | `String` | string | Validate alphabetic content if COBOL relied on it. |
| `PIC 9(n)` | `Integer`, `Long`, `BigInteger`, or `String` | int, long, decimal, or string | Use numeric type when arithmetic is required; use string for identifiers with leading zeros. |
| `PIC S9(n)` | `Integer`, `Long`, `BigInteger` | int, long, decimal | Preserve sign handling from display, zoned, binary, or packed encoding. |
| `PIC 9(n)V9(m)` | `BigDecimal` | `Decimal128` | Set scale `m`; preserve rounding mode explicitly. |
| `PIC S9(n)V9(m)` | `BigDecimal` | `Decimal128` | Preserve sign and scale; never use floating point. |
| `COMP`, `COMP-4`, `BINARY` | `Integer`, `Long`, or `BigInteger` | int, long, decimal | Select by digit count and platform range; verify endian/size assumptions. |
| `COMP-3`, `PACKED-DECIMAL` | `BigDecimal` or integer type | `Decimal128`, int, or long | Decode with packed decimal parser; preserve implied scale. |
| `COMP-1`, `COMP-2` | `Float`/`Double` only when legacy uses binary floating point | double | Avoid for money; document precision risks. |
| `OCCURS n TIMES` | `List<T>` or fixed array | array | Use `List` for Mongo; enforce max size with validation. |
| `OCCURS DEPENDING ON` | `List<T>` plus count validation | array | Derive count from controlling field; reject mismatches. |
| `REDEFINES` | sealed interface, discriminator, raw segment, or separate embedded variants | polymorphic embedded document or raw field | Choose based on business meaning; document the discriminator rule. |
| `88` level | enum or predicate method | string/boolean derived field | Prefer enum when values are mutually exclusive. |
| Date stored as `PIC 9(8)` | `LocalDate` plus parser | date or string | Confirm format: usually `yyyyMMdd`, but do not assume silently. |
| Time stored as numeric/display | `LocalTime` or `String` | string/date component | Confirm precision and timezone; mainframe local time often has no zone. |
| FILLER | omit or retain as parser metadata | omit | Do not store unless required for round-trip serialization. |

## Aggregate Design Rules

- Use the COBOL `01` record as a candidate aggregate root, then adjust around access patterns and transaction boundaries.
- Use VSAM primary keys, DB2 primary keys, or natural business identifiers as Mongo `_id` candidates only when they are stable and unique.
- Create compound indexes for frequent COBOL lookup paths such as account number plus effective date, customer plus policy, or transaction date plus status.
- Avoid one giant document when COBOL files represent independent lifecycle entities. Split into collections when records are updated independently or can grow without bound.
- Embed child groups when they are owned by the parent and read together. Reference other collections when cardinality is large, lifecycle is independent, or separate querying is dominant.

## Java Annotation Patterns

Use these patterns when generating Spring Data Mongo models:

```java
@Document("customer_accounts")
public class CustomerAccountDocument {
    @Id
    private String id;

    @Field("accountNumber")
    @Indexed
    private String accountNumber;

    @Field("currentBalance")
    private BigDecimal currentBalance;
}
```

For decimal fields, configure Decimal128 conversion when the project does not already do so. Prefer project-standard converters if present.

## Mapping Output Format

Use this table in migration outputs:

| COBOL field | PIC/usage | Java field/type | Mongo field/type | Rule | Notes |
|---|---|---|---|---|---|
| `CUSTOMER-REC.CUST-ID` | `PIC 9(10)` | `customerId: String` | `customerId: string` | Preserve leading zeros | Candidate unique index |
| `BALANCE-AMT` | `PIC S9(9)V99 COMP-3` | `balanceAmount: BigDecimal` | `balanceAmount: decimal` | Decode packed, scale 2 | Use Decimal128 |

## Edge Cases to Surface

Call out these items as assumptions or questions instead of guessing silently:

- EBCDIC versus ASCII source/input encoding.
- Signed zoned decimal representation.
- Packed decimal nibble handling.
- Whether leading zeros are identifiers or numeric values.
- Date formats, invalid sentinel dates, and century windows.
- Rounding mode used by COBOL arithmetic.
- `REDEFINES` discriminator and active variant detection.
- `OCCURS DEPENDING ON` count integrity.
- File status and duplicate-key behavior.
- Nullability: COBOL blanks/zeros are not automatically null.
