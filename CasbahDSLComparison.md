
[Home](Home)

---

### CasbahDSLとの対比

Casbahの書き方とTochkaの書き方の比較。

---

##### $eq

```scala
implicit db = // ... MongoDBを生成、以降この行は省略

// Casbah
db("TestColl").find("price" $eq 10)

// Tochka
TestColl.where(_.price == 10).find
```

「==」はオーバーライドしているわけではないです。  
Anyでfinal指定されてるのでできない。

Intを引数にとる「==」メソッドを作ってます。  
戻り値の型は「Boolean」ではなく「WhereClause」という型を返すようになってます。

    TODO
    これ書いてて、whereメソッドのバグに気づいた。
    別のコレクションのWhereClauseをwhereメソッドで使えてしまう。。。

---

##### $ne

```scala
// Casbah
db("TestColl").find("price" $ne 1000)

// Tochka
TestColl.where(_.price != 1000).find
```

---

##### $gt, $gte

```scala
// Casbah
db("TestColl").find("price" $gt 10)
db("TestColl").find("price" $gte 10)

// Tochka
TestColl.where(_.price > 10).find
TestColl.where(_.price >= 10).find
```

---

##### $lt, $lte

```scala
// Casbah
db("TestColl").find("price" $gt 100)
db("TestColl").find("price" $gte 100)

// Tochka
TestColl.where(_.price < 100).find
TestColl.where(_.price <= 100).find
```

---

##### $in

```scala
// Casbah
db("TestColl").find("size" $in ("S", "M", "L"))

// Tochka
TestColl.where(_.size /+ Seq("S", "M", "L")).find
```

    $inに対応するメソッド名「/+」はかなり残念。
    ホントは「in」にしたかったが、
    「&&」や「||」と一緒に使う際の、演算子の優先順位の関係で
    こんなのになりました。。。

---

##### $nin

```scala
// Casbah
db("TestColl").find("size" $nin ("S", "XXL"))

// Tochka
TestColl.where(_.size /- Seq("S", "XXL")).find
```

    ホントは「notIn」にしたかったが、、、以下同文。

---

##### $all

```scala
// Casbah
db("TestColl").find("size" $all ("S", "M", "L"))

// Tochka
TestColl.where(_.size /++ Seq("S", "M", "L")).find
```

    ホントは「all」に、、、

---

##### $or

```scala
// Casbah
db("TestColl").find( $or( "price" $lt 5 $gt 1, "promotion" $eq true ) )

// Tochka
TestColl.where(_.price < 5 || _.price > 1 || _.promotion == true).find
```

---

##### $and

```scala
// Casbah
db("TestColl").find( $and( "price" $lt 5 $gt 1, "stock" $gte 1 ) )

// Tochka
TestColl.where(_.price < 5 && _.price > 1 && _.stock >= 1).find
```

---

##### $not

対応してません。  
必要性もあまり感じないので、今のところ対応する予定もなし。

---

##### $nor

対応してません。  
対応するかどうかは考え中。。。

```scala
// Casbah
db("TestColl").find( $nor( "price" $eq 1.99 , "qty" $lt 20, "sale" $eq true ) )

// Tochka ... not implemented
```

---

##### $exists

対応してません。  
CaseClassでスキーマを定義してしまっているので、必要ないはず。

    スキーマレスのDBでスキーマを定義してしまうことに対する葛藤はある。。。
    MongoDB使うなら、GroovyとかNodeJS使ったほうがいいと思う。

---

##### $mod

対応してません。  
どこでどういう使い方をするのか、何の役に立つのかよくわかってないので、  
今のところ対応予定なし。

---

##### $type

対応してません。  
CaseClassでスキーマを定義してしまっているので、必要ないはず。

---

##### $where

対応してません。  
あれば便利かもしれないが、、、今のところ対応予定なし。

---

##### $regex

```scala
// Casbah
db("TestColl").find("foo" $eq "^bar$".r)
db("TestColl").find("foo" $regex "^bar$")

// Tochka
TestColl.where(_.foo =~ "^bar$".r).find
```

当たり前だが、Stringのフィールドのみ。  
Casbahでは２通りの書き方があるが、  
TochkaではRegExpを引数にとる「=~」メソッドのみ。

---

##### $elemMatch

対応してません。  
対応するかどうか迷っているところ。

---

##### $size

対応してません。  
対応するかどうか迷っているところ。

---

その他Geospatial系、Update系のDSLはすべて未対応。
