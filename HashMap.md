[HashMap source code ](https://github.com/jungsook/openj9-openjdk-jdk9/blob/openj9/jdk/src/java.base/share/classes/java/util/HashMap.java)

```
public class HashMap<K,V> extends AbstractMap<K,V>
    implements Map<K,V>, Cloneable, Serializable {

    static final int DEFAULT_INITIAL_CAPACITY = 1 << 4; // aka 16
    static final int TREEIFY_THRESHOLD = 8;  // when to treeify the hash 
    static final float DEFAULT_LOAD_FACTOR = 0.75f; // when to resize hash 

    static class Node<K,V> implements Map.Entry<K,V> {
        final int hash;
        final K key;
        V value;
        Node<K,V> next;

        public final int hashCode() {
            return Objects.hashCode(key) ^ Objects.hashCode(value);
        }
 
        // computes key.hashCode() and spreads (XORs) higher bits of hash to lower.
        // the table uses power-of-two masking, sets of hashes that vary only in bits above the current mask will always collide. 
        //  [Why do XOR in hash?](https://stackoverflow.com/questions/5889238/why-is-xor-the-default-way-to-combine-hashes) : 
XORing two numbers with roughly random distribution results in another number still with roughly random distribution, but which now depends on the two values. 
At each bit of the two numbers to combine, a 0 is output if the two bits are equal, else a 1. In other words, in 50% of the combinations, a 1 will be output. So if the two input bits each have a roughly 50-50 chance of being 0 or 1, then so too will the output bit.
        // >>> in java means unsigned shift. 
        static final int hash(Object key) {
            int h;
            return (key == null) ? 0 : (h = key.hashCode()) ^ (h >>> 16);
        }

      // Returns a power of two size for the given target capacity.
      static final int tableSizeFor(int cap) {
        int n = cap - 1;
        n |= n >>> 1;
        n |= n >>> 2;
        n |= n >>> 4;
        n |= n >>> 8;
        n |= n >>> 16;
        return (n < 0) ? 1 : (n >= MAXIMUM_CAPACITY) ? MAXIMUM_CAPACITY : n + 1;
      }
 
      // transient is a Java keyword which marks a member variable not to be serialized when it is persisted to streams of bytes. 
      // When an object is transferred through the network, the object needs to be 'serialized'. 
      // Serialization converts the object state to serial bytes. 
      // Member variables marked by the java transient keyword are not transferred; they are lost intentionally. 
      transient Node<K,V>[] table; // hash table. initialized on first use. resize if needed
      transient Set<Map.Entry<K,V>> entrySet;

    // put the map entries m to this hash. 
    final void putMapEntries(Map<? extends K, ? extends V> m, boolean evict) {
        int s = m.size();
        if (s > 0) {
            if (table == null) { // pre-size
                float ft = ((float)s / loadFactor) + 1.0F;
                int t = ((ft < (float)MAXIMUM_CAPACITY) ?
                         (int)ft : MAXIMUM_CAPACITY);
                if (t > threshold)
                    threshold = tableSizeFor(t);
            }
            else if (s > threshold)
                resize();
            for (Map.Entry<? extends K, ? extends V> e : m.entrySet()) {
                K key = e.getKey();
                V value = e.getValue();
                putVal(hash(key), key, value, false, evict);
            }
        }
    }
    public V get(Object key) {
        Node<K,V> e;
        return (e = getNode(hash(key), key)) == null ? null : e.value;
    }
    // first <- tab[(table.length-1) & hash] 
    // from the each chain, find the matching key and return the node if matched. 
    // if node is a tree node, return getTreeNode(hash, key). 
    final Node<K,V> getNode(int hash, Object key) { 
        Node<K,V>[] tab; Node<K,V> first, e; int n; K k;       
        if ((tab = table) != null && (n = tab.length) > 0 && 
            (first = tab[(n - 1) & hash]) != null) { 
            if (first.hash == hash && // always check first node .. 
                ((k = first.key) == key || (key != null && key.equals(k))))  
                return first;
            if ((e = first.next) != null) { // check the next one. 
                if (first instanceof TreeNode) // if the first one is a tree node. 
                    return ((TreeNode<K,V>)first).getTreeNode(hash, key); // get tree node. 
                do {
                    if (e.hash == hash && // if hash is the same as the hash input 
                        ((k = e.key) == key || (key != null && key.equals(k)))) // and key is the same. return. 
                        return e;
                } while ((e = e.next) != null);
            }
        }
        return null;
    }

    // if there's a value in the table, return true. Need to search all entries. 
    public boolean containsValue(Object value) {
        Node<K,V>[] tab; V v;
        if ((tab = table) != null && size > 0) {
            for (Node<K, V> e : tab) {
                for (; e != null; e = e.next) {
                    if ((v = e.value) == value ||
                        (value != null && value.equals(v)))
                        return true;
                }
            }
        }
        return false;
    }

```