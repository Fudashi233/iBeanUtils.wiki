这个类涉及许多知识，WeakHashMap，弱引用，线程安全，快模式。这里简单分析下主要的两个方法。

```java
    @Override
    public V get(final Object key) {
        if (fast) { //如果是快模式，则不进行线程同步，线程不安全
            return (map.get(key));
        } else {
            synchronized (map) {
                return (map.get(key));
            }
        }
    }
```

```java
    @Override
    public V put(final K key, final V value) {
        if (fast) { //如果是快模式，则不保证一致性，不影响读线程的工作
            synchronized (this) {
                final Map<K, V> temp = cloneMap(map);
                final V result = temp.put(key, value);
                map = temp;
                return (result);
            }
        } else { //如果是慢模式，则保证一致性，影响读线程的工作
            synchronized (map) {
                return (map.put(key, value));
            }
        }
    }
```