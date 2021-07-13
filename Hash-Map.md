<code> > Implements map interface.

<code> > extends AbstractMap class.

<code> > It is HashTable based implementation of the Map interface.

<code> > contains only unique keys.

<code> > allows one null key.

<code> > allows multiple null values.

<code> > HashMap is non synchronized (not thread safe)

<code> > maintains no order

<code> > initial default capacity is 16 and load factor is 0.75

<code> > capacity and load factor are parameters that can affect HashMap's performance

<code> > capacity is the number of buckets in HashTable 

<code> > Load factor is a measure of how full the hash table is allowed to get before its capacity is automatically increased.

<code> > iterators of this class's collection view methods are fail fast i.e. if the map is structurally modified at any time after the iterator is created, (in any way except through iterator's own remove method), the iterator will throw ConcurrentModificationException.

<code> > In concurrent / multithreaded environment, we should get synchronized map using Collections.synchronizedMap() method.

<pre> eg. 

    Map syMap = Collections.synchronizedMap(map); 

(map is HashMap or map that need to get sync. view)
</pre>

<code> HashMap stores only object references. So primitives must be used with their corresponding wrapper classes. eg, int will be stored as Integer.

<code> implements Clonable and Serializable interface.

