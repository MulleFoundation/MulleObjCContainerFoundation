### 0.26.1








* Point the "Add as an individual component" and "Install" instructions to the mulle-sde documentation site instead of the old GitHub URL



* NSDictionary deserialization now reads the key before the value, matching the encoding order, so decoded dictionaries no longer swap keys and values

## 0.26.0








* Add API documentation for NSOrderedSet and NSMutableOrderedSet, covering creation, accessors, mutation, and subclass responsibilities
* Note that NSDictionary enumeration order is unspecified and recommend explicit ordering when output depends on it
* Document performance characteristics of ordered sets and add NSOrderedSet to keywords and class cluster descriptions



* Add API documentation for NSOrderedSet and NSMutableOrderedSet, covering creation, accessors, mutation, and subclass responsibilities
* Note that NSDictionary enumeration order is unspecified and recommend explicit ordering when output depends on it
* Document performance characteristics of ordered sets and add NSOrderedSet to keywords and class cluster descriptions



feature: add NSOrderedSet and NSMutableOrderedSet containers

* new NSOrderedSet, an insertion-ordered immutable set with set and array access: `count`, `member:`, `indexOfObject:`, `firstObject`/`lastObject`, `array`, `set` and `isEqualToOrderedSet:`
* new NSMutableOrderedSet with `addObject:`, `insertObject:atIndex:`, `removeObject:`, `removeObjectAtIndex:`, `replaceObjectAtIndex:withObject:`, `addObjects:count:`, `addObjectsFromArray:` and capacity based creation
* convenience factories such as `+orderedSetWithObject:`, `+orderedSetWithObjects:count:`, `+orderedSetWithArray:`, `+orderedSetWithSet:` and `+orderedSetWithOrderedSet:`
* full class-cluster implementation (immutable, concrete mutable, empty and placeholder classes) with fast enumeration and NSFastEnumeration support


### 0.25.2



* removing a range of objects now autoreleases all removed elements even when removing to the end of the array
