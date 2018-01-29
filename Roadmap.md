**_Update: The Helm team now uses [github milestones](https://github.com/kubernetes/helm/milestones) to track the progress of the project._**

This is the official roadmap for the Kubernetes Helm project. Minor conversation on the roadmap can be handled on [Issue 694](https://github.com/kubernetes/helm/issues/694). Also roadmap items are tracked via [GitHub milestones](https://github.com/kubernetes/helm/milestones).

# 2.x Roadmap

## 2.3.0 (Open for small additions)

- Helm authentication and authorization [Proposal](https://github.com/kubernetes/helm/issues/1918)
- Helm plugin management [tracking issue](https://github.com/kubernetes/helm/issues/1977)
- Diff output for `helm upgrade` [issue](https://github.com/kubernetes/helm/issues/1781)
- Chart deprecation [issue](https://github.com/kubernetes/helm/issues/1963)

The definitive source of information is [the milestone](https://github.com/kubernetes/helm/milestone/30)

## 2.4.0 (Not finalized)

- Kubernetes 1.6 integration release
- Pluggable Tiller backends
- New template functions

## Additional 2.x releases

# 3.x Roadmap

This portion of the roadmap is a projection of things that may be added in the indefinite future, and which will definitely break the SemVer compatibility restraints on the 2.x model. It is here for discussion purposes, and does not reflect a finalized roadmap.

- [See open issues with milestone "Upcoming - Major"](https://github.com/kubernetes/helm/issues?q=is%3Aopen+is%3Aissue+milestone%3A%22Upcoming+-+Major%22)

***

# Historical Releases

Below are the Kubernetes Helm releases that have already occurred. They are retained here for record-keeping, and they are arranged newest-to-oldest.

# 2.0.x Roadmap
The current target release is: v2.0.0

## 2.0.x Patch Releases

From here, there may be any number of 2.0.x patch-level fixes. Patch releases follow the constraints of SemVer 2: Only bug fixes that do not alter the API, set of commands. Between client and server, any client patch release should be able to interoperate with any tiller patch release.



## 2.2.0

- Chart Testing MVP: Create a version of the `helm install --test` feature that will run tests in the cluster
- Diff output: `helm upgrade --diff` can print out a diff view of the changes to be made.
- Improved developer output: Commands like `helm install` will show better error messages on parse errors.
- SSL certificate management: Tiller SSL certificates can be managed

## 2.1.0

- Kubernetes 1.5 support
- Plugins: Implement Git-style shell drop-throughs
- Helm documentation: Add `helm docs` command to generate Markdown and Man pages from CLI documentation
- Namespaces: Allow Tiller to be installed in any namespace (not just kube-system)
- "Keep" annotation: Allow resource annotations that mark a resource as "keep", to be skipped during `helm delete`.

## 2.0.0 Final:

- Helm is stable, well tested, and documented.

## v2.0.0 RC-1:

- Proto definitions are finalized (no fields may be changed or deleted, no fields added until 2.1 development)
- ConfigMap storage is stable
- Tiller is stable
- Helm is stable
- The following are considered frozen until 2.1:
  - The cli commands (none may be added, removed, modified; output format should be stable)
  - Proto definitions
  - requirements.yaml, index.yaml, Chart.yaml
  - on-disk layout of charts
  - provenance file format
  - on-disk layout of $HELM_HOME
  - Protocol for chart repositories

## v2.0.0 Beta-1:

The focus of the Beta lifecycle is eliminating bugs, increasing stability, and improving documentation. To that end, Beta releases will occur when major improvements/fixes are made.

- Chart.yaml format is frozen (no add/remove/update of fields)
- Chart format is finalized (No fields modified between now and 2.1)
- Index format is finalized (No fields are modified or removed between now and 3.0, additions are okay)
- CLI names are finalized (No command names are modified or removed between now and 3.0, additions are okay)
- Template rendering of Go templates is finalized (Built-in variables are final, no functions may be deleted)
- `helm upgrade` and `helm rollback` become stable and predictable
- [ ] Draft of end-to-end documentation is complete

## v2.0.0 Alpha-5:

_These are "last call" features, that if pushed from Alpha.5 will go to 2.1_

- [x] Rollback and `helm rollback` features #1004
- [x] Version compatibility checking between client and server [#858](https://github.com/kubernetes/helm/issues/858) [#761](https://github.com/kubernetes/helm/issues/761)
- [x] Support `requirements.yaml` [#874](https://github.com/kubernetes/helm/issues/874)
- [x] UX improvements for Helm CLI [#1196](https://github.com/kubernetes/helm/issues/1196) [#1198](https://github.com/kubernetes/helm/issues/1198) [#1199](https://github.com/kubernetes/helm/issues/1199)
- [x] New `index.yaml` format [#1197](https://github.com/kubernetes/helm/issues/1197)

2.0.0 Alpha-4:

- [x] k8s API compatibility checks for charts #1001 
- [x] Binary release of `helm` client #999 
- [x] Helm  can generate`.prov` file with signature #983
- [x] `helm status` includes extended output #993 

2.0.0 Alpha-3:

- [x] ConfigMap-based storage of releases #656 
- [x] Rudimentary support for upgrading a release to a newer chart using `helm upgrade RELEASE` #690 
- [x] Implementation of namespaces that represents how we are going to do this for 2.0.0
- [x] Set up official chart repository & publish contribution process #700 

2.0.0 Alpha-2:

- [x] Global variables declared in values.toml files #630
- [x] Install a chart from a repository (`helm install -v myvalues.toml kubernetes-charts/nginx-0.1.0`)
- [x] Ability to test a chart for conformance using `helm lint`
- [x] Ability for helm to run as a package service for development using `helm serve`

2.0.0 Alpha-1:

- [x] Install Tiller into a running Kubernetes cluster with `helm init`
- [x] Locally configured environment with `helm init`
- [x] Functional chart format, along with a chart archive format
- [x] Functional release storage format
- [x] In-memory storage of releases within Tiller
- [x] Support for Kubernetes-based tunneling of Helm to Tiller
- [x] Ability to install a chart using `helm install CHART`    
- [x] Ability to list releases using `helm list`
- [x] Ability to get details of a release using `helm get`, `helm get manifest`, and `helm get values`
- [x] Ability to manage upstream repos with `helm repo add`, `helm repo delete`, `helm repo list`, and `helm update`
- [x] Ability to do a rudimentary search of package repos using `helm search` and fetch a package using `helm fetch`
- [x] Ability to create and package charts with `helm create` and `helm package`
