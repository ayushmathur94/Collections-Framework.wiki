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


- does not have any method to retrive