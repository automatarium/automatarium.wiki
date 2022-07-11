The `jflap-translator` package is used to convert JFLAP's `.jff` file format into an Automatarium compatible format (`.json`). It does so by restructuring the `.jff` files, which are in XML format, such that all required keys and values are provided in the output.

For automata, the `.jff` structure is as follows:

```xml
<type>fa</type> <!-- one of "fa", "pda", "turing" -->

<automaton>
  <state id="0" name="qe"> <!-- id and name are auto numbered integers, name appears on the state -->
    <x>100.0</x> <!-- x position -->
    <y>100.0</y> <!-- y position -->
    <label></label> <!-- (optional), label to be placed at the bottom of a state -->
    <initial /> <!-- (optional), present if the state is an initial state -->
    <final /> <h (optional), present if the state is a final state -->
  </state>

  <transition>
    <!-- relevant to all automata types -->
    <from>0</from> <!-- id of state where transition originates -->
    <to>0</to> <!-- id of state where transition completes -->
    <read>x</read> <!-- symbol used to take transition -->
    <!-- relevant to PDAs-->
    <push>A</push> <!-- symbol to push onto the stack -->
    <pop>A</pop> <!-- symbol to pop off the stack -->
    <!-- relevant to Turing Machines -->
    <write>x</write> <!-- symbol to write to the current pointer position -->
    <move>R</move> <!-- direction to move tape pointer; one of "L", "R" -->
  </transition>

  <note>
    <text>This is a comment</text> <!-- text to appear in a comment -->
    <x>150.0</y> <!-- x position -->
    <y>150.0</y> <!-- y position -->
  </note>

</automaton>
```

While Automatarium contains all of the above information, there are some changes due to discrepancies that must be adhered to. Some examples of which are the naming conventions used like "fa" vs. "FSA" or "note" vs. "comment". Furthermore, Automatarium's format contains additional information for a single project such as the project id, project metadata, configuration, and tests. This structure is defined as below:

```js
{
  "_id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx", // crypto.randomUUID(), project identifier
  "states": [{
    "id": 0, // auto numbered id
    "name": "" // (optional), name to appear on state; default is state id prepended with q
    "x": 100, // x position
    "y": 100, // y position
    "isFinal": true // whether state is final (boolean)
  }],
  "transitions": [{
    "id": 0, // unique id for transition
    "from": 0, // id of state where transition originates
    "to": 0, // id of state where transition completes
    "read": "a" // symbol that is used for this transition - lambda represented by "", can include ranges such as "[a-z]"
  }],
  "comments": [{
    "id": 0, // unique id for comment
    "text": "This is a comment" // text to appear in a comment
    "x": 150, // x position
    "y": 150, // y position
  }],
  "tests": {
    "single": "abcd" // input to be loaded into input trace
    "batch": [ // inputs to be loaded into multi run
      "a",
      "ab",
      "abc",
      "abcd"
    ]
  },
  "initialState": 0, // state id corresponding to initial state
  "meta": { // metadata relating to the project
    "name": "project name",
    "dateCreated": 1234567890, // number of ms since the epoch
    "dateEdited": 1234567890, // number of ms since the epoch
    "version": "1.0.0",
    "automatariumVersion": "1.0.0"
  },
  "config": {
    "type": "FSA", // type of automaton, one of "FSA", "PDA", "TM"
    "statePrefix": "q", // character to be prepended to all state ids
    "color": "red" // colour of automaton states
  }
}
```

The conversion itself uses the [`xml-js`](https://www.npmjs.com/package/xml-js) library which includes a method called `.xml2json()`. The `.jff` file data is passed into this function and then parsed as a `.json` using the Javascript `JSON.parse()` method. Once this is complete, it is simply a matter of restructuring the data as defined above. Of course, some of the information contained within Automatarium files is not present within the `.jff` files. In such cases, this data is imputed with reasonable values (e.g. the tests property is instantiated as blank).