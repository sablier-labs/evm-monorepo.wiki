This is a list of the most useful commands.

## Install Dependencies

Install node dependencies using the bun lockfile:

```shell
bun install --frozen-lockfile
```

## Build

Build contracts using the default profile:

```shell
bun run build
```

Build contracts using the optimized profile, to compile the contracts with the [`--via-ir`](https://docs.soliditylang.org/en/latest/ir-breaking-changes.html) flag enabled:

```shell
bun run build:optimized
```

Build contracts using smt profile, to compile the contracts with the [SMTChecker](https://docs.soliditylang.org/en/v0.8.18/smtchecker.html) enabled, while
ignoring any warnings due to the use of assembly blocks:

```shell
bun run build:smt
```

This will attempt to formally prove the correctness of the contracts by trying to break invariants (e.g. by finding
failing `assert` statements).

## Clean

Delete the build artifacts and cache directories:

```shell
bun run clean
```

## Gas Benchmarks

Get a Gas benchmark report for all the functions:

```shell
bun run benchmark
```

## Lint

Lint the entire code base (Solidity + other files):

```shell
bun run lint:fix
```

Lint only the contracts:

```shell
bun run lint:sol:fix
```

## Tests

Run tests using the default profile:

```shell
bun run test
```

Run tests against the optimized version of the contracts:

```shell
bun run test:optimized
```

## Others

You can find the list of all available commands in [`package.json`](https://github.com/sablier-labs/lockup/blob/main/package.json). If you are interested into looking available forge commands, head out to the [forge book](https://book.getfoundry.sh/reference/cli/forge).