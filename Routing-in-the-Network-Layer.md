Before understanding routing, we need to understand why the network layer exists.

### Functionalities of the Network Layer:
While the physical layer is concerned with the signal level functionalities, and the link layer is concerned with the bit level functionalities, the network layer is concerned with the abstraction of the concept of connections and the fundamental concept of a network. A network, is basically a collection of nodes and edges. This kind of an abstraction helps us achieve a lot of things in the network layer.

The link layer established the fact that data communication happens through discrete units of data. In network layer, these units are called **packets**. These discrete units are to be delivered from one node to another in the network. Now there are fundamentally two problems that we can face when we expect such a functionality.

First, the path between the sender and receiver. There needs to be mechanisms in place to determine this path. This is **routing**. Most people think that routing is finding the best path between the sender and the receiver but it’s not. While optimizing the path is a part of the process, the primary function of routing is to _find_ a route.

Second, the actual packet transfer. When the routing is done and we know a good path, how would individual nodes on the network know what to do with a packet? This is where **packet forwarding** comes into picture. It is the part of the network layer that actually knows what to do with a packet once it comes into a node.

### Routing:
So now, we’ve established what routing is. It is a functionality that is responsible for finding a path between the sender node and the receiver node during communication in a network. But how do we physically realize this? Usually, nodes wouldn’t have a complete view of the network and even if they did, we wouldn’t want them to use their computing power to determine where they are in the network and where to send the current packet every time it receives a packet. That would make communication too slow since such delays on each node adds up till the end of the path. The better way to do this would be to use a **routing table**.

A routing table is a table stored in every node. It contains a list of destination addresses with the nodes next in the path from the current node to the destination node. So, to actually forward the packet, all the node has to do is look up the destination node for the packet in its routing table and send the packet to the next node in the path. This is the physical realization of routing: routing tables.

### Routing Algorithms:
The major aspect of routing are the algorithms that we use to compute the paths for communication between two nodes. The algorithms we design should be quick and versatile. So basically, the path we choose for sending a packet must be the shortest path on the given network.

Before venturing into the actual algorithms, it’s important to have an idea of the **optimality principle**. It states that in any optimal path AB from two node A to B if there exists a node C, then the optimal path CB from C to B lies on AB. This principle is the basis on which routing tables work.

### Static and Dynamic Routing:
There are primarily two types of routing algorithms: static and dynamic. Static routing doesn’t change. It is set when the network is set up and it remains that way till it is manually changed. It doesn’t take traffic or node failure or congestion in a node into consideration. Dynamic routing decides the routing tables based on the current state of the network. If some node is not working, it changes all the routes that went through it to working paths. If a node is experiencing too much congestion, it changes the routing tables to reduce incoming traffic to the node. So it is a lot more reliable than static routing.

#### Dijkstra's Shortest Path Algorithm:
The first algorithm for routing is called Dijkstra’s Shortest Path Algorithm. It is an algorithm based on **Greedy Optimization**, which is a class of algorithms dealing with making locally optimal choices at each stage. I’ll try to explain the algorithm briefly.

Dijkstra’s implementation of the shortest path algorithm can work with a graph containing information about the resources needed to traverse each edge. Such a graph is called a **weighted graph**.

It starts with the source node and travels to each node adjacent to it, keeping a track of the resources spent for each traversal. It chooses the adjacent node which requires least resources to travel to. It again travels to each node adjacent to this new node and keeps track of the sum of the resource to the current node from the source node and the resources from the current node to the adjacent node. It then selects the node with the minimum sum of resources and repeats the process. In, this way, it optimizes the path at each step.

We see that the shortest path algorithm is a static routing algorithm since it doesn’t really take traffic or node failure into consideration. It just computes the routing tables once. Let’s look at a dynamic routing algorithm: flooding.

#### Flooding:
This is more of a brute force approach. In this algorithm, any packet that comes into a node is sent to all the adjacent nodes except the node the packet came from. This way, we can ensure that the packet reaches every node on the network. This is very useful in broadcast and situations where nodes are extremely prone to failure since flooding manages to find a path if one exists. Flooding is also very simple to set up since the nodes are programmed to just send the received packet to every adjacent node except the one it came from.

#### Distance Vector Routing:
An example of an efficient dynamic routing algorithm is the distance vector routing algorithm. It uses routing tables with three columns: destination node, estimated cost to the destination node and the next hop for a particular destination. The estimation cost to the destination node column is called the distance vector. Let’s have a quick rundown of its working.

Initially, a node just knows the cost to its neighbors. Let’s consider a node A in a network, which has neighbors, B and C. B and C have their own routing tables containing only their neighbors as destination nodes. Now, every node starts exchanging distance vectors with its neighbors. So, A receives the distance vectors of B and C and sends out its own distance vector to B and C. With the distance vectors received from B and C, A revises it’s own distance vector. It adds the extra nodes in the distance vectors of B and C to it’s own table and computes the cost required to reach these non adjacent nodes and updates its routing table. This exchange of distance vectors is done periodically to update the routing tables in each node. This whole routing process is called distance vector routing.

#### Link State Routing Algorithm:
Another similar algorithm is the Link State Routing Algorithm. Instead of exchanging distance vectors between neighboring nodes, each node generates a packet containing it’s distance vector and floods it throughout the network. Now, each node has an idea of every other node in the network. Using this idea and Dijkstra’s Shortest Path algorithm, we can find optimal routes. These processes are done periodically and hence this is a dynamic routing algorithm.

### Conclusion:
Routing is the meat of the network layer and hopefully this article explained it in a clear and concise way.