# Avidity

Avidity is an experimental passage ranking library written in
[Blood](https://github.com/anomalyco/blood). Its first consumer is
[Fibril](https://github.com/phren0logy/blood-fibril), a local tag catalogue
and search picker.

Avidity ranks caller-supplied passages with a deterministic, model-free
[lexical search](avidity/lib.blood). A separate [MaxSim scorer](avidity/maxsim.blood)
accepts synthetic or caller-supplied token vectors. See the [design](DESIGN.md)
and [verification evidence](CLAIMS.md).

See [How the phren0logy Blood projects fit together](docs/blood-ecosystem.md)
for independent uses and planned integrations.

## Verify locally

Use Blood 0.0.26 and Clang. From the workspace root, run

```sh
blood run workflow.main -- verify
```

This checks the workspace, runs uncached tests and lints both packages.
The library has no executable entry point. Tests use invented data.

## Optional Affinity integration

The [joint lab](lab/interop/joint/axes_tests.blood) checks two published
revisions. Its [lock](lab/interop/package.lock) includes Affinity and regex
only as test dependencies. Root verification stays independent.

```sh
cd lab/interop
blood pkg fetch --frozen
blood check
BLOOD_NO_VERDICT_CACHE=1 blood test
blood lint
```

When changing either [pin](lab/interop/joint/package.blood), regenerate the
lab lock with `blood pkg lock` and repeat the checks in a fresh clone.

## License

[MIT](LICENSE) © 2026 Andrew Nanton. The bundled Blood skill has its
[own MIT notice](.agents/skills/blood/LICENSE).
