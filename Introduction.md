
[Home](Home)

---

### Introduction

例として、以下のようなCaseClassのデータを、MongoDBに登録してみます。

```scala
case class Book(title: String, author: String, price: Int)
```

CaseClassをTochkaで使うために、以下のようなコンパニオンクラスを定義します。

```scala
import orz.mongo.tochka._
object Book extends Schema {
  case object title extends StringField
  case object author extends StringField
  case object price extends IntField
}
```

StringFieldやIntFieldはorz.mongo.tochka._でimportしてます。  
他にもLongFieldやSeqFieldなどがあります。

このコンパニオンクラスを生成するSBTプラグインも作ってます。  
[SchemaGeneratorPlugin](SchmeGeneratorPlugin)

---

##### Insert

まず、TochkaはCasbahのラッパーなので、Casbahをimportします。

```scala
import com.mongodb.casbah.Imports._
```

MongoDBとの接続処理などはCasbahでやります。

localhostにMongoDBがあって、DB「test」に接続する場合は、以下のようになります。

```scala
val client: MongoClient = MongoClient("localhost", 27017)
implicit db: MongoDB = client("test")
```

MongoDBとの接続方法の詳細はCasbahのドキュメントを参照してください。

MongoDB型の変数をimplicitで定義していますが、  
これはinsert/find/update/removeの定義が、以下のようになっているためです。

```scala
// updateの場合。findやremoveも同じ感じです。
def update(implicit db: MongoDB): Int
```

InsertするCaseClassを作り、コンパニオンのinsertメソッドに渡すとInsertされます。

```scala
val book = Book(title = "FooBar", author = "HogeHuga", price = 2000)
Book.insert(book)
```

mongoコマンドでInsertの結果を見ると、以下のようになります。

```javascript
> db.Book.find()
{ "_id" : ObjectId("..."), "title" : "Foobar", "author" : "Hogefuga", "price" : 2000 }
```

CaseClass名がそのままコレクション名になります。  
CollectionNameアノテーションをつけて  
明示的にコレクション名を指定することもできます。

その他、Schema定義については[こちら](DefSchema)。

---

##### Find

全件取得するとき。

```scala
val books: Seq[Book] = Book.findAll
```

条件指定して取得するとき。

```scala
val books: Seq[Book] = Book.where(_.title == "Foobar" && _.price >= 1000).find
```

whereの中で使っているプレイスホルダーのアンダースコアの型は、  
CaseClassのコンパニオンクラスです。

省略しないで書くと、以下のようになります。

```scala
val books: Seq[Book] = Book.where {
  (bk0: Book.type, bk1: Book.type) =>
    bk0.title == "Foobar" && bk1.price >= 1000
}.find
```

型がBook.typeになっているのはCaseClassでなく、コンパニオンの型だから。

アンダースコアは22個まで使えます。  
そんなに使わないと思うけど。

１件だけ取りたいときはfindOneを使います。

```scala
val book: Book = Book.where(_.title == "Foobar" && _.price >= 1000).findOne
```

---

##### Update

更新。

```scala
Book.where(_.author == "Hogefuga").set(_.price := 100000).update
```

where句はfindと同じです。  
setも仕組みは一緒で、プレイスホルダーで使ってるのは  
コンパニオンクラスになります。

set句では代入演算子(=)ではなく:=を使います。

更新対象となるドキュメントがないときにInsertする、Upsertを使いたい場合。

```scala
Book.where(_.author == "Hogefuga").set(_.price := 100000).upsert
```

updateをupsertにするだけです。

---

##### Remove

削除。

```scala
Book.where(_.author == "Hogefuga").remove
```

ほぼ同じです。  
findやupdateの代わりにremoveにするだけ。

全件削除する場合。

```scala
Book.drop
```
