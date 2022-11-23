**All of the code for mods is written in JSON format,  but JS can be included in the `"customBehaviors"` section (see below).**
## `{}`

Contains the mod in an object.

### `{"buildings":{<...>}}`

Contains every type of building for a mod (aka the things that produce the Clickables).

#### `{"buildings":{"en":[]}}`

Contains the Electron Neutrino (V<sub>e</sub>) buildings.

#### `{"buildings":{"e":[]}}`

Contains the Electron (e<sup>-</sup>) buildings.

#### `{"buildings":{"u":[]}}`

Contains the Up Quark (u) buildings.

#### `{"buildings:":{"<e/en/u>":[]}}`

Inside the respective `"en"`, `"e"`, or `"u"` categories, the elements inside of the list to create a building look like this:

**`{<...>{"price": <int>}<...>}`**

The initial price of the building.

**`{<...>{"name": <string>}<...>}`**

The name (conventionally in Sentence case) for the building (this is seen by the player!).

**`{<...>{"perSecond": <int>}<...>}`**

The added change in the clickable unit per second.

**`{<...>{"id": <string>}<...>}`**

The camel-case version of `"name"`. No spaces, alphanumeric.

### `{"customBehaviors":<string (JS code)>}`
Pure JavaScript code ran on `window.onload`.