This is Simulation.java in the Old folder.

The assumptions are:
* There is market clearing.
* The players only have utility for the other good and no utility for their own good.
* Equal exchange rates are not imposed.

The parameters inputted at the start of the simulation:
* The cost to create (c), dissolve (d), and maintain (m) an edge
* The number of buyers and sellers
* The number of rounds the simulation will go through
* The probability of adding an agent at the beginning of a round

Let BEi be the number of connections buyer i has. Let SEi be the number of connections the seller has.

Decision to connect:
* For the seller: 1/(BEi+1) - c/2
* For the buyer: 1/(SEi+1) - c/2
* If they're both >0, then connect

Decision to disconnect:
* If one person decides to disconnect and the other person will not, that one person must be able to pay the cost of dissolving the edge in entirety by itself. If it cannot do that, then it will not dissolve the edge and instead choose to maintain it. Otherwise, if they both decide to disconnect the edge, then they will split that cost halfway.
* The decision to disconnect is based on what you're losing more: what you get from the connection + the cost of maintenance or dissolving the edge. You will pick the option in which you lose less.
* For the buyer and seller: 1/BEi + d/2 < m/2 and 1/SEi + d/2 < m/2
* For the buyer: 1/SEi + d < m/2
* For the seller: 1/BEi + d < m/2
* No one will usually dissolve an edge unless the maintenance cost is super high.

In trading: 
* Let Ni be the number of connections for player i. For each player, give 1/Ni to each of your connections.

How the simulation works:

1. Add all the possible combination of pairs for each buyer and seller in a list.

2. Now the round begins. See if according to the probability, you'll be adding an agent. If so, adjust the matrix accordingly.

3. Randomly pick a pair from the list. Mark them as having gone at least once.

4. See if they choose to connect or disconnect or maintain based on their status. Add the costs to the running total of costs the player must pay.

5. Continue 3-4 until every player has gone at least once.

6. At the end of the network formation, trade. Each agent adds the goods they get to their backpack, which is all the goods they've gotten since the beginning of the simulation.

7. That concludes one round.

WHAT I REALIZED I DID WRONG:
* I forgot to add the fact that for the connections the buyer or seller does not encounter, they have to pay to maintain those edges too. For example, the pair B1 and S2 never get picked, but they're connected, and thus must pay to maintain that edge.
* It is possible for a player to go negative.