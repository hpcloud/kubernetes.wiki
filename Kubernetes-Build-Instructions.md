## New build based on existing internal branch
* Using the appropriate internal release branch (e.g. hpe-release-1.3.8) add required commits (back-ports/cherry picks)
* Add tag on final commit - this denotes the last commit in the released version (e.g. v1.3.8-hpe.8)
e.g. ```git tag hpe-release-1.3.8 v1.3.8-hpe.8```
* Push tag e.g. ```git push origin v1.3.8-hpe.8```
* Build Kubernetes packages: ```make quick-release```


## New build based on new upstream release tag
* Create new branch in hpcloud/kubernetes repo based on appropriate release tag in k8/kubernetes (e.g. v1.4.3)
* Add required commits on top of Kubernetes official release tag commit
* Follow steps on [New build based on existing internal branch](https://github.com/hpcloud/kubernetes/wiki/Kubernetes-Build-Instructions#new-build-based-on-existing-internal-branch-eg-hpe-release-138)