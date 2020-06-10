# Background
## Operator
An Operator is a method of packaging, deploying and managing a Kubernetes application. A Kubernetes application is an application that is both deployed on Kubernetes and managed using the Kubernetes APIs and kubectl tooling.

## Operator SDK
[Operator SDK](https://sdk.operatorframework.io/docs/#overview) [1] is a component of the [Operator Framework](https://github.com/operator-framework), an open source toolkit to manage Kubernetes native applications, called Operators, in an effective, automated, and scalable way.

The Operator SDK is a framework that uses the [controller-runtime](https://github.com/kubernetes-sigs/controller-runtime) library to make writing operators easier by providing:

* High level APIs and abstractions to write the operational logic more intuitively
* Tools for scaffolding and code generation to bootstrap a new project fast
* Extensions to cover common operator use cases

## Report Portal
The [ReportPortal](https://reportportal.io/) project is a test automation analytics platform

Report Portal Operator project includes few phases:

* Make the community Report Portal Helm charts support OCP 4.x
* Translate Helm charts to Ansible Galaxy role
* Create Ansible role based Level one Operator
* Update Operator-level support with monitoring and data backup
* Umbrella Operator update with dependencies on other operators
 

The project now has reached to step 3, which have the level one Operator ready. This document is to sum up the development progress of this Operator from step 2 to 3.

**Note:** For deploy Operators you need OpenShift cluster admin permission to add Operators to your project, you could start with [CodeReady Containers](https://developers.redhat.com/products/codeready-containers/overview) on your laptop

# Translate Helm Chart to Ansible Role
The Operator SDK supports three types of Operators based on Helm, Ansible or Golang. With Helm based Operator, it could only support Level II with install and upgrade. With project requirements, metrics and data backup, Helm did not satisfy. So we have a choice with Ansible or Go, started with Ansible is an easy choice.

Helm Charts help you define, install, and upgrade K8s applications. Essentially, Helm charts are Kubernetes yaml files that accept variables. Which simplified the interface to users rather than user need to deal with loads of YAML files. Ansible [k8s module](https://docs.ansible.com/ansible/latest/modules/k8s_module.html) which manages Kubernetes (K8s) objects did the same thing with a simplified user interface for manage k8s applications. While creating the Helm chart or Ansible k8s role, preparing the application k8s YAML files are the same first step.

As [ReportPortal Helm chart](https://github.com/reportportal/kubernetes) already included the k8s application YAML files, so translate the chart to ansible role start with update YAML in Helm to ansible Jinja2 template format, then use the ansible k8s module to define from the templates.

With Report Portal and it's four dependencies service PostgreSQL, Minio, RabbitMQ, Elasticsearch, the translating with the templates are dumb labor task. It's pretty easy after templates are ready and write the tasks with k8s module. 

The Report Portal OpenShift Ansible role project could be found at Github project [reportportal-openshift](https://github.com/waynesun09/reportportal-openshift) [2], and galaxy role page at [reportportal_openshift](https://galaxy.ansible.com/waynesun09/reportportal_openshift).

# Create Ansible based Operator with Operator SDK
Create Ansible based Operator is pretty easy with the Operator SDK, detail steps could be found in the [Operator SDK ansible doc](https://sdk.operatorframework.io/docs/ansible/).
 
## Initiate project
1. Create the project with

```
    $ operator-sdk new reportportal-operator --api-version=rp5.reportportal.io/v1alpha1 --kind=ReportPortal --type=ansible
    $ cd reportportal-operator
```

2. Clone the role into the roles dir
```

    $ git clone https://github.com/waynesun09/reportportal-openshift.git roles/reportportal
```

## Update variable
Update galaxy role variable `namespace` with `meta.namespace` as Operator have meta object include `name` and `namespace`.

## Update validation
Operator SDK would not update this part for ansible based operator, need manually update.

Check SYNTACTIC VALIDATION in [operator best practice](https://www.openshift.com/blog/kubernetes-operators-best-practices), didn't find this part in operator SDK doc, check commit [a11044f6](https://github.com/waynesun09/reportportal-operator/commit/a11044f6140e8ad0c993ebf324aa7fffe3ff6561) for example.

## Build image and test
Then follow the ansible doc with update the `watch.yaml` file to watch the role and ready to build the operator image with:

```
$ operator-sdk build quay.io/waynesun09/reportportal-operator:v0.0.1
```

After push the image and replace the image url in `deploy/operator.yaml` the operator is ready to deploy and test. 

## Update roles
The `deploy/roles.yaml` include all permission the operator required to run all APIs, with this part you could update after tested your operator image deploy as in the error message the detail role permission will be included.

# Update Operator with OLM support
Operator Lifecycle Management is included by default on OCP 4.x, it is a set of cluster resources that manage the lifecycle of an Operator. The Operator SDK supports both readying your Operator project for OLM deployment, and testing your Operator on an OLM-enabled Kubernetes cluster. Check [OLM integration](https://sdk.operatorframework.io/docs/olm-integration/) in the Operator SDK doc.

## Create a bundle
An Operator Bundle is a container image that stores Kubernetes manifests and metadata associated with an operator. A bundle is meant to present a specific version of an operator.

 

Run operator-sdk CSV generate command

```
$ operator-sdk generate csv --csv-version 0.0.1 --update-crds
```

Invoking operator-sdk bundle create creates annotations `metadata` and a `bundle.Dockerfile` for the operator:

```
$ operator-sdk bundle create --generate-only
```

Then need to update the CSV descriptions and specs. Check [CSV fileds](https://sdk.operatorframework.io/docs/olm-integration/generating-a-csv/#csv-fields) for what's required, with ansible based Operator build with the SDK,  most `spec.customresourcedefinitions` fields need to be manually updated. 

Validate the bundle file

```console
$ operator-sdk bundle validate deploy/olm-catalog/reportportal-operator
```

## Create bundle image
The default bundle create image builder is docker, make sure you have installed the latest docker on your host and docker daemon is running.

Podman did not support Docker v2.2 format yet, while v2.1 schema format is not supported by the operator registry.

```console
$ sudo operator-sdk bundle create quay.io/waynesun09/rp5-bundle-operator:v0.0.1 --channels alpha
```

The channel must be same in the metadata/annotations.yaml

Push the bundle image to quay.io

```console
$ sudo docker push quay.io/waynesun09/rp5-bundle-operator:v0.0.1
```

## Create operator index registry
Use `operator-registry` to build a registry index image which includes the operator bundle image to quay.io

Check [operator-registry](https://github.com/operator-framework/operator-registry) [5] to create Bundle images and Operators Index.

Make sure to use docker as Podman did not support the docker v2.2 schema format (https://github.com/containers/buildah/issues/2317).

Then follow the guide with testing.

# Run scorecard
The scorecard works by creating all resources required by CRs and the operator.

The scorecard will create another container in the operator deployment which is used to record calls to the API server and run a lot of the tests. The tests performed will also examine some of the fields in the CRs.

## Update scorecard file
Check the `.osdk-scorecard.yaml` in the repo dir, update version and path if needed.

Run the scorecard command, it'll test in your cluster env, so make sure you have connected to your cluster.

```
$ operator-sdk scorecard
```

Fix the failed test and retest until all Pass.
 
# Deploy and test
Check [ReportPortal Operator README](https://github.com/waynesun09/reportportal-operator/blob/master/README.md) page for more detail.

# Conclusion
Build Ansible based Operator is easy with Operator SDK if you already have an Ansible role for deploying your application in k8s, the difficulties lie with understanding what Kubernetes APIs, Operator, OLM, Operator application is and understand the steps SDK create. Also, there might be missing parts like openAPI validation and CRD specs not easy to find, which better check with other [community operator projects](https://github.com/operator-framework/community-operators/) [6].

# Reference

[1] https://sdk.operatorframework.io/docs/#overview

[2] https://github.com/waynesun09/reportportal-openshift

[3] https://galaxy.ansible.com/waynesun09/reportportal_openshift

[4] https://github.com/waynesun09/reportportal-operator

[5] https://github.com/operator-framework/operator-registry

[6] https://github.com/operator-framework/community-operators/