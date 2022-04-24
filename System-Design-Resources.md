1. [User availability check using Bloom Filter](https://richardtier.com/2015/09/02/bloom-filter-as-a-service-validate-username-availability-without-asking-the-server/#:~:text=The%20%E2%80%9Cbloom%20filter%20as%20a,such%20as%20incorrect%20validation%20results.) - It doesn't explain how to implement a Bloom Filter on the server side.
1. CRDT
  - [CRDT Implementations](https://crdt.tech/implementations)
  - [A collection of resources on CRDT](https://github.com/alangibson/awesome-crdt)
  - [How CRDT & Version Vectors have changed the rules for CAP Theorem](https://www.infoq.com/articles/cap-twelve-years-later-how-the-rules-have-changed/)
  - >  System designers should not blindly sacrifice consistency or availability when partitions 
exist. Using the proposed approach, they can optimize both properties through careful 
management of invariants during partitions. As newer techniques, such as version 
vectors and CRDTs, move into frameworks that simplify their use, this kind of optimization 
should become more wide-spread. However, unlike ACID transactions, this approach requires 
more thoughtful deployment relative to past strategies, and the best solutions will depend 
heavily on details about the service’s invariants and operations.
1. [Overview of HTTP](https://blog.isquaredsoftware.com/2020/11/how-web-apps-work-http-server/)