Hash Set
- implements Set interface
- contains unique elements only
- allows null value
- non synchronized (i.e. Hashset is not safe in multi threading system (Not Thread-Safe)
- doesn't maintain the insertion order
- elements are inserted on the basis of their hashcode
- stores element by using hashing mechanism
- initial default capacity of HashSet is 16 
- load factor of Hashset is 0.75

        public class HashSet<E> extends AbstractSet<E> implements Set<E>, cloneable, Serializable


- It guarantees uniqueness by storing elements as keys with the same value always.


- does not have any method to retrive the object from Hashset.

- Only way to get object from the Hashset is a via Iterator.
- When we create an objects of HashSet, it internally creates an instance of HashMap with default initial capacity to 16. 

**Load factor & Capacity**
- Hashset uses a constructor HashSet(int capacity) that represent how many elements can be stored in HashSet,the capacity may increase automatically when more elements to be stored.

- Hashset uses another constructor HashSet(int capacity, float loadfactor)

Loadfactor determines the point where the
capacity of Hashset would be increased internally.

eg. product of capacity and loadfactor is
    101 * 0.5 = 50.5.

it means that after storing 50th element into the Hashset, its capacity will be internally increased to store more
elements.

    HashSet -extends-> AbstractSet --implements--> Set -extends-> Collection -extends-> Iterable 

_________________________________

    public class HashSet<E> extends AbstractSet<E>
    {
    private transient HashMap<E, Object> map;
    private static final Object PRESENT = new Object();

     public HashSet(){
     map = new HashMap<>();
     }

    public boolean add(E e)
    { 
    return map.put(e, PRESENT==null);
    }
    }




- We are achieveing uniqueness in Set internally through HashMap.

- When we create an object of HashSet, it will create an object of HashMap.We know that each key is unique in HashMap so, we pass the argument in the add(E e) method.
We need to associate some value to the key
It will associate Dummy value that is (new Object()) which is referred by object reference PRESENT.
 
        put(key k, value v)
         {
        // some code
        }

When invoked add() method in HashSet, Java internally checks the return value of map.put(key, value) method with the null value. 

         public boolean add(E e){
       return map.put(e, PRESENT==null)
       }

 
 - If the method map.put(k,v) returns null, then the method map.put(e, PRESENT==null)
will return true internally, and the element (ie. key with dummy value) is added
to the HashSet.

 - If the method map.put(k,v) returns the old value of the key, then the method map.put(e, PRESENT== null) will return false internally and the element will
not add to the HashSet.
 

