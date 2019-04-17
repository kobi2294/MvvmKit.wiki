# The Indexers Package
## Overview
This package contains classes that help to create indexed properties. You can use `ReadonlyIndexer` for index properties that only support the `get` clause, or `WriteableIndexer` for read-write index properties. We can build indexers using dictionaries, or using getter and setter methods.

## Example
The following class represents a league of soccer teams. It exposes a property called `Scores` that can be used to query the score of each team. 
```C#
    public class League
    {
        private Dictionary<string, int> _scores = new Dictionary<string, int>();

        public IReadOnlyIndexer<string, int> Scores { get; }

        public League()
        {
            Scores = MvvmKit.Indexers.ReadOnly(_scores);
        }
    }
```

Now you can use it as follows:
```C#
    public static class IndexerDemo
    {
        public static void Run()
        {
            var league = new League();
            var liverpoolScore = league.Scores["Liverpool"];
        }
    }
```

What if we wanted to allow access to the score both by team name, or by ordinal number? We can build a multi-key indexer, as follows: 
```C#
    public class League
    {
        private Dictionary<string, int> _scores = new Dictionary<string, int>();

        public IReadOnlyIndexer<string, int, int> Scores { get; }

        public League()
        {
            Scores = MvvmKit.Indexers.ReadOnly(_scores)
                                     .And((int i) => _scores.ElementAt(i).Value);
        }
    }
```
Now we can access the score using team name, or ordinal index:
```C#
    public static class IndexerDemo
    {
        public static void Run()
        {
            var league = new League();
            var liverpoolScore = league.Scores["Liverpool"];
            var firstTeamScore = league.Scores[0];
        }
    }
```

## Interfaces
The package includes the following interfaces

| Name | Description |
| ---- | ----------- |
| `IReadOnlyIndexer<K, T>` | Exposes a collection of values of type `T` using keys of type `K` |
| `IReadOnlyIndexer<K1, K2, T>` | Exposes a collection of values of type `T` using 2 sets of keys of types `K1`, `K2` |
| `IReadOnlyIndexer<K1, K2, K3, T>` | The same with 3 sets of keys |
| `IReadOnlyIndexer<K1, K2, K3, K4, T>` | The same with 4 sets of keys |
| `IReadOnlyIndexer<K, T>` | Exposes a collection of values of type `T` using keys of type `K` |
| `IWriteableIndexer<K, T>` | The same as it's readonly counterpart, but the values may also be modified using the key |
| `IWriteableIndexer<K1, K2, T>` | The same as it's readonly counterpart, but the values may also be modified using the key |
| `IWriteableIndexer<K1, K2, K3, T>` | The same as it's readonly counterpart, but the values may also be modified using the key |
| `IWriteableIndexer<K1, K2, K3, K4, T>` | The same as it's readonly counterpart, but the values may also be modified using the key |
