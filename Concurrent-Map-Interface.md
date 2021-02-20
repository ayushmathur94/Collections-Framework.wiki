Concurrent Map Interface

- A map providing thread safety and atomicity guarantees.

- extends Map<k,v> 

      java.util.concurrent.ConcurrentMap<k,v>

- capable of handling concurrent access (puts and gets) to it.

- As with other concurrent collections, actions in a thread prior to placing an object into a Concurrent Map as a key or value 
  happens-before actions subsequent to the access or removal of that object from the Concurrent Map in another thread.

known implementing class :
      
    * ConcurrentHashMap 
       
      ConcurrentMap cmap = new ConcurrentHashMap();


- Does not allow null keys or values.

      Why does concurrentHashMap does not allow null keys or values ?
      The main reason of concurrent maps not allowing null keys or values is to avoid ambiguities. If map.get(key) returns null, you 
      cannot detect whether the key is explicitly mapped to null or the key itself is not mapped. In a non-concurrent map , you may 
      check this using map.contains(key) , but in a concurrent environment, the map might have changed between calls.

       eg-: 
       if(map.containsKey(k))
       {
        return map.get(k);
       } else {
        throw new keyNotPresentException();
       }

It might be possible that key k might be deleted in between the get(k) and containsKey(k) calls. As a result, the code will return 
null as opposed to keyNotPresentException (Expected result if key is not present) 