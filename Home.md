d3-sankey-diagram is a JavaScript library for creating [Sankey diagrams](https://en.wikipedia.org/wiki/Sankey_diagram) using [d3](https://d3js.org/). See the [live examples](https://ricklupton.github.io/d3-sankey-diagram) to get an idea of what it does.

## API

```js
var sankeyDiagram = require('d3-sankey-diagram'),
    diagram = sankeyDiagram();
```

<a name="sankeyDiagram" href="Home#sankeyDiagram">#</a> <b>sankeyDiagram</b>()

Creates a new Sankey diagram component.

<a name="diagram" href="Home#diagram">#</a> <b>diagram</b>(<i>selection</i>)

Apply the diagram to a selection. An existing `svg` element within the selection will be used, or a new element appended. For example:

```js
d3.select('#sankey')
    .datum(sankey)
    .call(diagram);
```

The Sankey data is taken from the selection's bound data, which should be an object with the following keys:

 - *nodes*: list of node objects (default `[]`)

   ```js
   {
       id: 'a',         // required
       direction: 'r',  // optional: either 'r' or 'l'
       ...              // other attributes are up to you
   }
   ```

 - *links*: list of link objects (default `[]`)

   ```js
   {
       source: 'a',    // required
       target: 'b',    // required
       type: 'x',      // optional
       ...             // other attributes are up to you
   }
   ```

 - *order*: optional list of layers

   If *order* is not specified, the nodes are automatically assigned to layers. If *order* is specified, it is
   used directly and no rank assignment or ordering algorithm takes place.

   The *order* structure has three nested lists: *order* is a list of layers, each of which is a list of bands, each of which is a list of node ids. For example,

   ```js
   [
      [ ["layer 1 band 1"], ["layer 1 band 2"] ],
      [ ["layer 2 band 1"], ["layer 2 band 2"] ],
      ...
    ]
    ```

 - *rankSets*: list of rank set constraints (default `[]`)

   Optional constraints to keep nodes in the same layer. Each entry has the form
   
   ```js
   {
       type: 'same|min',   // optional, default 'min'
       nodes: [node ids],  // required
   }
   ```

 - *alignTypes*: boolean (default `false`). Whether to align link types across nodes, or order links to minimise crossings.

### Dimensions

<a name="width" href="Home#width">#</a> diagram.<b>width</b>([<i>value</i>])

If *value* is specified, set the width of the diagram, otherwise return the current value.

<a name="height" href="Home#height">#</a> diagram.<b>height</b>([<i>value</i>])

If *value* is specified, set the height of the diagram, otherwise return the current value.

<a name="margin" href="Home#margin">#</a> diagram.<b>margin</b>({ [<i>top</i>], [<i>right</i>], [<i>bottom</i>], [<i>left</i>] })

If called with an argument, set the margins of the diagram, otherwise return the current value.

### Transitions

<a name="duration" href="Home#duration">#</a> diagram.<b>duration</b>([<i>duration</i>])

If *duration* is specified as a number, sets the transition duration in milliseconds. If *duration* is `null`, transitions are disabled. If *duration* is not specified, return the current duration.

Transitions are not fully supported by `jsdom`, so to use the diagram with node, you need to call
```js
diagram.duration(null);
```

### Data

<a name="scale" href="Home#scale">#</a> diagram.<b>scale</b>([<i>scale</i>])

If *scale* is specified as a number, sets the diagram scale. If *scale* is `null`, the scale will be reset and automatically calculated the next time the diagram is called. If *scale* is not specified, return the current scale.

<a name="linkValue" href="Home#linkValue">#</a> diagram.<b>linkValue</b>([<i>linkValue</i>])

If *linkValue* is specified, sets the value accessor to the specified function. If *linkValue* is not specified, return the current accessor.

The function is called with the graphlib edge object, with the original link accessible under the `data` attribute. The default implementation is

```js
function linkValue(e) {
    return e.data.value;
}
```

### Link appearance

<a name="linkTypeTitle" href="Home#linkTypeTitle">#</a> diagram.<b>linkTypeTitle</b>([<i>linkTypeTitle</i>])

If *linkTypeTitle* is specified, sets the link type accessor to the specified function. This is displayed in the link title element. If *linkTypeTitle* is not specified, return the current accessor.

The function is called with the graphlib edge object, with the original link accessible under the `data` attribute. The default implementation is

```js
function linkTypeTitle(e) {
    return e.data.type;
}
```

<a name="linkColor" href="Home#linkColor">#</a> diagram.<b>linkColor</b>([<i>linkColor</i>])

If *linkColor* is specified, sets the link color accessor to the specified function, otherwise return the current accessor.

The function is called with the graphlib edge object, with the original link accessible under the `data` attribute. The default implementation is returns `null`.

<a name="linkOpacity" href="Home#linkOpacity">#</a> diagram.<b>linkOpacity</b>([<i>linkOpacity</i>])

If *linkOpacity* is specified, sets the link opacity accessor to the specified function, otherwise return the current accessor.

The function is called with the graphlib edge object, with the original link accessible under the `data` attribute. The default implementation is returns `null`.

### Node appearance

<a name="nodeTitle" href="Home#nodeTitle">#</a> diagram.<b>nodeTitle</b>([<i>nodeTitle</i>])

If *nodeTitle* is specified, sets the title accessor to the specified function. If *nodeTitle* is not specified, return the current accessor. The default implementation is

```js
function nodeTitle(d) {
    return d.id;
}
```

### Events

<a name="on" href="Home#on">#</a> diagram.<b>on</b>(<i>type</i>[, <i>listener</i>])

Adds or removes an event *listener* for the specified *type*. The *type* string is one of `selectNode`, `selectLink` or `selectGroup`. The *listener* is invoked with the context as the element and one argument, the corresponding data.

If *listener* is not specified, returns the currently-assigned listener for the specified *type*, if any.