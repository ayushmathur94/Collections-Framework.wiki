<li><code>   Resizable-array implementation of the List interface. </li>

<li><code> extends Abstract List class  </li>

<li><code> implements Serializable, Iterable<E> , Clonable , Collection<E> , List<E> and RandomAccess interface. </li>

<li><code> unsynchronized (not thread safe) </li>

<li><code> can contain duplicate values </li>

<li><code> can contain null values </li>

<li><code> maintains insertion order </li>

<pre><b>> ways to iterate the elements of the collection in java : </b>
1.) By Iterator Interface
2.) By for-each loop
3.) By ListIterator interface
4.) By for loop
5.) By forEach() method
6.) By forEachRemaining() method 
</pre>

<li><code> We can retrive the first object/element of arraylist by index 0. </li>

<li><code> Default capacity of ArrayList is 10. However, we can change the default capacity through its constructor or by calling 
    ensureCapacity(int minCapacity) method. </li>

<li><code> ArrayList iterator and ListIterator implementation is fail-fast. If the list structure is modified after creating the iterator in any other way except the iterator methods, it will throw ConcurrentModificationException. </li> 

<li><code> provides random access to its elements as it works on index. </li>

<li><code> supports Generics and its the recommanded way to create an ArrayList. </li>

<pre><b>> ArrayList Constructors </b>
 public ArrayList()

 public ArrayList(int initialCapacity)

 public ArrayList(Collection<E>) 

</pre>