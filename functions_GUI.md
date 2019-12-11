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
### 17. public void drawFunctions(int width, int height, Range rx, Range ry, int resolution)
this method uses StdDraw class to draw all functions in the collection in  GUI window
** width,height- is the size parameters of the GUI window.
** rx,ry- defines for us the X axis scale and Y axis scale.
** resolution- we define x steps with (rx.max-rx.min)/resolution.
*as much as resolution`s value increase, the number of steps also, beacuse every step is much smaller.\ 
*as much as step`s value decrease the draw ing will be more accurate. 
### 18. public void drawFunctions(String json_file)
this method reades the parameters for the method drawFunctions(int width, int height, Range rx, Range ry, int resolution).\
this method uses JSON SIMPLE.
once it got all values it uses the drawFunctions(int width, int height, Range rx, Range ry, int resolution).\
 this method throws 3 different exceptions
* **IOException**- if the json file is unreadable or does not exist.
* **ParseException**- if the json parser throws one.
* **NullPointerException**- if the json parameter we try to parse is invalid.
### 19. public String toString()
uses collection`s toString to return string that is representation of all functions in the collection.




 




