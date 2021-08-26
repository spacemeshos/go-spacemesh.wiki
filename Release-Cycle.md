# Spacemesh Release Cycle

This document contains instructions on creating and launching a new spacemesh
network. Versions names follow the rules of [Semantic Versioning](https://semver.org) and we are [keeping a changlelog](https://keepachangelog.com) where every PR adds a line summarizing the change for the user.

## Review & Trigger

When it's time to release a version, its manager kicks off with reviewing the 
git log and ensuring CHANGELOG.md is in order. Any required documntation change will done under a
"Releasing 6.7.8+2" commit. 
Once the manager is finished he tags the version and its build number as in "v3.4.5+6". 

## Launch & Test

Tags with build number start a github pipeline that uses go-spacecraft to deploy a
new network, its explorer and dashboard. The pipeline will first update the `devnext` branch and then bootstrap the network.
Once the network is up, the pipeline will run the acceptance tests and abort
the cycle if they fail. After the tests passes a static html page will be published
at: "3_4_5_6.net.spacemesh.io" with all the version-related information and the `devnet` branch will be updated. 

## Simmer & Verify

Let the network run for at least 7 days while visiting the dashboard daily.
If consensus totally fails (i.e., the verified layer totally stops advancing),
or another serious issue occurs, then it's obviously time to retire that
network. 

## Release
 
Once the manager is satisified with the network's quality he releases it
by tagging it with a version like "v3.4.5". This will trigger a pipeline
to publish the new version on discord, update the `testnet` branch  and update the TestNet by
updating DNS records.

At this stage, assuming everything is working, the testnet can be publicly
released. Finalize the releases, including notes, for both the [go-spacemesh
release](https://github.com/spacemeshos/go-spacemesh/releases) and the [Smapp
release](https://github.com/spacemeshos/smapp/releases) (and CLIWallet as well,
if there is a new release). Coordinate with the community team to announce the
new release on Twitter, Discord, etc.

### Retiring the old testnet

Make sure that the prior testnet is completely retired at this stage. All
managed nodes should be shut down and logs should be archived for future
reference.

## Handling Failures 

In case of deployment failures Write a postmortem, or a
recap (if it died a natural death), and publish it in the Spacemesh blog.
Describe any issues that arose, how we responded to them, and the plan for the
next testnet.

### Compatibility issues

Bear in mind that there are a number of components that all need to work
together for the testnet to work, including go-spacemesh, poet, smapp, the
testnet tap, explorer backend, explorer frontend, dashboard, monitoring,
spacecraft, and CLIWallet. While creating the new go-spacemesh build, be
especially careful of any new changes that may introduce compatibility issues -
which should be documented at the top of each PR.
