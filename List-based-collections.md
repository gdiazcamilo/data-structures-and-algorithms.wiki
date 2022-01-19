* Arrays
* Linked-lists
* Double linked-lists
* Queues
* Stacks

These are the most known implementations of list-based collections.

All these collections have elements and can be iterated. But the underlying function makes them better or worst for one thing or another.
Depending on the programming language implementation of these types of lists they can have one character or another. I will talk generally.

Arrays have a fixed size. Each element occupies a position or index and doesn't know about the previous or next element. Getting the total size of an array is an O(1) operation because is fixed. Inserting or deleting an element in the middle of an array implies the reorganization of all the elements (all the elements have to shift one place to make space for the new element). Getting an element in a position is an O(1) operation because each element is held in a position. When the array reaches its limits and a new element is appended to the end then reallocation needs to happen.

Linked-list on the other side is composed of elements where each element knows the next one (and the previous one also if it's a double linked list). This makes the operations to insert/delete an element in the middle to be O(1) i.e. faster than the array, but since the linked list is doesn't have a fixed length, getting the total size it's an O(n) operation. The linked list doesn't need to grow when appending elements.

Very simple table resuming the paragraphs above:

| Data structure | Append | Insert | Delete | Get size |
| ---------------|--------|--------|--------|--------- |
| Array          | O(1)<sup>1</sup>   | O(n)   | O(n)   | O(1)     |
| Linked list    | (O(1)  | O(1)   | O(1)   | O(n)     |

Time complexity by data structure and operation
For python: https://wiki.python.org/moin/TimeComplexity
For C#: http://c-sharp-snippets.blogspot.com/2010/03/runtime-complexity-of-net-generic.html

<sup>1: This is the amortized worst case. Something I don't understand well enough to explain, but it means something like the growth operation doesn't happen always, so most of the operations are O(1).</sup>