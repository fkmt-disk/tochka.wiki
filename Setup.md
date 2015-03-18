
[Home](Home)

---

### Setup

project/plugins.sbtに以下を記載し、

```scala
lazy val root = project.in(file(".")).dependsOn(
  uri("git://github.com/fkmt-disk/tochka-schema-generator.git#v0.1")
)
```

build.sbtにTochkaの依存を追加して、SchemaGeneratorPluginを有効にします。

```scala
lazy val root = (project in file("."))
  .dependsOn(
    RootProject(uri("git://github.com/fkmt-disk/tochka.git#v0.1"))
  )
  .enablePlugins(
    SchemaGenaratorPlugin
  )
  .settings(
    name := "tochka-test",
    version := "1.0",
    scalaVersion := "2.11.5",
    SchemaGenaratorPlugin.schemaConf := "conf/tochka-schema.xml"
  )
```
