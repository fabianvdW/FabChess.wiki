# Heart of the engine
The evaluation is -quite literally- the heart of the engine. It determines which position the engines considers as good and which it considers as bad, so that the best decision on which moves to be played, can be made.
### Overview
[Evaluation function](#evaluation-function)  
[Evaluation - Search tradeoff](#evaluation-search-tradeoff)  
[Phasing](#phasing)  
[Evaluation Features](#evaluation-features)  
<a name='evaluation-function'>  
# Evaluation function
We call the evaluation function when we want to know how good a position is for either side. In the actual implementation, the evaluation is always done from white's point of view, but since a good position for white is synonimic for a bad position for black, the evaluation is multiplied by `-1` if we want the score for blacks side. An arbitrary score is assigned to a position - the higher the score the better the position is for white. This score is most often normalized to the `centipawn` scale, e.g. a position where white would be up a pawn (and only a pawn) would be worth `100 cp(centipawns)`. In FabChess, no scaling is done, since the internal evaluation values resemble the `centipawn` scale quite closely.
#### Implementation | [Evaluation module](https://github.com/fabianvdW/FabChess/blob/master/src/evaluation/mod.rs), [Evaluation function](https://github.com/fabianvdW/FabChess/blob/master/src/evaluation/mod.rs#L29-L218)

<a name='evaluation-search-tradeoff'>

# Evaluation - Search tradeoff
In a sense there is a tradeoff between a complex evaluation function and the search function - the more complex the evaluation, the slower it will be and thus less positions can be searched. It thus sometimes makes sense to let the search figure out cues about a position instead of the evaluation function. The first example would be if a passer can be stopped or if a piece is hanging - also if a position is mate or stalemate is not detected in the evaluation function per se, all of this is left to the search function.

<a name='phasing'>
  
# Phasing

<a name='evaluation-features'>

# Evaluation features
## Next page
[Tuning](https://github.com/fabianvdW/FabChess/wiki/Tuning)