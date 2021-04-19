# Spacemesh testnet management

This document contains instructions on creating and launching a new testnet (or devnet). It also contains links to the most recent branches and commits that should be used, a queue of pending code changes that should be included in the next testnet release, and known issues.

Last update: tweedlelite-128 (netid 28)

## Testnet lifecycle

Here is a high-level snapshot of what the devnet and testnet lifecycle looks like. Detailed instructions follow.

1. Create a new build for testing
1. Use it to launch a devnet
1. Run the devnet for at least a few days. Connect an explorer and dashboard to it. Try sending some transactions, etc. If the devnet still looks healthy after a few days, you can launch a testnet using the same build.
1. Launch a testnet using the same build
1. Let the testnet run as long as possible. If consensus totally fails (i.e., the verified layer totally stops advancing), or another serious issue occurs, then it's obviously time to retire that network. As long as the testnet remains viable, continue to let it run, for at least a month. This gives users a chance to join, begin earning rewards, and try running the software for a while to get a feel for what mainnet will be like.
1. In parallel, you can start working on a build for the next testnet. Include fixes, logging improvements, etc. that were added while debugging the current testnet.
1. When you're satisfied with the build for the next testnet, use it to launch a new devnet.
1. Then, after a few days, you can begin to retire the testnet. The right way to do this is to gradually shut down the managed miners, maybe 10% per day over ten days.
1. Boot up a new testnet using the new build. Release an updated Smapp for the new network and inform users that they should upgrade.
1. Write a postmortem (in case the testnet died prematurely), or a recap (if it died a natural death), and publish it in the Spacemesh blog. Describe any issues that arose, how we responded to them, and the plan for the next testnet.
1. Rinse and repeat

## Creating a new testnet

This section documents the complete flow for releasing a new testnet, with information on who is responsible for each step.

### Compatibility issues

Bear in mind that there are a number of components that all need to work together for the testnet to work, including go-spacemesh, poet, smapp, the testnet tap, explorer backend, explorer frontend, dashboard, monitoring, spacecraft, and CLIWallet. While creating the new go-spacemesh build, be especially careful of any new changes that may introduce compatibility issues - which should be documented at the top of each PR.

### Cut a new testnet build of go-spacemesh

Our philosophy for what to include and what to exclude in a testnet build is as follows:

