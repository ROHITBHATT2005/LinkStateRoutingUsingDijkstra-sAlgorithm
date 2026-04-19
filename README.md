Alright, here’s a more natural, less “AI-polished” version that actually sounds like a student/dev wrote it:

---

# Link-State Routing Visualizer (PyQt)

This is a small project I made to understand how link-state routing works using Dijkstra’s algorithm. Instead of just reading theory, I wanted to actually see how the algorithm runs step by step, so I built this visualizer using PyQt, NetworkX, and Matplotlib.

## What this project does

The app shows a network of routers as a graph and simulates how each router calculates the shortest path to all other routers.

It runs Dijkstra’s algorithm step by step and visually shows:

* which node is currently being processed
* which edges are being checked
* when distances get updated
* when a node is finalized

There’s also a routing table on the side that updates in real time.

## Features

* Simple GUI using PyQt5
* Graph visualization with NetworkX + Matplotlib
* Step-by-step execution (not instant, so you can follow along)
* Speed control using a slider
* Start and Stop buttons
* Routing table updates while the algorithm runs

## How to run

First install the required libraries:

```
pip install pyqt5 networkx matplotlib
```

Then just run the file:

```
python your_file_name.py
```

## How to use it

Click Start to begin the simulation
Adjust the speed using the slider
Click Stop if you want to pause
Watch how each router computes shortest paths one by one

Why I made this

Honestly, this was mainly to understand Dijkstra and link-state routing better. Watching it visually made things much clearer compared to just reading or solving problems on paper.

Possible improvements

If I keep working on this, I might add:

option to create your own graph
better UI
display of actual shortest paths (not just cost)
maybe animations that are a bit smoother


If you want, I can make it even more casual or tailor it for your resume/portfolio.
