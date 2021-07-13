<code> > extends HashMap and AbstractMap 

<code> > implements Map interface.

<code> > Linked HashMap Class is HashTable and LinkedList implementation of Map interface.

<code> >  maintains insertion order

<code> > non synchronized (ie. not thread safe)

<code> > maintains a doubly linked list. This linked list defines the iteration ordering, which is normally the order in which keys were inserted into the map.

<code> > insertion order is not affected if a key is re-inserted into the map.

<code> > iteration is fail fast (ie. throw ConcurrentModificationException)

<code> > initial default capacity is 16 and load factor is 0.75

<code> > may have one null key and multiple null values.
 