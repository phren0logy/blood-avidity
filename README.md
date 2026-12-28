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

## License

[MIT](LICENSE) © 2026 Andrew Nanton. The bundled Blood skill has its
[own MIT notice](.agents/skills/blood/LICENSE).
