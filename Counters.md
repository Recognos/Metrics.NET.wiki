A counter is a simple 64-bit integer that can be incremented and decremented.

```csharp
    public class Cache
    {
        private static readonly Counter counter = Metric.Counter("ItemsInCache", Unit.Items);

        private void AddItems(object[] items)
        {
            counter.Increment(items.Length);
        }

        private void AddItem(object item)
        {
            counter.Increment();
        }

        private void RemoveItem(object item)
        {
            counter.Decrement();
        }
    }
```