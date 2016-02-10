Welcome to the atomicapp wiki!

Issues for GA:

## Unassigned
- [#18](https://github.com/projectatomic/atomicapp/issues/18)
    - RFE: given a collection of OpenShift templates (or Kubernetes JSON files) apply them all in service order first
- ~~[#252](https://github.com/projectatomic/atomicapp/issues/252)~~
    - ~~Add a `USER` in atomicapp image~~
- [#285](https://github.com/projectatomic/atomicapp/issues/285)
    - document/extend placeholder file handling doc
- [#296](https://github.com/projectatomic/atomicapp/issues/296)
    - doc: patterns for using Nulecule Spec

## Assigned to multiple people group
- [#319](https://github.com/projectatomic/atomicapp/issues/319)     --> assigned to dustymabe
    - [#421](https://github.com/projectatomic/atomicapp/issues/421) --> assigned to rtnpro 
    - [#428](https://github.com/projectatomic/atomicapp/issues/428) --> assigned to rtnpro
    - [#429](https://github.com/projectatomic/atomicapp/issues/429) --> assigned to rtnpro
    - Remove running components if one component fails

## Assigned to cdrage in order of priority (high to low)
- ~~[#62](https://github.com/projectatomic/atomicapp/issues/62)~~ 
    - ~~We need an implementation of Nulecule's Storage Requirements~~
- [#134](https://github.com/projectatomic/atomicapp/issues/134)
    - refactor logging
    - __STATUS: COMPLETED, AWAITING REVIEW__
- ~~[#397](https://github.com/projectatomic/atomicapp/issues/397)~~
    - ~~Changing namespace format to namespace_IMAGENAME_hashvalue~~
- [#398](https://github.com/projectatomic/atomicapp/issues/398)
    - Nested atomicapp applications error on the same namespace
- ~~[#380](https://github.com/projectatomic/atomicapp/issues/380)~~
    - ~~If there's only one provider, provided, we should default to it.~~
- ~~[#331](https://github.com/projectatomic/atomicapp/issues/331)~~
    - ~~Different set of config data passed from NuleculeBase config to providers.~~
    - __This will be added post-GA__


## Assigned to dustymabe in order of priority (high to low)
- [#159](https://github.com/projectatomic/atomicapp/issues/159)
    - Atomicapp image "LABEL INSTALL" should prepare to run rather than unpack
- ~~[#184](https://github.com/projectatomic/atomicapp/issues/184)~~
    - ~~"Install" UX/workflow~~
- ~~[#321](https://github.com/projectatomic/atomicapp/issues/321)~~
    - ~~"OpenShift Integration support"~~
- [#462](https://github.com/projectatomic/atomicapp/issues/462)
    - native openshift: support for passing in answers.conf
- ~~[#396](https://github.com/projectatomic/atomicapp/issues/396)~~
    - ~~Disable option to stop from a Nulecule image name~~
- [#290](https://github.com/projectatomic/atomicapp/issues/290)
    - document the behavior of `atomicapp verbs` and the states an atomicapp may have
- ~~[#400](https://github.com/projectatomic/atomicapp/issues/400)~~
    - ~~Bring back install to destination from Nulecule metadata~~

## Assigned to rtnpro in order of priority (high to low)
- ~~[#332](https://github.com/projectatomic/atomicapp/issues/332)~~
    - ~~Should ordering matter for options?~~
- [#389](https://github.com/projectatomic/atomicapp/issues/389)
    - Stopping on Docker provider should remove the containers
    - __STATUS: POSTPONED - > Technical limitations mean we can't do this right now__
- [#423](https://github.com/projectatomic/atomicapp/issues/423)
    - Refactor ANSWERS to improve support for nested Nulecule applications
- ~~[#459](https://github.com/projectatomic/atomicapp/issues/459)~~
    - ~~Add unit tests for OpenShift API provider~~
- ~~[#461](https://github.com/projectatomic/atomicapp/issues/461)~~
    - ~~native openshift: support for nested nulecule applications~~
- [#378](https://github.com/projectatomic/atomicapp/issues/378)
    - You should be able to provide a default provider within Nulecule assigned to @rtnpro

## Assigned to kadel in order of priority (high to low)
- ~~[#358](https://github.com/projectatomic/atomicapp/issues/358) --> Might be fixed by openshift API work~~
    - ~~Only one openshift template artifact processed~~
- ~~[#458](https://github.com/projectatomic/atomicapp/issues/458)~~
    - ~~Implement stop for OpenShift API provider~~
- [#295](https://github.com/projectatomic/atomicapp/issues/295)
    - RFE: openshift: automatically create a routeConfig from a prameter