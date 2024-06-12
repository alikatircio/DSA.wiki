- Size
  * Array has static size and if you want add new value, you can add just size of array, not more than size.
  * ArrayList does not have any limited size you add more element in arrayList
  * `int[] array = new int[4];` 
  * In this array we can not 5 element but in arrayList we can add.
  * In memory, an ArrayList functions like an array; it allocates space for data in contiguous memory locations with a default capacity of 10. When a new element is added and the capacity is exceeded, the ArrayList creates a new array with a size increased by 50% of the current size, and it copies the elements from the old array to the new one after the last existing element.

- Type-safety
  * In array we can add only declared type of element. But in arrayList it does not.
  * `int[] array = {1,2,3,"a"}` it is not possible
  * `ArrayList arrayList = new ArrayList(Arrays.asList(1, 2, 3, "a"));` it is possible

- Performance
  * ArrayList is slower than arrays due to the overhead of resizing and additional methods
  * Array performance is better than ArrayList