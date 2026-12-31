# mintmare-ci-example

[Mintmare](https://github.com/org-just-for-tests/mintmare) in GitHub Actions: it builds an escrow contract, starts
a Stellar network inside the job, and throws every token of the set at the contract. The job fails on any FAIL.

To use it for your own contract, copy [`.github/workflows/mintmare.yml`](.github/workflows/mintmare.yml) and
write your own settings file with `npx mintmare@0.3.0 init --wasm your_contract.wasm`.

The contract in `src/` is Mintmare's careful example escrow, copied from
[mintmare-contracts](https://github.com/org-just-for-tests/mintmare-contracts). It is for testing only.

## Licence

[Apache-2.0](LICENSE)
