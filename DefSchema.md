
[Home](Home)

---

### Schema定義

普通にCaseClassを書きます。  
SeqやOption、CaseClassのネストも対応してます。

コンパニオンクラスはorz.mongo.tochka.Schema[T]をextendsします。  
コンパニオンクラスでは、CaseClassで定義した名前のCaseObjectを書き、  
フィールドの型に応じたorz.mongo.tochka.XXXXFieldをextendsします。

例）

```scala
import com.mongodb.casbah.Imports._

case class Child(numbers: Seq[Int])

case class Parent(text: String, child: Child, _id: Option[ObjectId])

object Parent extends Schema[Parent] {
  
  case object text extends StringField
  
  case object child extends AnyRefField[Child] {
    
    case object numbers extends SeqField[Int]("child")
    
  }
  
  case object _id extends IdField
  
}
```

orz.mongo.tochka.XXXXFieldには以下を用意してます。

* Boolean -> BoolField

* Int -> IntField

* Long -> LongField

* Double -> DoubleField

* String -> StringField

* Seq[T] -> SeqField[T]

* ObjectId -> IdField

* 上記以外 -> AnyRefField[Fieldの型]

このFieldクラスに `==` や `>` 、 `:=` などのメソッドが定義されていて、  
例えばIntFieldの `==` であれば、Intしか受け付けないようになってます。

なお、  
CaseClassではOptionでも、コンパニオンクラスで定義する場合は、  
Optionの値の型で定義します。

ネストしたCaseClassをコンパニオンクラスに定義する場合は、  
ネストされたCaseClassのフィールドのコンストラクタに、  
自信が属するCaseClassのフィールドの名前を渡します。

日本語で書くと意味不明ですが、上の例を見ればわかってもらえるかと。。。

ネストされたCaseClass、Childのnumbersに対応する  
SeqField[Int]で、"child"を渡してます。  
型の名前ではなく、フィールド名を渡す必要があるので、  
先頭が小文字の"child"になります。

    ここで渡した"child"は、Casbahのクエリに変換する際に使ってます。
    tochkaで
      Parent.where(_.child.numbers == Seq(1,2,3))...
    と書いたら、casbahの
      "child.numbers" $eq Seq(1,2,3)
    に変換しており、
    この変換時にフィール名のプレフィックスとして使います。

---

自前で書くのは面倒だと思いますので、  
[SchemaGeneratorPlugin](SchmeGeneratorPlugin)  
用意してます。

