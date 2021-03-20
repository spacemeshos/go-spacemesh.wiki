# Spacemesh testnet management

This document contains instructions on creating and launching a new testnet (or devnet). It also contains links to the most recent branches and commits that should be used, as well as a queue of pending code changes that should be included in the next testnet release.

Last update: tweedledee-126

## Testnet lifecycle



## Creating a new testnet

### Cut a new testnet build of go-spacemesh

Our philosophy for what to include and what to exclude in a testnet build is as follows:

1. Start with the previous testnet build. Then, decide what to _exclude._
1. If the previous testnet build was stable, use it as a base for the new build.
1. If the previous build proved to be unstable, and you suspect that it was due to a new change that was included in the previous build, isolate this change, and pick the commit before this change was included. (If you suspect multiple changes, pick the first commit before any were included.) `git checkout` this build.
1. Next, decide what new things to _include_. Start with new commits to `develop` since the last testnet build. As a rule of thumb, new commits that are a. small, b. affect only CI/infrastructure/testing, and/or c. very well-tested are generally safe to include. By contrast commits that are large, affect core (consensus, networking, database, etc.) code, or less well-tested should be queued and included in new testnet builds one-by-one or in batches (see Commits to include, below). If there are a small number of commits to include, use `git cherry-pick` to include them on top of the old build. If there are a large number, it may be easier to rebase the new build onto the `develop` branch.
1. Make sure to cherry-pick the "Always include" commits, below (if they weren't previously included)
1. Run `make test-fmt && make lint` to check for errors.
1. Run all of the system tests located in stage 3 of the [CI config](https://github.com/spacemeshos/go-spacemesh/blob/develop/.github/workflows/ci.yml) to make sure the build is viable. You'll need to run these manually, rather than in CI, since the `testnet` branch probably is probably incompatible with the `develop` branch and GitHub Actions will therefore refuse to run CI on it, even if you open a PR. You can run the commands such as `make dockertest-late-nodes-elk`. You'll need the GCP and docker environment to run these tests locally; check with the devops staff if you need this information.
1. Push (or force-push, if necessary) to the `testnet` branch. This branch should always be kept up to date with the latest testnet code.
1. Check the latest release by running `git fetch --tags && make list-versions`
1. Cut a new release by running `make tag-and-build VERSION=<version>` (after incrementing the latest version)
1. Write release notes on the [Releases](https://github.com/spacemeshos/go-spacemesh/releases) page. Use previous release notes as a template. In particular, list significant changes that were both included and excluded from the release.
1. Update the list of "Commits to include", below

### Commits to include

#### Always include

These commits should be cherry-picked onto any new testnet release (if they're not already present):

- [setup testnet tap](https://github.com/spacemeshos/go-spacemesh/commit/c90cc4087e62b3bde4d8350287f4ea75942d4ace)
- [Node id file to be stored on datadir instead of post-datadir](https://github.com/spacemeshos/go-spacemesh/commit/550f2dfe654f2f5cd46879ddf964290f5f2fecc4) (I'm not sure why this has not been merged into develop)

#### Big changes queued for inclusion

These commits have been merged into `develop` but have not yet been included in any testnet build, so they should be included in future builds. Please maintain this list in **first-in, first-out order** (i.e., the things at the _top_ of the list are oldest and should be included _first_).

- [basic impl of node fetcher](https://github.com/spacemeshos/go-spacemesh/pull/2128)
- [Golden ATX](https://github.com/spacemeshos/go-spacemesh/pull/2212)

## Testnet maintenance

## Known issues

- Late messages. Nodes report sending messages on time, but sometimes they're received very late by peers (45-60+ secs late). If enough Hare messages arrive very late, Hare fails since it doesn't have enough commits to finalize.
  - Cause: Likely culprits include [#1517](https://github.com/spacemeshos/go-spacemesh/issues/1517) and [#1868](https://github.com/spacemeshos/go-spacemesh/issues/1868). The relevant P2P code [has been improved](https://github.com/spacemeshos/go-spacemesh/blame/develop/p2p/net/conn.go), and the stack (Hare consensus process, Hare broker, gossip) don't block on outgoing messages, so it's not 100% clear whether this is the cause of the problem, or why, but this is the most likely explanation. The testnet is fine in the very beginning when it's just managed nodes, but when many community nodes join, in many places and (sometimes) on flaky internet connections, sends may begin to timeout.
  - Mitigation: No easy fix. We probably need to improve handling of outgoing P2P messages. See [#1911](https://github.com/spacemeshos/go-spacemesh/issues/1911).
