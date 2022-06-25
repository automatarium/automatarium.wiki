<img align="right" width="269" alt="image" src="https://user-images.githubusercontent.com/8862273/175766061-0a45f17a-596e-41e6-b6c9-8da3fb2c121f.png">

Automatarium has the scope to support a full suite of formal language theory tools in the future to assist with studies and scholarly work.

[JFLAP](https://www.jflap.org/) is a good starting point for the features we would like to implement, the image to the right being the different files that JFLAP supports (as of v7.1).

Automatarium currently supports creating and testing **finite automata**, and we would like to focus on **pushdown automata** and **Turing machines** next. Other useful tools would include grammars and regular expressions.

Other plans include some graph layout algorithms such as described in [this paper](http://www.graphviz.org/documentation/TSE93.pdf), converting non-deterministic finite automata into deterministic finite automata, and minimising deterministic finite automata.


## Design

<img width="709" alt="image" src="https://user-images.githubusercontent.com/8862273/175766229-13eb6d86-a32a-4e85-9cc5-6b52f0089390.png">

_The different file types_


<img width="325" alt="image" src="https://user-images.githubusercontent.com/8862273/175766337-b9bb1301-b4f4-4feb-8971-53f12342dd30.png">

_File options for pushdown automata acceptance criteria_


<img width="325" alt="image" src="https://user-images.githubusercontent.com/8862273/175766382-9f93a3d4-4c59-437d-9e53-4af4eef2afa5.png">

_Showing the stack alphabet for pushdown automata in the file info pane_