# Third-Party Notices
Java Template Project includes or depends on the third-party components below.
Each component stays under its own license terms, not under this repository's license.

## Bundled Components
This repository includes no third-party components.

## Runtime Dependencies
[libs.versions.toml](gradle/libs.versions.toml) declares these packages; support.java is the only runtime dependency, the rest serve tests and the build.

| Package                                    | Version | License           | Source                                                                                            |
| :----------------------------------------- | :------ | :---------------- | :------------------------------------------------------------------------------------------------ |
| com.pellicciotta:support.java              | 1.0.0   | MIT               | [support.java](https://github.com/gpellicciotta/support.java)                                     |
| org.junit.jupiter:junit-jupiter-api        | 6.1.3   | EPL-2.0           | [Maven Central](https://central.sonatype.com/artifact/org.junit.jupiter/junit-jupiter-api)        |
| org.junit.jupiter:junit-jupiter-engine     | 6.1.3   | EPL-2.0           | [Maven Central](https://central.sonatype.com/artifact/org.junit.jupiter/junit-jupiter-engine)     |
| org.junit.platform:junit-platform-launcher | 6.1.3   | EPL-2.0           | [Maven Central](https://central.sonatype.com/artifact/org.junit.platform/junit-platform-launcher) |
| com.puppycrawl.tools:checkstyle            | 14.3.0  | LGPL-2.1-or-later | [Maven Central](https://central.sonatype.com/artifact/com.puppycrawl.tools/checkstyle)            |
| com.diffplug.spotless                      | 8.10.1  | Apache-2.0        | [Gradle Plugin Portal](https://plugins.gradle.org/plugin/com.diffplug.spotless)                   |
