<li><code> java.util.Vector<<b>E</b>> </li>

<li><code> public class Vector<<b>E</b>> extends AbstractList<<b>E</b>> implements List<<b>E</b>>, RandomAccess, Clonable, Serializable </li>
<li><code> implements a growable array of objects </li>
<li><code> Like an array, it contains components that can be accessed using an index. </li>
<li><code> However, the size of a vector can grow or shrink as needed to accommodate adding or removing items after vector has been created. </li>
<li><code> Very similar to ArrayList but Vector is synchronized and have some legacy methods which Collection Framework does not contain. </li>
<li><code> Default initial capacity is 10. </li>
<li><code> Iterator are fail-fast </li>
<li><code> Vector tries to optimize storage by a capacity and capacity increment. </li>
<li><code> If increment is specified, Vector will expand according to it in each allocation cycle but if increment is not specified then vector's capacity get doubled in each allocation cycle. </li>
<br>
<pre><b>> Vector defines three protected data members : </b>
<b>int capacityIncrement </b>
Contains the increment value.
<br>
<b>int elementCount </b>
Number of elements currently stored in vector.
<br>
<b>Object elementData[] </b>
Array that holds the vector data.

</pre>
<br>
<pre><b>> imp constructor : </b>
Vector(int size, int incr)
Creates a vector whose initial capacity is specified by size and increment is specified by incr.

