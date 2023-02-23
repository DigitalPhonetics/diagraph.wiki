# Overview

There are five types of nodes which can be used to create dialog trees (an example of each is shown below). In the following sections, each node will be investigated in more detail.

<img width="1495" alt="Bildschirm­foto 2023-02-23 um 15 00 30" src="https://user-images.githubusercontent.com/6544636/220929156-c59c01df-6c07-46f3-9c95-72415b34e16b.png">


#Dialog Nodes 

Dialog nodes are the standard nodes for building a dialog graph.
Here, you can define a system question and the possible types of user answers to that questions.
Each answer can then be connected to another node in the dialog graph (See \Fref{fig:pfade}), so that the dialog continues in a different way depending on how the user answers.
The answers defined here, act as prototype answers for the using understanding module of the dialog system. Whatever actual users input will be compared to each of these prototypes and the most similar prototype to the users input will then be selected.