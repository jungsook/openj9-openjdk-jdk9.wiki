[HashMap source code ](https://github.com/jungsook/openj9-openjdk-jdk9/blob/openj9/jdk/src/java.base/share/classes/java/util/HashMap.java)

``
public class HashMap<K,V> extends AbstractMap<K,V>
    implements Map<K,V>, Cloneable, Serializable {
...
    static final int DEFAULT_INITIAL_CAPACITY = 1 << 4; // aka 16
    static final int TREEIFY_THRESHOLD = 8;  // when to treeify the hash 
    static final float DEFAULT_LOAD_FACTOR = 0.75f; // when to resize hash 

    static class Node<K,V> implements Map.Entry<K,V> {
        final int hash;
        final K key;
        V value;
        Node<K,V> next;

``