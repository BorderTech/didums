# Change log

## Release in-progress

## 1.0.6
* Updated the following dependencies:
  * com.github.bordertech.common:qa-parent from 1.0.19 to 1.0.26
  * com.github.bordertech.config:config from 1.0.8 to 1.0.11
  * org.javassist:javassist from 3.22.0-CR2 to 3.33.0-GA
* Updated github actions as latest qa-parent generates json SBOM automatically.

## 1.0.5
* Latest qa-parent
* Switch from travis-ci to GitHub Actions #23
* Update HK2 dependency to the latest version that supports javax.inject API #24
* DidumsProvider and DidumsBinder do not need to be Serializable #25

## 1.0.4
* Latest qa-parent and dependencies

## 1.0.3
* Latest qa-parent and dependencies

## 1.0.2
* Update the Didums interface getService method so the default implementation is a generic type that extends the service type.

## 1.0.1
* Switch from circleCI to travis-ci
* Allow for services qualified with annotations to differentiate implementations.

## 1.0.0
* Initial version
