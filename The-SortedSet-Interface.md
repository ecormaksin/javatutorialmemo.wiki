# The SortedSet Interface

## Range-view Operations

Listインターフェイスと違って、range-viewの操作は背後にあるSortedSetが直接変更された場合も有効。range viewのendpointは背後にある集合の特定の要素ではなく、要素の領域に対する絶対位置のポインターであるため。

ListのsubListと同様、SortedSetのsubSetも下限は含むが上限は含まない。しかし、上限のパラメーターに"\0"を付加すると、抽出したい上限も含めることができる。下限についても"\0"を付加することで、含めないようにできる。

```java
int count = dicrionary.subSet("doorbell", "pickle").size(); // "pickle"を含まない

count = dicrionary.subSet("doorbell", "pickle\0").size(); // "pickle"を含む

count = dicrionary.subSet("doorbell\0", "pickle").size(); // "doorbell"と"pickle"を含まない
```
