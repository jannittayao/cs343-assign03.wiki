# Global snapshot on a virtual currency distributed system

***
# Program design

## Introduction 
The global state of a distributed system is the collection of the local states of its components. However, there is no global time or shared clock in a distributed system, so taking a snapshot of the consistent global state can be difficult. Knowing the global state of a distributed system is very important in real-world situations, such as banking and transactions between banking accounts. Knowing the exact amount of money in individual's accounts as well as the amount of money in transit between accounts is essential to banking.   

## Project Goals 
The goal of this project was to implement the Chandy-Lampert algorithm, one of the first proposed algorithms for taking a global snapshot. The Chandy-Lampert algorithm (CL) works on a network of at least 2 hosts, where each host is a peer (both server and client) and is willing and able to send messages to every other host in the network. There is no overlay network and all peers can communicate with each other by sending messages or markers when they want to take a global snapshot. The snapshot process is started when a user enters the command `snap` at one of the peers. 

## Program Structure
**Language**: Java 

**Environment**: MacOS

List of files contained within the system: 
* **Peer.java**: contains all of the code needed for an independent VM to act as a peer in the network. IPs of each node are hard-coded in the file. Each Peer contains an array of all of the peer IPs, it's own unique ID, an account statement, and dictionaries that keep track of the money that is being sent to the current node, the state of each peer, and the state of the channels. 

* **PeerInterface.java**: Interface for `Peer.java` 

List of classes within `Peer.java`: 
*  `Peer(int theID, double initialAmount)`: creates and sets up Peer class for each VM. Each Peer is identified by a unique ID that is entered by the user and corresponds with the location of its IP in the allPeerIPs array. 
* `TransferTransaction(Peer obj, String toWhom, double amount)`: Helper class used by Peers to multithread the transaction process. Each TransferTransaction class generates a random amount of money to transfer, calls the `getTransfer()` method of the stub of the receiving account, and withdraws that money from the sender account. 
* `MarkerReceive(int origin, int sender, Peer receiver)`: Helper class used by Peers to multithread the marker receiving process. Each MarkerReceive class follows the marker receiving rule of the CL algorithm. 

## Methods

List of methods and their function within `Peer.java`:
* `sayHello(int peerID)`: Helper method used to check if the peer is connected to the network. 
* `getInstances()`: Getter method used by the `MarkerReceive` class to update the instances dictionary of the receiving peer.
* `getChannels()`: Getter method used by the `MarkerReceive` class to update the channels dictionary of the receiving peer. 
* `getTransfer(double amount, int sendingPeerID)`: Method used by the `TransferTransaction` class. `TransferTransaction` looks up the stub of the receiving peer and calls this method. This method adds messages to the channel dictionary of the receiving peer if recording is turned on and adds the amount transferred to its account statement. 
* `getMarker(int origin, int sendingPeerID)`: Method called by the `sendMarker` method. The sending peer, when sending a marker, looks up the stub of each receiving peer that it hasn't sent a marker to yet and calls this method. This method multithreads the `MarkerReceive` class.
* `sendMarker(int origin)`: First called by the peer that initiates the global snapshot. Implements the marker sending rule of the CL algorithm.
* `printSnapshot()`: When the global snapshot is collected, the peer that initiated the global snapshot calls this method and prints out the snapshot. 
* `snapshotReset()`: Called by `printSnapshot`. Resets the instance variables used in the collecting of the global snapshot so that the system can collect another snapshot. 

## Future improvement

Future improvement includes: 
* Finding a more elegant way to pass the intermediate recorded state of a node instead of using getter methods that can compromise the security of a node. 
* Automating the transfers and adding more realistic delay between them to stress-test the implementation of the algorithm. 
* Formatting the snapshot printing so that all of the channels are displayed and that empty sets are displayed as 0 instead of []. 
