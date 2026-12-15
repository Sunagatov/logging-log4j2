<!---
 Licensed to the Apache Software Foundation (ASF) under one or more
 contributor license agreements.  See the NOTICE file distributed with
 this work for additional information regarding copyright ownership.
 The ASF licenses this file to You under the Apache License, Version 2.0
 (the "License"); you may not use this file except in compliance with
 the License.  You may obtain a copy of the License at

      http://www.apache.org/licenses/LICENSE-2.0

 Unless required by applicable law or agreed to in writing, software
 distributed under the License is distributed on an "AS IS" BASIS,
 WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 See the License for the specific language governing permissions and
 limitations under the License.
-->

# [Apache Log4j 2](https://logging.apache.org/log4j/2.x/)

Apache Log4j 2 is an upgrade to Log4j that provides significant improvements over its predecessor, Log4j 1.x,
and provides many of the improvements available in Logback while fixing some inherent problems in Logback's architecture.

[![Maven Central](https://img.shields.io/maven-central/v/org.apache.logging.log4j/log4j-api.svg)](https://central.sonatype.com/artifact/org.apache.logging.log4j/log4j-api)
[Upstream workflows](https://github.com/apache/logging-log4j2/actions) · [Upstream releases](https://logging.apache.org/log4j/2.x/download.html)

## 🍴 About this fork

This is [Zufar Sunagatov’s fork](https://github.com/Sunagatov/logging-log4j2) of [Apache Log4j](https://github.com/apache/logging-log4j2). Use the [Apache issue tracker](https://github.com/apache/logging-log4j2/issues) for upstream reports and the [official downloads](https://logging.apache.org/log4j/2.x/download.html) for releases.

### 🔍 Follow a log message

Compare the [Logger API](log4j-api/src/main/java/org/apache/logging/log4j/Logger.java) that applications call with the [Core implementation](log4j-core/src/main/java/org/apache/logging/log4j/core/Logger.java). Then use the [build guide](BUILDING.md) to explore the modules locally.

<div align="center">
  <p><strong>☕ Support Zufar’s work on this personal fork</strong></p>
  <p>
    <a href="https://buymeacoffee.com/lucky_1uck">
      <img src="https://img.shields.io/badge/Support_the_project-FFDD00?style=for-the-badge&amp;logo=buymeacoffee&amp;logoColor=black" alt="Support the project" width="260" height="40">
    </a>
  </p>
  <p><sub>Contributions through this button go to Zufar Sunagatov. Apache Software Foundation donations are separate.</sub></p>
</div>

---

## Pull Requests on GitHub

By sending a pull request you grant the Apache Software Foundation sufficient rights to use and release the submitted
work under the Apache license. You grant the same rights (copyright license, patent license, etc.) to the
Apache Software Foundation as if you have signed a Contributor License Agreement. For contributions that are
judged to be non-trivial, you will be asked to sign a Contributor License Agreement.

## Usage

See the [installation guide](https://logging.apache.org/log4j/2.x/manual/installation.html)
to select the appropriate dependencies for your application.

Basic usage of the `Logger` API:

```java
package com.example;

import org.apache.logging.log4j.Logger;
import org.apache.logging.log4j.LogManager;

public class Example {
    private static final Logger LOGGER = LogManager.getLogger();

    public static void main(String... args) {
        String thing = args.length > 0 ? args[0] : "world";
        LOGGER.info("Hello, {}!", thing);
        LOGGER.debug("Got calculated value only if debug enabled: {}", () -> doSomeCalculation());
    }

    private static Object doSomeCalculation() {
        // do some complicated calculation
    }
}
```

And an example `log4j2.xml` configuration file:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Configuration>
  <Appenders>
    <Console name="Console" target="SYSTEM_OUT">
      <PatternLayout pattern="%d{HH:mm:ss.SSS} [%t] %-5level %logger{36} - %msg%n"/>
    </Console>
  </Appenders>
  <Loggers>
    <Logger name="com.example" level="INFO"/>
    <Root level="error">
      <AppenderRef ref="Console"/>
    </Root>
  </Loggers>
</Configuration>
```

## Documentation

The [Log4j manual](https://logging.apache.org/log4j/2.x/manual/index.html) covers
configuration, layouts, appenders and integration with other logging APIs.

## Requirements

Check [the project build guide](BUILDING.md) for this source tree and the
[installation guide](https://logging.apache.org/log4j/2.x/manual/installation.html)
for the runtime requirements of your chosen release.

## License

Apache Log4j 2 is distributed under the [Apache License, version 2.0](https://www.apache.org/licenses/LICENSE-2.0.html).

## Download

Use the [official download page](https://logging.apache.org/log4j/2.x/download.html)
for release archives and verification information.

## Issue Tracking

Issues, bugs, and feature requests should be submitted to [the issue tracker](https://github.com/apache/logging-log4j2/issues).

Pull requests on GitHub are welcome, but please open a ticket in the issue tracker first, and mention the issue in the pull request.

## Building From Source

See [the detailed build instructions](BUILDING.md) to build the project and website from source.

## Contributing

We love contributions!
Take a look at [our contributing page](CONTRIBUTING.md).
