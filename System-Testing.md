System Testing
We execute system testing on top of Kubernetes cluster

Setup a Kubernetes cluster
locally using Minikube
on GCE with a single click in the web UI
on AWS using Kubernetes Operations
Please refer to The official documentation for overview and comparison of different options.

Running tests on Google Cloud Engine (GCE)
Connect to GCE
Install gcloud as part of Google Cloud SDK
Make sure you have credentials for GCloud. Run gcloud auth login
In order to run API calls, Run gcloud auth application-default login
gcloud config set project PROJECT_ID (from google cloud console) * gcloud container clusters get-credentials CLUSTER_NAME --region REGION (https://cloud.google.com/sdk/gcloud/reference/container/clusters/get-credentials)
Now you should be able to run kubectl command to interact with the cluster.

Running the tests
Setup test execution framework on your desktop
Install Python 3.7
Install pip3
Install required python libraries (Requirements)
Run the tests
We use pytest framework to run the tests
Tests are are located in ....
export ElasticSearch password as environment variable.
Run export ES_PASSWD=<YOUR_PASSWORD>
Set environment variable: GOOGLE_APPLICATION_CREDENTIALS. This environment variable should hold a path to a json file that holds the service account credentials to access google cloud. export GOOGLE_APPLICATION_CREDENTIALS="[PATH]"
Run pytest --tc-file=config.yaml --tc-format=yaml test_bs.py
