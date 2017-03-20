## Learning paradigms:
### Supervised Learning
Training set is given: Set of inputs with known outputs.  
Weights of network are adjusted to best match result of training data
As it applies to the game: not useful because training data needs to be populated, and input:output matching needs to be known (this may be a variable relationship)
### Reinforcement Learning:
#### Q-Learning.  
Neural network serves as a Q-function: where Q(state, action)->returns some Score.  
Given a set of actions on some known State, Q(s, a) can give indicate best action of state-action pairs, based on *predicted* score.
This will be the best (as I see it currently) strategy for a game-like environment, where a score/metric can be produced.  
### Unsupervised Learning:
Not yet using this...  problem of game is not well suited to clustering or estimation 
There may be some other pattern recognition at a lower level that can be employed.  TODO: explore as tool in larger AI framework

## Training algorithms:
### Backpropagation:
Given some ideal output, feedbackwards through net to match weights to achieve some input vector.


## Network architectures:
### Feed-forward:
#### (MLP) Multilayer perception:
Layers are connected (cross-referenced across all nodes) from one layer to the next.
No recurrence, internal cycles, layers are strictly connected to the next layer.
"Universal function approximator" -> using to approximate a Q(s,a) for example

### Recurrent Networks:
Recurrent networks contain a directed cycle at one or many layers, or neurons.
#### Elman:
Hidden layer connects to other internal hidden layer, feeding forward its previous activation values from its function in each pass.
#### Jordan:
Output layer becomes recurrent with input layer.
#### Long-Short term memory:
..TODO

## Deep networks:
### Deep Belief Networks:
Comprised of several Restricted Boltzman Machines(RBM)
