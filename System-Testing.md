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
* **_`gcloud config set project`_** PROJECT_ID (from google cloud console)                                                                                                                                                                                       
* **_`gcloud container clusters get-credentials`_** CLUSTER_NAME **_`--region`_** REGION (https://cloud.google.com/sdk/gcloud/reference/container/clusters/get-credentials)

Now you should be able to run **_`kubectl`_** command to interact with the cluster.

## Running the tests
There are 2 options:
1. ### Setup test execution framework on your desktop
   * Install [Python 3.7](https://www.python.org/downloads/)
   * Install [pip3](https://pip.pypa.io/en/stable/installing/)
   * Install required python libraries ([Requirements](https://github.com/spacemeshos/go-spacemesh/wiki/Python- 
   required-libraries))
        #### Run the tests
        We use [pytest](https://docs.pytest.org/en/latest/index.html) framework to run the tests
        1. Tests are are located in ....
        2. export ElasticSearch password as environment variable. 
           * Run **_`export ES_PASSWD=<YOUR_PASSWORD>`_**
        3. Set environment variable: **_`GOOGLE_APPLICATION_CREDENTIALS`_**. This environment variable should hold a 
        path to a json file that holds the service account credentials to access google cloud.
        **_`export GOOGLE_APPLICATION_CREDENTIALS="[PATH]"`_**
        4. Run **_`pytest -s -v --tc-file=config.yaml --tc-format=yaml test_bs.py`_** 
2. ### Run tests on Docker container
    * Expose Environment variables
    ```
    export GCLOUD_KEY=`cat <GCLOUD_KEY_JSON_PATH> | base64`
    export PROJECT_NAME=<PROJECT_NAME>
    export CLUSTER_NAME=<CLUSTER_NAME>
    export CLUSTER_ZONE=<CLUSTER_ZONE>
    export ES_PASSWD=<ELASTIC_SEARCH_PASSWORD>
    ```
    * Activate service account. 
      Run: **_`gcloud auth activate-service-account $GCLOUD_EMAIL --key-file <PATH_TO_KEY_FILE>`_**
    * Tests:
      * p2p tests: Run **_`make dockertest-p2p`_**
      * mining tests: Run **_`make dockertest-mining`_**
      * hare tests: Run **_`make dockertests-hare`_**
      * sync tests: Run **_`make dockertests-sync`_**

      Run all tests sequencly **_`make dockerrun-all`_**