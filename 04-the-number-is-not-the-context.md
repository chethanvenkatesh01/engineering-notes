# The number is not the context

A financial fact is not just a number. It is a number attached to an entity, a reporting period, a metric definition, a unit and a source.

For example, a fiscal-year label is not necessarily a calendar-year label. Comparing two companies simply because their tables both say “2024” can conceal materially different period ends. Similarly, revenue and net income are not interchangeable numerators for a margin, and a number expressed in millions must not silently become a number in dollars.

## An experiment in bounded retrieval

The [Financial Document Intelligence lab](https://github.com/chethanvenkatesh01/financial-document-intelligence) contains 42 manually curated facts from two public annual filings:

- [Microsoft FY2024 Form 10-K](https://www.sec.gov/Archives/edgar/data/789019/000095017024087843/msft-20240630.htm)
- [Alphabet FY2024 Form 10-K](https://www.sec.gov/Archives/edgar/data/1652044/000165204425000014/goog-20241231.htm)

A lookup binds an issuer, metric and fiscal period to a source reference, unit and exact decimal value. Derived measures require their component facts. Missing or unsupported requests abstain rather than guessing.

The released evaluation includes 48 expected answers and 16 expected abstentions. All 64 passed against the supplied fixture. This demonstrates the tested retrieval rules, not general document understanding: the source tables were curated manually, cases were authored alongside the fixture, and the evaluation does not establish automated extraction accuracy or generalization to unseen filings.

## What matters next

A stronger study would independently label a held-out collection of varied statements, explicitly test restatements and reporting-period ambiguity, and compare extraction methods against the same source-level ground truth. Retrieval accuracy, arithmetic accuracy, provenance completeness, and abstention quality should be reported separately.

The practical lesson is narrow but useful: a correct-looking number is not enough. A system should establish the context that makes the number meaningful, and admit when it cannot.

*This is an engineering note based on historical public disclosures, not investment research.*
