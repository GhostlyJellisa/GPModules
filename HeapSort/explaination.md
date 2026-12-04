## Heap tree basic
Heap sort produce exactly 1 result, that is to return all the values in order
### To learn heapsort first we need to know what a heap is
- So essentially Heap is a binary tree, that means that every hierarchy of the tree double in size, it exist outside of heap sort ex:\
 0🟥,1🟨,2🟨,3🟩,4🟩,5🟩,6🟩,7🟪,8🟪,9🟪,10🟪,11🟪,12🟪,13🟪,14🟪,15🟪,.. and so on

- you can basically trace the children of each node by multiplying (position of the node +1) by 2 and then +1 for the other child
- you can reverse this step to trace the parent
```
Children(Index):
  Return index*2+1,index*2+2

Parent(Index)
  Return floor((index-1)/2)

##for instance: Children(3) is 3*2+1 = 7 and 3*2+2 = 8

 0🟥,1🟨,2🟨,3🟩,4🟩,5🟩,6🟩,7🟪,8🟪,9🟪,10🟪
                 \________________/___/
            Parent        Child left, right
```
## The gist
- Heap sort only able to handle single directional sorting
- Root is the smallest (or largest) value, and parents and child must maintain that relationship (but not among the same generation since we don't need that)
- insert the new value onto the last position on the list, then swap it up if it is smaller (or larger) than its parent node repeatedly and stop if it is at root
- To get the first member of the stack, like its the root, then move the last element to the root (trust the science bro) then sort it up the list
## My sources: chatgpt, explaination is my own idea
