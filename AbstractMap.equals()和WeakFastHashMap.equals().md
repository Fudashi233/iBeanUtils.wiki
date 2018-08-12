# 一个典型的equals方法
一个典型的equals方法应该支持如下性质：
* **自反性**：对于非 null 的对象 x，必须有 x.equals(x)=true；
* **对称性**：如果 x.equals(y)=true，那么 y.equals(x) 必须也为true；
* **传递性**：如果 x.equals(y)=true 而且 y.equals(z)=true，那么x.equals(z) 必须为true；
* **非空校验**：对于非 null 的对象 x，一定有x.equals(null)=false
* **类型校验**：类型不一致，返回false

所以，实现模板如下
```java
public boolean equals(Object obj) {
    // 自反性校验
    if(obj == this) {
        return true;
    }
    // 类型校验，非空校验
    if(!(obj instanceof this.getClass())) {
        return false;
    } 
    // 对称性，传递性
    // ...随机应变吧大兄弟！
}
```


# AbstractMap.equals()
```java
    public boolean equals(Object o) {
        // 自反性校验 //
        if (o == this)
            return true;

        // 类型校验，非空校验
        if (!(o instanceof Map))
            return false;

        // 对称性，传递性 //
        Map<?,?> m = (Map<?,?>) o;
        if (m.size() != size())
            return false;

        try {
            Iterator<Entry<K,V>> i = entrySet().iterator();
            while (i.hasNext()) {
                Entry<K,V> e = i.next();
                K key = e.getKey();
                V value = e.getValue();
                if (value == null) { // 正确判定是键值对不存在还是值为空的情况
                    if (!(m.get(key)==null && m.containsKey(key)))
                        return false;
                } else {
                    if (!value.equals(m.get(key)))
                        return false;
                }
            }
        } catch (ClassCastException unused) {
            return false;
        } catch (NullPointerException unused) {
            return false;
        }

        return true;
    }

```

# WeakFastHashMap.equals()
```java
    @Override
    public boolean equals(final Object o) {
        // Simple tests that require no synchronization
        if (o == this) {
            return (true);
        } else if (!(o instanceof Map)) {
            return (false);
        }
        final Map<?, ?> mo = (Map<?, ?>) o;

        // Compare the two maps for equality
        if (fast) { //快模式，不保证一致性，实现原理与AbstractMap.equals()一致
            if (mo.size() != map.size()) {
                return (false);
            }
            for (final Map.Entry<K, V> e : map.entrySet()) {
                final K key = e.getKey();
                final V value = e.getValue();
                if (value == null) {
                    if (!(mo.get(key) == null && mo.containsKey(key))) {
                        return (false);
                    }
                } else {
                    if (!value.equals(mo.get(key))) {
                        return (false);
                    }
                }
            }
            return (true);

        } else {
            synchronized (map) { // 慢模式，保证一致性，实现原理与AbstractMap.equals()一致
                if (mo.size() != map.size()) {
                    return (false);
                }
                for (final Map.Entry<K, V> e : map.entrySet()) {
                    final K key = e.getKey();
                    final V value = e.getValue();
                    if (value == null) {
                        if (!(mo.get(key) == null && mo.containsKey(key))) {
                            return (false);
                        }
                    } else {
                        if (!value.equals(mo.get(key))) {
                            return (false);
                        }
                    }
                }
                return (true);
            }
        }
    }

```