
### Welcome to the tochka wiki!

---

[Casbah](http://mongodb.github.io/casbah/index.html)のラッパーです。

Casbahでfindした結果をCaseClassにマップして返したり、  
findの条件式をタイプセーフに書いたりできるようにしました。

こんな感じ。

```scala
// insert
Book.insert(Book(author="FooBar", title="HogeFuga", price=1200))

// find
val books: Seq[Book] = Book.where(_.author == "foo" && _.price >= 2000).find

// update
Book.where(_.title == "hoge").set(price := 1000).update

// remove
Book.where(_.price <= 1000).remove
```

これを実現するために、CaseClassとか、  
そのコンパニオンクラスとかを定義する必要があります。

詳しくは[Introduction](Introduction)からご参照ください。

---

* [Introduction](Introduction)

* [Setup](Setup)

* [Schema定義](DefSchema)

* [SchemaGeneratorPlugin](SchmeGeneratorPlugin)

* [CasbahDSLとの対比](CasbahDSLComparison)
