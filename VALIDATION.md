# Validation

- 37 skill entrypoints pass the OpenAI skill metadata validator and local reference checks.
- 24 original leaf rules are byte-identical to fetched upstream source.
- All fetched non-entrypoint skill runtime/support files are byte-identical.
- Shell decision logger exercised twice, including field sanitization.
- Statechart CLI imports and argument-validation smoke test passed. Actual TLC/Lean proofs and complete test suite were not run; runtime/toolchain dependencies are conditional.
- Live Web invocation and GitHub marketplace sync require host verification.
