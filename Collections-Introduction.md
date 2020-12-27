Collection <br/>

                  java.util.Collection

- Root interface 
- add()
- remove()
- contains()
- is Empty() 
- addAll() 
- java.util.Collection
- List                  
- Set  
- Sorted Set
- Queue
- Dequeue 

_**Collection**_

- used to group homogeneous and heterogeneous, duplicate and unique objects.

- without size limitation.
         
- for carrying multiple objects at a time from one application to another application among MVC architecture.
 
- Consistent API
 
- provides basic set of interfaces.
 
- No efforts in designing 

- High performance implementation

- All collection classes implements serializable interface <br/>
                 
         java.io.Serializable

 - Objects can be sent across network to remote computer


 - There is no direct implementation class
of the collections interface.
______________


Two Hierarchies : 

- Collection hierarchy

- Map hierarchy

- ? collect objects

- Array format : object does not have identity

- key value раir format : object has identity.

Imp. collection classes
* Linked list 
* Array List 
* Vector 
* Stack
* Priority Queue
* Hash Set
* Linked HashSet 
* Tree Set
* Hash Map 
* Linked Hash Map
* Tree Map 
* Hash Table 
* Properties 

______________

Set Interface
* cannot contain duplicate elements
* extends collection
* extends Iterable.
* Sub interfaces : 

         SortedSet<E>

         NavigableSet<E>

classes implementing set are : 
* HashSet
* Linked HashSet
* TreeSet


Methods :

    1) add()
     Adds an object to the collection.

    2) clear() 
     Removes all objects from the collection

    3) contains()
     Return true if specified object is an 
     element within the collection

    4) isEmpty()
    Returns true if this set contains no 
    elements

    5) iterator()
    Return an iterator over the elements of 
    this set.

    6) remove(Object o)
    Remove specified element from this set 
    if it is present.
    
     7) size()
    Return the number of elements in set.

     8) to Array ( )
     Returns an array containing all of the  
     elements in this set.


