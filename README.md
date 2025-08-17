# Reverse Mode Automatic differentiation from scratch

This project is influenced by micrograd from Andrej Karpathy and from the book "Alice's adventures in
a differentiable wonderland" by Simone Scardapane.

Here is the underlying equation of backpropogation, where to find the gradient of weight in layer 'i'
with respect to target, 'y', we need, input gradients of all previous layers multiplied by the weight gradient 
of the current layer 'i'.

![Formula from Simone Scardapane's book](img.png)

Here I have attempted to recreate the reverse mode automatic differentiation method of backpropogation
in a neural network.
But instead of having data as nodes, I have made Operations as nodes, with gradients calculated for them.

## So far, these operations have been created:
-Linear layer
-ReLU activation
-MSE loss
-Branching operations (Additions, etc.)


## Status
Work in progress, code coming soon!

