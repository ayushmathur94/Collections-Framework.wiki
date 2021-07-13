<code> > allows concurrent access to the map.

<code> > implements concurrent Map interface.

<code> > implements Serializable

<code> > extends AbstractMap 

<code> > HashTable based implementation

<code> > thread safe i.e. multiple threads can operate on a single object without any complications.

<code> > does not allow null keys or values.

<code> > part of the map called Segment is only getting locked while adding or updating the map.

<code> > At a time, any number of threads are applicable to perform retrieval / read operation without locking the concurrent hashmap object.

<code> > Concurrency level :  Defines the number of segments. It is used to divide map internally into the number of partitions and equal number of threads are created to maintain thread safety.

<code> > Segment locking or Bucket locking : For updation operations thread must lock the particular segment in which it want to operate. This type of locking mechanism is called Segment locking or bucket locking.

<code> > Default concurrency level of Concurrent HashMap is 16.

 

