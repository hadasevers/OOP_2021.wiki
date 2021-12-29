**Comparing actions between tasks:**

My computer data:  x64 מערכת הפעלה של 64 סיביות, מעבד מבוסס  
  
**Load & save:**

In pyhton- the document loads very quickly, in less than a second (0.02094268798828125). Also for large graphs with 1000 more nodes. As well as saving the file (0.11039900779724121). 
In java- Loading the document was a bit slower, but also very fast - less than a second (0.237 seconds).
 Also for large graphs with 1000 more nodes. As well as saving the file 0.078 seconds.

**shortest_path:**

In pyhton- the finding the shortest route between 2 intersections: 0.08477497100830078 seconds. And the route between junction 25 and junction 682 is: 
[25, 950, 549, 347, 713, 855, 105, 734, 522, 682]
And his weight: 730.055732144005
In java- the finding the route itself took a long time: 0.047 second, and the route between junction 25 and junction 682 is:
[[id:25, id:950, id:549, id:347, id:713, id:855, id:105, id:734, id:522, id:682
the finding the route length took 0.062 seconds. 
And his weight: 730.055732144005
That is, identical answers emerged between the algorithms.

**centerPoint**:

In pyhton- the center node is (362, 1185.9594924690523) , and it was received after 104.22954654693604 seconds.
In java- the center node is [id:362, pos:288.0,28.0,511.0], and it was received after 52.284 seconds.
Here, too, the results are the same. And you can pay attention to the different times.

**TSP:**

In pyhton- The result of searching for a route that passes through nodes: 18, 75, 950, 68
 is: ([18, 936, 596, 622, 343, 83, 911, 75, 817, 771, 286, 158, 336, 291, 68, 708, 301, 722, 344, 433, 190, 913, 25, 950], with weight of: 2506.2784543776315)
in 0.2204117774963379 seconds
In java- the result is the same, but in 50.103 seconds.

