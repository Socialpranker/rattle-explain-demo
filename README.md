# rattle-explain-demo

[![contracts: rattle-explain](https://img.shields.io/badge/contracts-rattle--explain-6f42c1)](https://github.com/Socialpranker/rattle-explain)
![unofficial](https://img.shields.io/badge/unofficial-not%20affiliated%20with%20Anthropic-lightgrey)

A small [Rattle](https://github.com/anthropics/rattle) crate with [rattle-explain](https://github.com/Socialpranker/rattle-explain) switched on. Open [pull request #1](../../pull/1) to see what the check writes when a change drops a promise.

Rattle proves that code keeps its contract. It does not tell a reviewer that a pull request made the contract say less. Pull request #1 does that on purpose: it removes the one promise of `push` and touches `sort` and `cap`. The proof still passes. The comment under the pull request says in plain words which promise is gone and which wrong versions of the code the remaining contracts would still accept.

## Use it in your own repository

Press **Use this template** at the top of the page, or copy three things into a repository that already has a Rattle crate:

1. `.github/workflows/contracts.yml`, with `path` set to your crate.
2. `.bazelversion` and `MODULE.bazel`, if you do not have them yet.
3. Nothing else. The action installs Rattle on the runner by itself.

The first run takes several minutes, because the runner builds what Rattle needs. The job needs `pull-requests: write` to post the comment. Without it the table still goes to the job summary.

## What is in here

| Path | What it is |
|---|---|
| `lists/` | The crate: four functions with contracts, their specifications and proofs |
| `.github/workflows/contracts.yml` | The check, about ten lines |
| `MODULE.bazel`, `.bazelversion` | What Bazel, the build tool Rattle uses, needs to find Rattle |

## Credits and license

The crate in `lists/` is the demo crate of [rattle-audit](https://github.com/dhruvildarji/rattle-audit) by Dhruvil Darji, used under Apache 2.0, with two comments reworded. See [NOTICE](NOTICE). Everything here is under [Apache 2.0](LICENSE).

Unofficial. Not affiliated with Anthropic.
