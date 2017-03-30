3/29:  
Current architecture has broken down problem of making move into two parts:  
1)  Where to zone?  
2)  Which Zone?  
Currently these two work independently, where the location is not based on the Zone selected as the most-needed for city growth.  [TODO]  
That said, there are a few things to note here.  The MLP for the RCI-demand model works better as a simple supervised trained NN.  Since the problem is so simple, and is not dependent on location factors, this NN simply takes the zoning demands of each type, and spits out the one that is the highest value.  This is REALLY DUMB.  Because of its stupidity, this now has the opportunity to take into account either: the location of its placement, or be outright engineered out of the process.  Real affordances for the NN here need to be looked at more closely.  

Where to Zone is a more interesting problem.  This MLP takes each Moore's neighborhood of cells and effectively scores them based on the Zone's value(state of growth), tile's ambient landvalue and pollution rates.  Input 27->mapping to the 9 output.  This then can be stored in a persistent map of values to score the game-state with a policy map.  The hope was this could then be used to look at the world state and pick a tile to zone based on a maximum.  

Previously, Q-learning was used with various single network solutions, the recurrent patterns showing the best results, but all were relatively unstable.  The primary issue with Q-Learning with the Game as it stands now is the Latent score trend from a given action.  
Q(state, action)-> returns some Expected score as a result.  The issue here is that this should not be a score of the next turn, but should be some mapping of the score-trending over some number of turns subsequent the action-taken, with the previous state.  This would then look like Q(s[t-t], a[t-5])->score[t]