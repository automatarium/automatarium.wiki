## Overview
The simulation package includes all logic relating to... you guessed it, simulation. The root of the logic begins in `simulateFSA.ts`, where the `simulateFSA()` function takes a graph, and input string, returning the trace of a given simulation (whether it is accepted or rejected).

Before calling this function, the inputted graph is first resolved as per the `resolveGraph()` function in `resolveGraph.ts`. This will firstly de-duplicate transition reads (i.e. remove symbols when there are duplicates, "aaabb" => "ab"), and secondly expand read symbols. Automatarium also supports the functionality of shorthand transition notation (e.g. "[a-d]" => "abcd" and "[0-3]" => "0123"). These functionalities are encapsulated in the `expandReadSymbols()` function. Essentially, when the graph is resolved, it can be considered "purified", and all transitions are in their raw format for ease of computation.

This resolved graph is then passed into the `simulateFSAGraph()` recursive function along with the input, where a few things happen. For the most part, some general logic checks happen to verify whether there is remaining input, or whether a final state has been reached, but a large portion of the logic takes place in the `validTransitions()` function from the `validTransitions.ts` file. As the name suggests, this function finds all transitions that are possible to reach from the current state, and beings by computing the lambda closure which utilises the `closureWithPredicate()` function found in `closureWithPredicate.ts`. Essentially, the algorithm will perform a flood fill on the nodes reachable from the current state, based on the provided predicate. This has been used specifically for lambda transitions, where the predicate is a transition read length being equal to 0. Once this lambda closure has been computed, the direct transitions (i.e. non-lambda transitions) and indirect transitions (i.e. transitions through multiple states using one read symbol) are computed, combined, and returned. This solution prevents infinite lambda loops from happening by treating them differently to regular transitions.

The above steps happen one state at a time, branching off to possible states until a possible path to a final state is found, or the search completes without having found a path to a final state.

## Building Instructions
Automatarium uses yarn as our javascript package manager. In order to get started, it is recommended to ensure that you have yarn installed in your system via `npm install -g corepack` in your terminal. Once you have done so, you can run `corepack enable` to activate yarn in your system. 

Now navigate to the root directory of your project and run `yarn` to download all the dependencies for automatarium. Once all of the dependencies are installed, you should now be able to build automatarium via `yarn build`. You will know it is successful if you see the image below:

<img width="620" alt="Screenshot 2025-05-27 at 2 24 01 am" src="https://github.com/user-attachments/assets/26faddc6-b424-405e-b16c-82e0aac45c85" />

Please note that yarn build will run the following commands in the script:

`yarn lint` - runs eslint to check for any style issues within .js, .ts and .tsx files

`yarn lint fix` - runs eslint to resolve any style issues within .js, .ts and .tsx files

`yarn check:types` - scans for any type errors in .ts and .tsx files

`yarn dev` - starts a dev server at https://localhost:1234

`yarn test` - runs the test script, more information is provided below.

## Testing
The testing of this package takes place using the [`jest`](https://www.npmjs.com/package/jest) library. These tests can be executed by changing directory to the root of the simulation package, and running the `yarn test` command. Each automated test will run and display the summary statistics of the passing and failing tests. For a more detailed breakdown, the `--verbose` flag can be added to the command to display each of the tests, its pass/fail status, and time taken to run the test.

Several Automatarium (`.json`) graphs and `.png` files of those graphs are provided in the `/tests/graphs` directory of the simulation package. The tests provided in the `/tests` directory follow a simple structure.

The `describe()` function is used to provide a name to outline a section of tests. In our use case, this was used to display the name of the file that was being tested.

Each test is created via the `test()` function, and takes in a name as a parameter. This name will be shown alongside the name from the describe function, but at an indented level. This allows the user to easily see the file being tested, as well as the specific test on that file. Within each test, some variables are set up to represent the test being executed (e.g. the trace of a graph, and compared against what is to be expected.

Some tests require more advanced functionality, such as checking for non-deterministic results (i.e. the result can be one of many). As such, we have utilised the [`jest-extended`](https://github.com/jest-community/jest-extended) library, which provides additional functionality such as the one mentioned above.

Below is an example of output from the `yarn test --verbose` command:

![image](https://user-images.githubusercontent.com/79500311/178231900-f78b08e9-b252-4438-babb-31b0827013a7.png)

All files in the directory will be tested, with each file containing multiple tests. Once these have all completed, the user will be presented with an output similar to the following:

![image](https://user-images.githubusercontent.com/79500311/178231988-e655a8d9-8a8b-4876-b043-386588f20888.png)