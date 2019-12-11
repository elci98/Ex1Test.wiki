# functions_GUI class
***

this class contains collection of functions, it gives the ability to draw the functions on GUI window.
## constructors
this class have only an empty constuctor that initiliaze an empty collection of functions.
## methods
### 1. public function get(int index)
returns the function in index i if i<collection.size
### 2. public boolean add(function arg0)
gives the option to add new function to the collection
### 3. public boolean addAll(Collection<? extends function> arg0)
gives the option to add new collection of functions to the collection
### 4. public void clear()
removes all functions from the collection
### 5. public boolean contains(Object arg0)
returns true if the collection contains arg0
### 6. public boolean containsAll(Collection<?> arg0)
returns true if the collection contains all functions in arg0 collection
### 7. public boolean isEmpty()
returns true if the collection is empty
### 8. public Iterator<function> iterator()
returns an iterator over the functions in the collection
### 9. public boolean remove(Object arg0)
removes arg0 from the collection if the collection contains arg0
### 10. public boolean removeAll(Collection<?> arg0)
removes all collection arg0 functions from the collection if the collection contains them all
### 11. public boolean retainAll(Collection<?> arg0)
the opposite method of removeAll i.e this method remove all functions in the collection that arg0 collection does not contain.
### 12. public int size() 
returns the number of functions in the collection
### 13. public Object[] toArray()
returns an object type array that contains all functions in our collection
### 14. public <T> T[] toArray(T[] arg0)
returns an T type array that contains all functions in our collection
### 15. public void initFromFile(String file) throws IOException
initiliaze collection with new functions from file
this method uses BufferReader and throws IOException if the file does not exist or unreadable.
### 16. public void saveToFile(String file) throws IOException
this method saves all collections functions to file 
this method uses BufferWriter and throws IOException if the file is not writable or the path does not exists.
### 17. 






 




