_**Base tag:**_ v1.3.8-beta.0

_**Base branch:**_ release-1.3

_**Tag:**_ [v1.3.8-hpe.4](https://github.com/hpcloud/kubernetes/releases/tag/v1.3.8-hpe.4)

_**Branch:**_ [hpe-release-1.3.8](https://github.com/hpcloud/kubernetes/commits/hpe-release-1.3.8)

## This build has the following new changes carried over from 1.3.7-hpe.1:

**vSphere zones fix**

https://github.com/kubernetes/kubernetes/pull/32147

**OpenStack config-drive and Zones fix**

https://github.com/kubernetes/kubernetes/pull/31671

## This build has the following new changes carried over from 1.3.8-hpe.1 (since 1.3.7-hpe.1):

**Node-ip arg in kubelet not used when using cloud provider**

Issue: https://github.com/kubernetes/kubernetes/issues/23568

Upstream PR: https://github.com/kubernetes/kubernetes/pull/33123

Downstream PR: https://github.com/hpcloud/kubernetes/pull/18

**AWS mounting the wrong volume**

Underlying issue: https://github.com/kubernetes/kubernetes/issues/29324

1.3 backport PR: https://github.com/kubernetes/kubernetes/pull/33149

1.3 backport PR: https://github.com/kubernetes/kubernetes/pull/33142

1.3 backport PR: https://github.com/kubernetes/kubernetes/pull/33150

**OpenStack: Security Group Rule Generation for Load Balancer**

Upstream PR: https://github.com/kubernetes/kubernetes/pull/31921

Downstream Cherry-Pick: https://github.com/hpcloud/kubernetes/pull/14

**CAPS-990 -  Cinder device reported incorrectly**

Upstream PR: https://github.com/kubernetes/kubernetes/pull/33270

Downstream PR: https://github.com/hpcloud/kubernetes/pull/16

## This build has the following new changes carried over from 1.3.8-hpe.2 (since 1.3.7-hpe.1):

**Replace Load Balancer Security Groups**

PR: https://github.com/hpcloud/kubernetes/pull/19

Source: https://github.com/grahamhayes/kubernetes/commit/7f4b2547bd7d17f1c8794c906f42ebe1cb5c49dc

## This build has the following changes/backports (since 1.3.8-hpe.2):

**Corect filtering of OpenStack LBaaS resources to delete**

https://github.com/hpcloud/kubernetes/pull/20

## This build has the following **new** changes/backports (since 1.3.8-hpe.3):

**OpenStack LBaaSV2: EnsureLoadBalancer now updates instead of recreates existing LBs**

https://github.com/kubernetes/kubernetes/pull/33276