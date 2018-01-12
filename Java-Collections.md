# java-collections usage

Which collection need to use based on operations
Collections are used basically for insertion, deletion, fetch, traversal. Based on need of the operation we need to select the collections. 

## List
1. It stores list of objects
2. Duplicate objects can be inserted.
3. Object order is same as insertion. 
4. Fetching for any specific item is very slow if item found in nth place.
5. Fetching object by index is fast. 
6. Each object is indexed via integer.
7. Traversal/Iteration is relatively fast.
8. You can sort list using Array.sort() and Collection.sort()
9. If you are storing object you have to implements Comparable or Comparator interfaces

// If you add/ remove elements at the end of the list then use ArrayList.

    List<string> list1 = new ArrayList<string>();

// If you add / remove element anywhare in list then use LinkedList.

    List<string> list2 = new LinkedList<string>();

## Set 

1. Unique values are stored.
2. Good for remove duplicates.
3. Not indexed as list
4. Fast fetching any particular value.
5. If custom object are used then must be implements hashCode() and equal() methods.

// not in order set use HashSet

    Set<string> set1 = new HashSet<string>();
// sorted in natural order use TreeSet

    Set<string> set2 = new TreeSet<string>();
// Elements in order how they inserted use LinkedHashSet

    Set<string> set3 = new LinkedHashSet<string>();

## Maps
1. Store in key value pair.
2. Act like lookup table.
3. Fetching through key is very fast.
4. Iterate over map by value is very slow.
5. If you are using custom object then implements hashCode() and equal() methods.

// keys are not in order user simple HashMap

    Map<string, string> map1 = new HashMap<string,string>();
// keys are sorted in natural order use TreeMap

    Map<string,string> map2 = new TreeMap<string,string>();
// Keys are remains as they inserted use LinkedHashMap

    Map<string,string> map3 = new LinkedHashMap<string,string>();

    