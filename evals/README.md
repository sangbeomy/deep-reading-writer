# Manual evaluation protocol

These tests are proposed, not executed benchmarks. Compare the same model, settings, prompt and approximate word budget with and without the skill. Randomize output labels before review; ideally use multiple reviewers and repeated generations. Record model/version/date. Avoid using length alone as a measure of quality.

Score each applicable dimension 0 (absent or misleading), 1 (partial), or 2 (well executed): reasoning continuity, conceptual specificity, evidence integrity, meaningful counterargument, transfer, reader agency, prose economy, and adherence to the request. Mark non-applicable dimensions N/A. Report individual scores and disagreements, not only totals. Fabricated evidence and failure to follow safety or length constraints are separate critical failures.

For reader outcomes, optionally ask readers to reconstruct the central argument without looking, apply it to a new scenario, and identify a limitation. Compare with a length-matched control and do not infer durable learning from immediate preference or recall alone.

See `prompts.jsonl` for positive, revision and non-trigger cases. These tests do not establish equivalence to reading books.
