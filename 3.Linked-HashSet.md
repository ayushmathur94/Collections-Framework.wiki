Linked HashSet

- A Linked HashSet is an ordered version of
HashSet.
- maintains a doubly-linked List across all elements.
- maintains insertion order.
- When iterating through a HashSet the order is unpredictable, while a LinkedHashSet lets us iterate through the elements in the order in which they were inserted.
- Hashtable and linked
list implementation
of Set interface.
- contains unique elements only.
- allows null value .
- non synchronized ie. LinkedHashSet is not safe in multithreading system (Not Thread safe)
 
      public class LinkedHashSet<E> extends HashSet<E> implements Set<E>, cloneable, Serializable


-------------------------------------


      import java.util.*
      class LinkedHashSet2 {

      public static void main(String arg[])
      {
 
      LinkedHashSet<String> al = new LinkedHashSet<String>();
      al.add(Ravi); 
      al.add(Vijay);
      al.add("Ravi");
      al.add("Ajay");
    
      Iterator<String> itr = al.iterator(); 
     
      while(itr.hasNext()) {
      System.out.println(itr.next());
       }
        }
          }

 
     Output -: Ravi
               Vijay
               Ajay

 

-Iteration over a LinkedHashSet requires time proportional to the size of the set regardless of its capacity.

