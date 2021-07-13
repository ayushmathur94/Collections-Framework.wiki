<code> > implements a hash table, which maps keys to values.

<code> > inherits Dictionary class

<code> > implements Map interface

<code> > contains unique keys

<code> > similar to HashMap . Difference is that HashTable is synchronized.

<code> > A HashTable is an array of list.

<code> > Each list is known as a bucket.

<code> > position of bucket is identified by calling the hashcode() method.

<code> > doesn't allow null key or values.

<code> > Default initial capacity of HashTable is 11.

<code> > loadfactor of HashTable is 0.75

<code> > uses key's hashcode to determine -: to which bucket the key/value pair should map.

<code> > if many entries are to be made into a HashTable , creating it with a sufficiently large capacity may allow the entries to be inserted more efficiently than letting it perform automatic re-hashing (rehashing is time consuming) .

<code> > HashTable is obsolete. we can use Concurrent HashMap.

Method : 
<pre>protected void rehash()
* increases the size of the hashtable and rehashes all of its keys.
 
 