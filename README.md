# Micronaut Kubernetes - With Support for Kubernetes Java Client 24.0.0

This version was created to handle support for the Kubernetes Java Client `24.0.0` as the highest micronaut 4 version (`v7.2.0`) is using `22.0.1` per the `gradle/libs.versions.toml`

## Setup

The code will not build without the following setup from the root path of the project

First stop any existing daemons
```
./gradlew --stop
```

Then increase the size of the yaml buffers

```
export JAVA_TOOL_OPTIONS="-DmaxYamlCodePoints=134217728"
```

## Building the patch
Then to build - just build the client as there are a bunch of watch api related issues

```
./gradlew clean :micronaut-kubernetes-client:build -x checkstyleMain
```

You can then check that the v24.0.0 library has been compiled against
```
./gradlew :micronaut-kubernetes-client:dependencies --configuration runtimeClasspath | grep "client-java"
```

which should show
```
Picked up JAVA_TOOL_OPTIONS: -DmaxYamlCodePoints=134217728
+--- io.kubernetes:client-java:24.0.0
|    +--- io.kubernetes:client-java-api:24.0.0
|    +--- io.kubernetes:client-java-proto:24.0.0

```

[![Maven Central](https://img.shields.io/maven-central/v/io.micronaut.kubernetes/micronaut-kubernetes-discovery-client.svg?label=Maven%20Central)](https://search.maven.org/search?q=g:%22io.micronaut.kubernetes%22%20AND%20a:%22micronaut-kubernetes-discovery-client%22)
![Snapshot](https://img.shields.io/badge/dynamic/xml?color=yellow&label=Snapshot&query=%2F%2Fmetadata%2Fversioning%2Flatest&url=https%3A%2F%2Fs01.oss.sonatype.org%2Fcontent%2Frepositories%2Fsnapshots%2Fio%2Fmicronaut%2Fkubernetes%2Fmicronaut-kubernetes-client%2Fmaven-metadata.xml)
[![Build Status](https://travis-ci.org/micronaut-projects/micronaut-kubernetes.svg?branch=master)](https://travis-ci.org/micronaut-projects/micronaut-kubernetes)
[![Revved up by Develocity](https://img.shields.io/badge/Revved%20up%20by-Develocity-06A0CE?logo=Gradle&labelColor=02303A)](https://ge.micronaut.io/scans)

This project includes integration between [Micronaut](http://micronaut.io) and [Kubernetes](https://kubernetes.io).

## Documentation

See the [Documentation](https://micronaut-projects.github.io/micronaut-kubernetes/latest/guide) for more information.

See the [Snapshot Documentation](https://micronaut-projects.github.io/micronaut-kubernetes/snapshot/guide) for the 
current development docs.

## Contributing Code

If you wish to contribute to the development of this project please read the [CONTRIBUTING.md](CONTRIBUTING.md)

## Snapshots and Releases

Snaphots are automatically published to [JFrog OSS](https://s01.oss.sonatype.org/content/repositories/snapshots/io/micronaut/) using [Github Actions](https://github.com/micronaut-projects/micronaut-kubernetes/actions).

See the documentation in the [Micronaut Docs](https://docs.micronaut.io/latest/guide/index.html#usingsnapshots) for how to configure your build to use snapshots.

Releases are published to JCenter and Maven Central via [Github Actions](https://github.com/micronaut-projects/micronaut-kubernetes/actions).

A release is performed with the following steps:

* [Publish the draft release](https://github.com/micronaut-projects/micronaut-kubernetes/releases). There should be already a draft release created, edit and publish it. The Git Tag should start with `v`. For example `v1.0.0`.
* [Monitor the Workflow](https://github.com/micronaut-projects/micronaut-kubernetes/actions?query=workflow%3ARelease) to check it passed successfully.
* Celebrate!
