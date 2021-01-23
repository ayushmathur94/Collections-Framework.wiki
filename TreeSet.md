Treeset
- implements SortedSet interface
- uses a Tree for storage

        public class TreeSet<E> extends AbstractSet<E> implements NavigableSet<E> Cloneable, Serializable

- contains unique elements only.
- objects in a Treeset are stored in a sorted and ascending order.
- does not preserve the insertion order of elements but elements are sorted by keys
- does not allows to insert Heterogeneous objects. It will throw classCast Exception at Runtime if trying to add heterogeneous objects.
- access and retrival times are quiet fast.
- non synchronized.
- doesnot allow null values. Insertion of
null into TreeSet throws NullPointerException because while insertion of null, it gets compared to the existing elements and null cannot be compared to any.
- objects should be homogeneous & comparable.
- object is said to be comparable if and only if the corresponding class implements 
Comparable interface.
- String class and all Wrapper classes already implements comparable interface but StringBuffer class doesn't. Hence we get classCast Exception while adding StringBuffer object in a TreeSet.
- TreeSet is basically implementation of a
self-balancing binary search tree like Red-black tree. Therefore operations like add, remove and search take O(Log n) time and operations like printing n elements in sorted order takes O(n) time.
