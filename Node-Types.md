# Overview

There are five types of nodes which can be used to create dialog trees (an example of each is shown below). In the following sections, each node will be investigated in more detail.

<img width="1495" alt="Bildschirm­foto 2023-02-23 um 15 00 30" src="https://user-images.githubusercontent.com/6544636/220929156-c59c01df-6c07-46f3-9c95-72415b34e16b.png">


# Dialog Nodes 

<img width="351" alt="Bildschirm­foto 2023-02-23 um 15 06 39" src="https://user-images.githubusercontent.com/6544636/220930634-12b0a3a4-5d55-47cd-876e-3304e432b472.png">

Dialog nodes are the fundamental building blocks of the dialog graph and allow branching dialog flow.
These nodes allow you to define a system utterance (some type of information or questions that should be given to the user) and a finite set of possible end-user answer prototypes (a list of the different replies a user could give to this node).

Each of the user responses you list can then be matched with a user's actual input at runtime in order to select which one is the best match, and by extension which node in the graph to visit next.

In case the intent-recognition fails, you can add synonyms for a user response by adding another possible answer with different text and connecting it to the same follow-up node.

# Information Nodes

<img width="423" alt="Bildschirm­foto 2023-02-23 um 15 18 44" src="https://user-images.githubusercontent.com/6544636/220933438-c73519f2-e1c2-442b-990c-abfe7aa58e66.png">

Information nodes output information to the end-user without asking for any response. As such, they are directly connected to a single follow-up node.
They are useful for presenting information, such as hints, when a decision from the end-user is not necessary.
In this way, they can be used to split up long system answers into shorter, easier to read chunks to avoid overwhelming an end-user.
For such use-cases you could combine one or more information nodes with a single dialog node or variable, to split up a long text before asking a question.
