
[Home](Home)

---

### Setup

build.sbtにTochkaとSchemaGeneratorPluginの依存を設定します。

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
