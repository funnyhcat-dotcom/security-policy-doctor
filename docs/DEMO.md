# Demo

```bash
node bin/security-policy-doctor.js examples/good.md --profile strict
```

Expected result: grade A.

```bash
node bin/security-policy-doctor.js examples/bad.md --format markdown
```

Expected result: public-issue warning, placeholder wording, and missing supported versions/response/scope guidance.
