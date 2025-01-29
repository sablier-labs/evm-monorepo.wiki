This is a list of the most frequently needed commands.

## Build

Build the contracts using the default profile:

```shell
$ bun run build
```

## Build Optimized

Build the contracts using the optimized profile:

```shell
$ bun run build:optimized
```

This will compile the contracts with the [`--via-ir`](https://docs.soliditylang.org/en/latest/ir-breaking-changes.html) flag enabled.

## Build SMT

Build the contracts with the [SMTChecker](https://docs.soliditylang.org/en/v0.8.18/smtchecker.html) enabled, while
ignoring any warnings due to the use of assembly blocks:

```shell
$ bun build:smt
```

This will attempt to formally prove the correctness of the contracts by trying to break invariants (e.g. by finding
failing `assert` statements).

## Clean

Delete the build artifacts and cache directories:

```shell
$ forge clean
```

## Format

Format the code:

```shell
$ forge fmt
```

## Gas Report

Get a gas report:

```shell
$ bun gas:report
```

## Gas Report Optimized

Get a gas report for the optimized version of the contracts:

```shell
$ bun gas:report:optimized
```

## Gas Snapshot

Take a gas snapshot:

```shell
$ bun gas:snapshot
```

## Gas Snapshot Optimized

Take a gas snapshot against the optimized version of the contracts:

```shell
$ bun gas:snapshot:optimized
```

## Lint

Lint the entire code base (Solidity + other files):

```shell
$ bun lint
```

## Lint Sol

Lint the contracts:

```shell
$ bun lint:sol
```

## Test

Run the tests:

```shell
$ bun test
```

## Test Optimized

Run the tests against the optimized version of the contracts:

```shell
$ bun test:optimized
```

## Other

There are many other commands available in Foundry. Check out the [Foundry Book](https://book.getfoundry.sh/)!
