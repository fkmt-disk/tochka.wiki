
[Home](Home)

---

### SchmeGeneratorPlugin

1. セットアップします。

2. データ（CaseClass）の構造をXMLで書きます。

3. sbtで「schemaGen」コマンドをたたきます。

---

##### 1. セットアップ

`project/plugins.sbt`に以下を追記します。

```scala
lazy val root = project.in(file(".")).dependsOn(
  uri("git://github.com/fkmt-disk/tochka-schema-generator.git#v0.1")
)
```

`build.sbt`でプラグインを有効化します。

```scala
enablePlugins(SchemaGenaratorPlugin)
```

データの構造をXMLで書きますが、そのXMLのパスを以下にように指定します。

```scala
settings(
  ...
  SchemaGenaratorPlugin.schemaConf := "conf/tochka-schema.xml"
)
```

指定しない場合のデフォルトは`./tochka-schema.xml`になります。

[Setup](Setup)も参照してください。

---

##### 2. データ構造をXMLで書く

以下のような感じです。

```xml
<tochka>
  <package name="tochka.test.schema">
    <class name="Book" schema="true">
      <field name="title" type="String"/>
      <field name="author" type="String"/>
      <field name="publisher" type="Option[.Publisher]" default="None"/>
    </class>
    <class name="Publisher">
      <field name="name" type="String"/>
      <field name="address" type="String"/>
      <field name="price" type="Int"/>
    </class>
  </package>
</tochka>
```

見たままですが。

`<class>`のschemaにtrueにすると、  
コンパニオンクラスがSchema[T]をextendsするようになります。

ネストするCaseClassにはschema=falseにします（省略するとfalseです）。

`<field>`のtypeには型を指定しますが、  
同じパッケージにあるクラスの場合は、パッケージ名を省略して「.」と書けます。

上の例だと、Publisherは同パッケージなので、「.Publisher」のように書けます。

`com.mongodb.casbah.Imports._`が常にimportされるので  
`ObjectId`の場合もパッケージ名を省略できます。

---

##### 3. schemaGenする

「schemaGen」すると、`src/main/scala`の下に  
CaseClassとコンパニオンクラスが生成されます。

2.で挙げた例の場合、以下のようなクラスが生成されます。


```scala
// src/main/scala/tochka/test/schema/Book.scala
package tochka.test.schema

import com.mongodb.casbah.Imports._

import orz.mongo.tochka._

case class Book(
  title: String,
  author: String,
  publisher: Option[tochka.test.schema.Publisher] = None
)

object Book extends Schema[Book] {
  case object title extends StringField
  case object author extends StringField
  case object publisher extends AnyRefField[tochka.test.schema.Publisher] {
    case object name extends StringField
    case object address extends StringField
    case object price extends IntField
  }
}
```

```scala
// src/main/scala/tochka/test/schema/Publisher.scala
package tochka.test.schema

import com.mongodb.casbah.Imports._

import orz.mongo.tochka._

case class Publisher(
  name: String,
  address: String,
  price: Int
)
```

PublisherはBookにネストされるCaseClassなので、  
直接`Publisher.findAll`のようなことはできません。  
そのため、コンパニオンクラスは作られません。  
この辺の指定を`<class>`のschema属性でコントロールします。

