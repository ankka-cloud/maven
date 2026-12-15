# maven.ankka.cloud

The Maven repository of [ankka](https://github.com/ankka-cloud/ankka): its Scala libraries and its Java and
Kotlin SDKs, under the group `cloud.ankka`. These files are served at `https://maven.ankka.cloud`, and
reading them needs no account.

A project made by `ankka init` names the repository already. In a build of your own, add it beside Maven
Central, which holds everything else:

```scala
resolvers += "ankka" at "https://maven.ankka.cloud"
```

```kotlin
maven("https://maven.ankka.cloud") { content { includeGroup("cloud.ankka") } }
```

```xml
<repository>
  <id>ankka</id>
  <url>https://maven.ankka.cloud</url>
</repository>
```

Only ankka's release workflow writes here. Every file is signed, and a published version is never changed
or removed. Issues and changes belong in [ankka-cloud/ankka](https://github.com/ankka-cloud/ankka).