1. In general, start with the [`testnet` branch](https://github.com/spacemeshos/go-spacemesh/tree/testnet). This should always be up to date with the most recent testnet code. If the previous testnet build was stable, it should be safe to use it as a base for the new build (and add new changes on top of it).
1. Consider if you need to _exclude_ anything that was included in the previous testnet build. If the previous build proved to be unstable, and you suspect that it was due to a new change that was included in the previous build, isolate this change, and pick the commit before this change was included. (If you suspect multiple changes, pick the first commit before any were included.) Instead of using the tip of the `testnet` branch, `git checkout` this build.
1. Next, decide what new things to _include_. Start with new commits to `develop` since the last testnet build. As a rule of thumb, new commits that are a. small, b. affect only CI/infrastructure/testing, and/or c. very well-tested are generally safe to include. By contrast commits that are large, affect core (consensus, networking, database, etc.) code, or less well-tested should be queued and included in new testnet builds one-by-one or in batches (see Commits to include, below). If there are a small number of commits to include, use `git cherry-pick` to include them on top of the old build. If there are a large number, it may be easier to rebase the new build onto the `develop` branch.
1. Make sure to cherry-pick the "Always include" commits, below (if they weren't previously included)
1. You may wish to include WIP PRs that address testnet issues, and that are passing basic tests, but that have not yet been merged into `develop` (indeed, some such [testnet hotfixes](https://github.com/spacemeshos/go-spacemesh/pulls?q=is%3Apr+label%3Atestnet_hotfix+) are not intended to ever be merged into `develop`). You should squash and merge these into the testnet candidate branch as follows:
    - Cherry-pick all of the commits in the branch (`git cherry-pick <base branch>..<branch name>`) - ***be careful with cherry-pick syntax to make sure you've got all of the desired commits, it can be counterintuitive***
    - Resolve merge conflicts, `git cherry-pick --continue` as necessary until done
    - Squash: `git rebase --interactive <base commit before cherry-pick>`, mark the first commit as `reword` and all others as `squash`. Set the first line of the commit to say `WIP: <branch name> (#<PR number>)`. ***Keep the descriptions of each included commit in the squashed commit message.*** This makes it _much_ easier if you need to re-apply the same branch again later, or add more updates to it.
    - Take a look at a recent testnet release commit history ([example](https://github.com/spacemeshos/go-spacemesh/commits/v0.1.29)) to get a better idea of what this should look like.
1. Run `make test-fmt && make lint` to quickly check for errors
1. At this point, you should have a candidate branch for the new testnet. Name this branch `testnet-build-XXX` (where `XXX` is the netid, e.g., `testnet-build-123`) and push it. While not strictly necessary, you can then open a PR against the `testnet` branch (which makes running system tests easier: see next bullet item).
1. Run all of the system tests located in stage 3 of the [CI config](https://github.com/spacemeshos/go-spacemesh/blob/develop/.github/workflows/ci.yml) to make sure the build is viable. There are two ways to do this:
    - Run them manually. Make sure to run `make dockerpush` first, then you can run the commands such as `make dockertest-late-nodes-elk`. You'll need the GCP and docker environment to run these tests locally; check with the devops staff if you need this information.
    - To run the tests in CI instead, you'll need to open a PR. Since you don't want to merge anything into `develop`, the easiest way to do this is to open a PR against `testnet`. You can run `bors try` here to run the system tests.
1. Once tests are passing, you can cut a new release. Check the latest release by running `git fetch --tags && make list-versions`.
1. Cut a new release by running `make tag-and-build VERSION=<version>` (after incrementing the latest version)
1. Write release notes on the [Releases](https://github.com/spacemeshos/go-spacemesh/releases) page. Use previous release notes as a template. In particular, list significant changes that were both included and excluded from the release.
1. Update the list of "Commits to include", below
1. Merge your PR/branch into `testnet` to make sure it always points to the latest testnet code.

### Launching the network

Once the go-spacemesh build is tested and ready, it should be handed off to the devops team. They only require the go-spacemesh version tag (which will already have been automatically built and pushed to dockerhub by the CI) and the required parameters. Ask devops to launch the new testnet using spacecraft. Once it's up, a message will be automatically posted to Slack containing a link to the new config file. In general, automation should alert you to anything amiss, but here are some basic checks you may want to perform as part of this step:

- Check VM instance groups on GCP
- ssh to metrics host, connect to Consul and Kibana, check logs and make sure everything looks good, make sure there are no unexpected errors in the logs
- Verify that all managed smeshers properly registered post to poet in epoch 0. If they haven’t then the net is likely dysfunctional and needs to be killed.
- Verify that all managed smeshers properly generate and send ATXs in epoch 1 (expected behavior). If they don’t then the release is likely dysfunctional and needs to be killed.

### Smapp build and testing

The process of building Smapp is now largely automated and the devops team can trigger this, in consultation with the frontend team. The auto-build will automatically create [a new Smapp release](https://github.com/spacemeshos/smapp/releases). Once the builds are ready for all platforms (macOS, Windows, Linux), make sure we do some basic QA on each platform to ensure that it's possible to connect to the new testnet and start smeshing.

Note that you should see two distinct Smapp releases: the ordinary release, and a special `ntpfix` release that includes a broader set of NTP servers for users running in mainland China (who often cannot access the default set of NTP servers). (We hope that, eventually, [this requirement will go away](https://github.com/spacemeshos/go-spacemesh/issues/2049).)

It's also good to test that it's possible to join the network from the CLI, i.e., without Smapp, using just go-spacemesh, CLIWallet, and the testnet config file.

### Web services

Notify the web services team, who will launch a new explorer and dashboard instance connected to the new testnet. Perform some basic sanity checks here as well to make sure that they're connected to the right network and receiving live data, e.g., on active smeshers and recent transactions.

### Release

At this stage, assuming everything is working, the testnet can be publicly released. Finalize the releases, including notes, for both the [go-spacemesh release](https://github.com/spacemeshos/go-spacemesh/releases) and the [Smapp release](https://github.com/spacemeshos/smapp/releases) (and CLIWallet as well, if there is a new release). Coordinate with the community team to announce the new release on Twitter, Discord, etc.

### Retiring the old testnet

Make sure that the prior testnet is completely retired at this stage. All managed nodes should be shut down and logs should be archived for future reference.

## Commits to include

### Always include

These commits should be cherry-picked onto any new testnet release (if they're not already present):

- [setup testnet tap](https://github.com/spacemeshos/go-spacemesh/commit/c90cc4087e62b3bde4d8350287f4ea75942d4ace): note that this will break system tests, which rely on a different genesis config, so you'll want to cherry-pick this as a final step right before cutting the new release. (This will no longer be necessary once [#2004](https://github.com/spacemeshos/go-spacemesh/issues/2004) is done.)
- [Node id file to be stored on datadir instead of post-datadir](https://github.com/spacemeshos/go-spacemesh/commit/550f2dfe654f2f5cd46879ddf964290f5f2fecc4) (I'm not sure why this has not been merged into develop)
- [Testnet version of API Phase 11](https://github.com/spacemeshos/go-spacemesh/commit/6b8a6a572b769b78fd860fec420c25935da444f5): until Smapp has been fully updated to use the new API, we unfortunately need to include the old API in testnet builds. This commit (which lives in the `testnet` branch) finalizes the new API and also adds back support for the old API. Note that it's different from PR #2131, which was merged into develop, and should be used instead of that PR.

### Big changes queued for inclusion

These commits have been merged into `develop` but have not yet been included in any testnet build, so they should be included in future builds. Please maintain this list in **first-in, first-out order** (i.e., the things at the _top_ of the list are oldest and should be included _first_).

- ~~[basic impl of node fetcher](https://github.com/spacemeshos/go-spacemesh/pull/2128) (included as of 127)~~
- ~~[Golden ATX](https://github.com/spacemeshos/go-spacemesh/pull/2212) (included as of 127)~~
- [verifying tortoise](https://github.com/spacemeshos/go-spacemesh/pull/2201) (not yet included as of 128)

## Testnet maintenance

- The devops team is responsible for monitoring running VMs and nodes and making sure they're healthy. We use automated monitoring tools and alerts are generated in Slack when nodes are short on resources, such as when the CPU is pegged or there is memory pressure. Alerts are also generated if the verified layer stops advancing.
- The community team is on the frontline responding to user issues on Discord, Twitter, WeChat, and by email. They should provide basic troubleshooting, point users at docs, and when all else fails, collect user logs and pass them along to the devs for investigation. End users, and the community team, are encouraged to check issues in the go-spacemesh and smapp repositories to see if an issue is known or is being investigated, and to open issues for new issues.
- The core team is responsible for investigating open issues and regularly reporting progress back to the community team to communicate publicly.

## Known issues

- Late messages. Nodes report sending messages on time, but sometimes they're received very late by peers (30-60+ secs late). This happens even among managed miners, should should have plenty of resources and be strongly connected. If enough Hare messages arrive very late, Hare fails since it doesn't have enough commits to finalize. (We occasionally also see late blocks, which may or may not be due to the same issue.)
  - Status: We think we know the underlying cause. No fix yet.
  - Cause: See [#2386](https://github.com/spacemeshos/go-spacemesh/issues/2386). This is a bug in the Hare broker.
  - Mitigation: Hare broker needs to be rewritten to prioritize sending outgoing messages, and/or to better process messages in parallel. There's also an underlying issue where we should not wait to validate outgoing new messages before broadcasting them to peers [#1157](https://github.com/spacemeshos/go-spacemesh/issues/1157).

- Log stack issues. Certain log messages collected from managed miners are dropped, and never appear in kibana. Sometimes logs appear for some period of time, then there are no logs for a period of time.
  - Status: Probably addressed, but the fix is not live in the current testnet (128). Next testnet should be better.

- Hare failures. Hare often fails for one or two layers in a row, causing Tortoise to fail to advance the verified layer for `hdist` (10 layers). The verified layer gets "stuck", then eventually gets unstuck. In testnet 126, we're seeing this happen around once every couple of days.
  - Status: Reasonably well understood. The failure model is clear.
  - Cause: This is caused by the late messages issue described above. We made a tweak in the testnet (TODO: add link) to allow nodes to vote on the zero pattern when Hare fails, for up to `hdist` layers. After this, they revert to voting for whichever blocks they received for the layer. While this means that blocks and transactions in layers where Hare failed will be dropped (i.e., marked contextually invalid), it should, in theory, at least allow the network to continue to reach consensus (on empty layers: this is a "poor man's version" of self-healing). In practice, this isn't working either since Tortoise doesn't count these votes.
  - Mitigation: See [#2337](https://github.com/spacemeshos/go-spacemesh/pull/2337). We don't want this tweak in mainnet, and the Tortoise code is changing anyway, so we don't want to spend too much time on this. The issue should go away when self-healing is in place, anyway.

- State fork. Nodes may sometimes disagree on the state of a given transaction, and on whether or not it's valid. A transaction may appear as valid in the explorer, but pending in Smapp, or vice versa.
  - Status: Only very preliminary investigation has been done. The state code is relatively immature so not much time has been spent on this. Seen in tn126, not yet seen in tn128.
  - Cause: This is also a symptom of the Hare failures described above, since blocks and transactions that one node may consider contextually valid may be ruled contextually invalid by other nodes - it's not clear that nodes know how to completely invalidate once-valid blocks.
  - Mitigation: None yet. Wait for state code to be more mature. Ask users to resubmit transactions when this happens.

- Smapp hangs on spinning icon screen when opening
  - Status: Well understood
  - Cause: 95% of the time, this is a time sync issue where the system time has drifted too far from NTP time. The rest of the time, it's something rarer such as a corrupted database (which may be caused if the node was force quit, or if the disk filled up). It's very clear from the node logs.
  - Mitigation: In the case of the time sync issue, ask user to properly enable time sync, as documented. In the case of a corrupt database, the user needs to delete all data and resync from scratch.

- Sync hangs at any layer. Users will see sync in Smapp stuck at some past layer, sometimes for hours or days, sometimes indefinitely. Sometimes restarting Smapp, or reinstalling, may help, sometimes not. Sometimes, many users will be stuck on the same layer.
  - Status: Probably addressed. Happened often in tn126, appears not to happen in tn128 (but see next bullet point for related sync issue).
  - Cause: See [#2335](https://github.com/spacemeshos/go-spacemesh/issues/2335) and the fix in [#2359](https://github.com/spacemeshos/go-spacemesh/pull/2359).

- Sync doesn't progress past last genesis layer (575). Users will see Smapp stuck syncing at layer 575 indefinitely.
  - Status: Tentatively fixed ([#2374](https://github.com/spacemeshos/go-spacemesh/pull/2374)), but the fix has not been thoroughly tested nor rolled out yet. See [bug-reports/#1](https://github.com/spacemeshos/bug-reports/issues/1) for more information.
  - Cause: A bug in the sync code

- Linux installation issues. Some users have reported issues installing Smapp release `.deb` files on Linux, even the most recent Ubuntu releases. These errors usually involve missing dependencies.
  - Status: Well understood but no fix exists yet
  - Cause: Unclear. The app installs and runs fine on fresh installs of Ubuntu and Debian, including minimal distributions. Users encountering this issue must have abnormal package configurations for some reason.
  - Mitigation: Other than asking users to fix their own package dependencies, the only alternative is to distribute flatpak and/or snap distributions of Smapp.

- Wrong app version. On every testnet release, some users try to run a prior version of Smapp, not realizing that the need the latest version to join the current testnet. These users will typically see an error in Smapp that says "Unable to connect to P2P network."
  - Status: Well understood
  - Cause: User error
  - Mitigation: Verify that the user is running the latest, correct version of Smapp and inform them to upgrade if not.

- Memory leaks. On testnet 126, over time we lost about 10 of our managed miners to an out of memory error. No users reported this issue, but it would happen if they ran the code long enough.
  - Status: Fixed, should no longer be an issue as of tn128
  - Cause: two memory leaks in the p2p stack
  - Mitigation: See [#2351](https://github.com/spacemeshos/go-spacemesh/pull/2351). This fix should be merged soon, and will be included in future testnet builds.