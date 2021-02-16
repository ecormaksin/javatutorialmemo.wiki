# Interfaces

中核となるコレクションのインターフェイスは階層構造になっている。

```markdown
Collection
├Set
│└SortedSet
├List
├Queue
└Deque

Map
└SortedMap
```

Mapは真のコレクションではない。
コレクションのインターフェイスはジェネリクス型として定義されている。
