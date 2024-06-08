- Size
  * Array has static size and if you want add new value, you can add just size of array, not more than size.
  * ArrayList does not have any limited size you add more element in arrayList
  * `int[] array = new int[4];` 
  * In this array we can not 5 element but in arrayList we can add.

- Type-safety
  * In array we can add only declared type of element. But in arrayList it does not.
  * `int[] array = {1,2,3,"a"}` it is not possible
  * `ArrayList arrayList = new ArrayList(Arrays.asList(1, 2, 3, "a"));` it is possible
- Performance
  * ArrayList is slower than arrays due to the overhead of resizing and additional methods
  * Array performance is better than ArrayList