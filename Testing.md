# Unit Testing

- We strive to get to **100% code coverage** to ensure high-quality but this is hard to achieve in practice - yes, this is not a typo :-)
- Tests are the the best code documentation as they demonstrate how to use apis (functions, types, flows between types to achieve a goal)
- The level of testing in an open source project is an important factor for serious contribution candidates.
- As a rule - no new feature, package or function should be pushed to the repo unless it includes at least basic unit and integration tests.
- More complex packages should have additional tests. There's never enough of them.
- New contributors are encouraged to start by witting tests before adding new features.
- We are using [go tests](https://golang.org/pkg/testing/) for all tests.
- All code modules should have tests.
- All new functions, major types and modules should have tests.
- All tests must pass before pushing new code to the repo.
- You may use GoLang GO TEST configs for testing.

Run all test:
```
make test
```

Run tests in a test folder

```
cd app/tests
go test
```

- Run all tests from proj root folder:
```
go test ./...
```

- Run all tests via govendor
```
govendor test +local
```

- Race detection:

```
go run -race main.go
```

- Code Coverage
```
go test ./... -cover
```
generate a report
```
make pkg=<NAME OF PACKAGE> cover
```

### CI
- TBD - travis builds and tests

### Custom node tests
- `LocalNode` is designed to be independent of `App` so you should be able to create custom p2p tests. See swarm_test.go


## Logging System
- Pre app init log entries go to console
- App-level logging goes to console and to  `/data-dir/spacemesh.log`
- Local-node logging goes to console and to `/data-dir/log-id/node.log`
- To log local-node specific entries use LocalNode.Info(),Debug(),etc....
- Ti log app-level non local-node related entires use logger.Info(),etc....

# System Testing
We execute system testing on top of Kubernetes cluster

## Setup a Kubernetes cluster
1. locally using [Minikube](https://github.com/kubernetes/minikube)
2. on GCE with a single click in the web UI
3. on AWS using [Kubernetes Operations](https://github.com/kubernetes/kops/blob/master/docs/aws.md)

Please refer to [The official documentation](https://kubernetes.io/docs/getting-started-guides)
for overview and comparison of different options. 

## Running tests on Google Cloud Engine (GCE)
### Connect to GCE
* Install **_`gcloud`_** as part of [Google Cloud SDK](https://cloud.google.com/sdk)
* Make sure you have credentials for GCloud. Run **_`gcloud auth login`_**
* In order to run API calls, Run **_`gcloud auth application-default login`_**
* gcloud config set project PROJECT_ID (from google cloud console)                                                                                                                                                                                        * gcloud container clusters get-credentials CLUSTER_NAME --region REGION (https://cloud.google.com/sdk/gcloud/reference/container/clusters/get-credentials)

Now you should be able to run **_`kubectl`_** command to interact with the cluster.

## Running the tests
### Setup test execution framework on your desktop
* Install [Python 3.7](https://www.python.org/downloads/)
* Install [pip3](https://pip.pypa.io/en/stable/installing/)
* Install required python libraries ([Requirements](https://github.com/spacemeshos/go-spacemesh/wiki/Python-required-libraries))
    #### Run the tests
    We use [pytest](https://docs.pytest.org/en/latest/index.html) framework to run the tests
    1. Tests are are located in ....
    2. export ElasticSearch password as environment variable. 
       * Run **_`export ES_PASSWD=<YOUR_PASSWORD>`_**
    3. Set environment variable: **_`GOOGLE_APPLICATION_CREDENTIALS`_**. This environment variable should hold a 
    path to a json file that holds the service account credentials to access google cloud.
    **_`export GOOGLE_APPLICATION_CREDENTIALS="[PATH]"`_**
    4. Run **_`pytest --tc-file=config.yaml --tc-format=yaml test_bs.py`_** 
