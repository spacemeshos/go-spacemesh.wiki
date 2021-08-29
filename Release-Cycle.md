# Spacemesh Release Cycle

The release cycle takes a new nodes and deploys a network for it. 
While the node is the main program the smeshnet more than 
a node. There are a number of components that all need to work
together for a smeshnet to work, including poet, smapp, the testnet tap, explorer backend,
explorer frontend, dashboard, monitoring, go-spacecraft, and CLIWallet

## Review & Name

When it's time to release a version, the release manager kicks off by reviewing the 
git log, comparing to the [changelog](https://keepachangelog.com/en/1.0.0/), polishing it and naming the version.
We follow [SemVer](https://semver.org) and to pick and a name, the managers starts with the last name and:

- If it breaks compatbility, increment the major
- If it adds a new feture, increment the minor
- If it fixes node bugs, increment the patch

Assuming the version name chosen is "1.2.3", the release manager will
updated the changelog, replacing `Unreleased`
with `1.2.3` and enter the date, committing this and all under edits under
"Releasing v1.2.3".

## Name

Once the manager is finished he tags the version. In the first build the version
is name `1.2.3+1` and `git push --tags` to start the deployments.

## Deploy 

Tags with build number trigger a CI process that uses go-spacecraft to deploy a
new network. The pipeline will first update the `devnext` branch and then bootstrap the network.

## Smoke Test

Once the network is up, the pipeline will run a small suite of tests to ensure deployment
was a success.
	
## Post-Deployment
- deploy the explorer and dashboard
- point dns records of `1_2_3_1.net.spacemesh.io` to point to the new network
- generate & publish static html page at:  with all the version-related information
- update the `devnet` branch to point to the latest tag

## Simmer

Let the network run for at least 7 days while visiting the dashboard daily.
If consensus totally fails (i.e., the verified layer totally stops advancing),
or another serious issue occurs, then it's obviously time to retire that
network. 

## Release
 
Once the manager is satisified with the network's quality he releases it
by tagging it with a version like "v1.2.3". 

## Integrate

Tags with version number with no build number will trigger a pipeline to:

- update TestNet by points DNS records at the new network
- generate & publish an info page at `test.net.spacemesh.io` 
- update the `testnet` branch to point to the latest tag
- announce the new version on discord

### Retiring the old testnet

Make sure that the prior testnet is completely retired at this stage. All
managed nodes should be shut down and logs should be archived for future
reference.

## Handling Failures 

In case of network failures Write a postmortem, or a
recap (if it died a natural death), and publish it in the Spacemesh blog.
Describe any issues that arose, how we responded to them, and the plan for the
next testnet.
In case of failures of deployment, investigate, fix and release `v1.2.3+2`.