<code> java.util.List

<code> > extends Collection interface

<code> > public interface List<E> extends Collection<E>

<code> > an ordered collection (also know as sequence)

<code> > user of this interface has <b>precise</b> control over where in the list each element is inserted.

<code> > user can access elements by their integer index (ie. position in the list) and search for elements in the list.

<code> > allows duplicate elements.

<code> > allows null elements 

<code> > Lists are zero based (just like Java arrays).

<code> > special iterator called ListIterator allows element insertion and replacement and bi-directional access.

<code> > maintains insertion order

<code> > List supports Generics.

Methods -:
<pre>1.) int size()
to get the number of elements in the list.

2.) boolean isEmpty()
to check if list is empty or not.

3.) boolean contains(Object o)
Returns true if this list contains the specified element.

4.) Iterator<E> iterator()
Returns an iterator over the elements in this list in proper sequence.

5.) Object[] toArray()
Returns an array containing all the elements in the list in proper sequence.

6.) boolean add(E e)
Appends the specified element to the end of this list.

7.) boolean addAll(int index, Collection<> c)
to add / append all the elements in the specified collection to the list, starting at the specified position of the list.

8.) boolean addAll(Collection<> c)
to append all of the elements in the specified collection to the end of the list.

9.) void add(int index, E element)
Inserts the specified element at the specified position in the list.

10.) boolean remove(Object o)
Removes the first occurrence of the specified element from the list.

11.) boolean retainAll(Collection<> c)
Retains only the elements in the list that are contained in the specified collection.

12.) void clear()
Removes all elements from the list.

13.) E  get(int index)
Returns the element from the specified position in the list.

14.) E set(int index, E element)
Replaces the element at the specified position in the list with the specified element.

15.) ListIterator<E>  listIterator()
Returns a list iterator over the elements in the list.

16.)List<E> subList(int fromIndex, int toIndex)
Returns a view of the portion of this list between the specified fromIndex inclusive and toIndex exclusive.





