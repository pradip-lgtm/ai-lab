 
# ai-lab

Learning AI from the inside, in public: from my first line of Python to neural networks, written by hand.

I'm a CTO who started Python in December 2026. Instead of only calling AI APIs, I'm writing the maths that makes models learn: values, gradients, `backward()`, loss functions and gradient descent. Every step is a Jupyter notebook with tests.

## Project: SaveSense

An offline phone app that suggests the gentlest way to reach a savings goal. Its "brain" is a small autograd engine I'm writing myself:

- every number remembers how it was calculated (a computation graph)
- `backward()` finds how much each spending category moves you away from your goal
- gradient descent suggests where to cut, and the app learns from what you accept or reject

No server, no account: your data never leaves your phone.

## Progress

| Step | What I learned | Status |
|---|---|---|
| Python 1 | values, lists, loops, functions, dicts: a neuron, ReLU, MSE, argmax | done |
| SaveSense 1 | spending as data: lists of dicts, nested loops, sorting | done |
| SaveSense 2 | my first class: `Value`, methods, sets, recursion, counting graph nodes | done |
| SaveSense 3 | special methods (`+`, `*`), closures, topological order, `backward()` | in progress |

## How to run

1. Install Python and Jupyter (`pip install notebook`).
2. Open a notebook with `jupyter notebook` and run the cells in order (Shift + Enter).
3. Each exercise has a check cell that prints PASS.
