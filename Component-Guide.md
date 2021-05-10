This document starts with a very basic guide on creating components. It is followed by more detailed documentation on the component API.

# First Steps
Every Component must follow these steps to be enabled in Casper. It is best to do these first.
1. A component file should go in `src/schema`. The file name should reflect the component it contains.
2. Import the component file in `src/schema/index.ts`.
3. Start your component file with the following template:
```ts
import { Component } from '../component';

export namespace YourComponentName {}
Component.register(YourComponentName);
```
Now, Casper will attempt to use the component when it loads. However, it will not currently compile. We'll fix that in the next step.

# Basic Use
The simplest possible component simply contains a KEY:
```ts
import { Component } from '../component';

export namespace YourComponentName {
    export const KEY = 'yourKey';
}
Component.register(YourComponentName);
```
This will now compile successfully.

The KEY of a component serves several purposes.
Primarily, it is the programmatic identifier for this component. If you want to refer to a component inside another component, you must use a KEY.
Additionally, influences the default behavior of the component. Without any additional information, the above component checks the data for `yourKey`, and if it exists, it will be copied directly to the output under 'yourKey'. Like so:
```yaml
-
  name: ExampleEntity
  id: entity.example
  yourKey: data
```
```json
{
  "name": "ExampleEntity",
  "id": "entity.example",
  "yourKey": "data"
}
```

The above code can be compiled and run successfully. However, if you try to actually add `yourKey` to any data, it will fail validation. This is because we have not yet told the schema validator that `yourKey` exists. Here is how we do so:

```ts
import { Component } from '../component';

export namespace YourComponentName {
    export const KEY = 'yourKey';
}
Component.register(YourComponentName);

declare module '.' {
    export interface EntityData {
        /**
         * This comment should include a description of the data and how it should be used.
         * This comment can be used for error reporting, validation, and documentation.
         */
        yourKey?: string;
    }
}
```

This looks like a lot of boilerplate, and it isn't immediately clear what this does. In TypeScript, an interface is a description of the structure of data or an object. EntityData is the information used by the validator to check that data conforms to an expected structure. By declaring `module '.'`, we are injecting the following code into the root schema module at `src/schema/index.ts`. This allows us to modify EntityData without changing `src/schema/index.ts`. Once EntityData is modified, the validator knows that some Entities will have a `yourKey` component, and the data should be a single string.

## Complex Data

What if we want more complex data than a string?

```ts
import { Component } from '../component';

export namespace YourComponentName {
    export const KEY = 'yourKey';

    export interface Data {
        /**
         * This comment should describe the data in the same way as the `yourKey` comment.
         */
        args: string[];

        /**
         * This comment as well.
         */
        count: number;
    }
}
Component.register(YourComponentName);

declare module '.' {
    export interface EntityData {
        /**
         * This comment should include a description of the data and how it should be used.
         * This comment can be used for error reporting, validation, and documentation.
         */
        yourKey?: YourComponentName.Data;
    }
}
```

You can create more interfaces and refer to them in other interfaces. The data for the above would be like this:

```yaml
-
  name: ExampleEntity
  id: entity.example
  yourKey:
    args:
      - aaa
      - bbb
    count: 7
```
```json
{
  "name": "ExampleEntity",
  "id": "entity.example",
  "yourKey": {
    "args": ["aaa", "bbb"],
    "count": 7
  }
}
```

## Data Processing

Sometimes you want a component to do more work than simply copying data from input to output. For example, you may want certain properties of the output to be computed, rather than explicitly input by a user. Lets modify the above example so that `count` is added to each `arg` instead of being output directly:

```ts
import { Component } from '../component';

export namespace YourComponentName {
    export const KEY = 'yourKey';

    export interface Data {
        /**
         * This comment should describe the data in the same way as the `yourKey` comment.
         */
        args: string[];

        /**
         * This comment as well.
         */
        count: number;
    }

    export function process(data: Data, ctx: Component.Context) {
        return {
            args: data.args.map((arg) => arg + data.count),
        }
    }
}
Component.register(YourComponentName);

declare module '.' {
    export interface EntityData {
        /**
         * This comment should include a description of the data and how it should be used.
         * This comment can be used for error reporting, validation, and documentation.
         */
        yourKey?: YourComponentName.Data;
    }
}
```
```yaml
-
  name: ExampleEntity
  id: entity.example
  yourKey:
    args:
      - aaa
      - bbb
    count: 7
```
```json
{
  "name": "ExampleEntity",
  "id": "entity.example",
  "yourKey": {
    "args": ["aaa7", "bbb7"]
  }
}
```

This is obviously not a very useful example, but it shows how to use the `process` function of a component.

`process` is a special function, one of several in the component API. When a component is being resolved, the data is passed to the `process` function before being set in the output manifest. It is worth noting that the output data structure does not need to match the input data structure. You can return whatever is relevant. Component.Context is an object with a lot of information and utility that may or may not be relevant to every component. As a simple example, the id of the entity currently being processed can be found at `ctx.id`. More details can be found in the full API documentation below.

## Component Combos

It is better to re-use an existing component than to duplicate functionality. For example, if you are writing a component for D&D classes, you may want each class to have some text briefly describing the class. Rather than creating `class.description`, it is better to use the already existing `description` component. In order to ensure that every `class` has a `description`, `description` should be marked as required:

```ts
import { Component } from '../component';

export namespace Class {
    export const KEY = 'class';
    export const REQUIRES = ['description'];

    export interface Data { ... }
}
Component.register(Class);
...
```

The special variable `REQUIRES` is an optional list of component `KEY`s. The component system will automatically check if an entity includes all the other components in `REQUIRES`. If they are not all present, it is considered a parsing failure--an error is output and that specific entity is ignored. 

Note that components should not require each other in a loop. There should be a hierarchy of components without any topographical cycles. If two components are so strongly coupled that they always exist together, they should be merged into a single component.

# The Component API
## The Context
The context is generated every time an entity is processed by a component. It contains the following information:
### entities
This is a map of string `id`s to `EntityData`s. This is the data directly from the source before any processing.
### manifest
This is the work-in-progress output manifest. This is a map from string `id`s to objects. The objects are output entities in their current form.
If you know another component has already been resolved, you can access its output for each entity here.
### passed
This is a map of string `KEY`s to arrays of string `id`s. When a component is resolved, it puts the ids of all entities that triggered it here.
This is a way to check if you can expect a component's output on an entity, or as a way to find all entities that have a specific component.
### parent
The current entity being processed. This is partial/in-progress data, not the source data. this is the state of the entity directly before this component is added to it.
### id
The string `id` of the entity currently being processed.
### data
The source `EntityData` for the entity currently being processed.
### markdown
This is a markdown `Converter` powered by Showdown. Most of the time, you'll just want `ctx.markdown.makeHtml(string)`. This markdown converter is pre-configured, and includes custom Casper syntax parsing.
### components
This is a list of `Component`s, in order of when they will be/have been processed. Components are sorted topographically to determine this order. More on that in the Component documentation below.

## Component
### Fields
#### KEY
Required. This is the primary identifier for the component. It also helps define default the behavior for optional functions below.
Notably, an empty component with only a KEY simply copies everything from `data[KEY]` to `manifest[id][KEY]`.
#### REQUIRES
Optional. This is an array of string `KEY`s referring to other components. If one component `REQUIRES` another, any entities that include the first component must also include the second in order to pass validation.
Note: This should not be two-way. Components should have a hierarchy and should not create a dependency cycle.
If two components are so strongly coupled that they always appear together, they should be merged into a single component. This is used for the type analysis system, as well as ordering component execution.
#### OPTIONAL
Optional. Like `REQUIRES`, this is an array of string `KEY`s. Unlike `REQUIRES`, this does not affect data validation. Also like `REQUIRES`, this should not be two-way. Instead, this marks components that you might expect alongside this component, but not always. This is used to define a hierarchy of components. If a component marks another component as `OPTIONAL`, and both components are on the same entity, the first component is considered "more important". This is used for the type analysis system, as well as ordering component execution.
#### WAIT_FOR
Optional. This is an array of string `KEY`s. This does not affect the hierarchy for type analysis, but does effect the ordering of component execution. This component will not resolve until all the components in WAIT_FOR have resolved.
#### HOIST
Optional. This is a boolean. If it is true, this component will be "hoisted" to the top of the execution order. Internally, all non-hoisted components are automatically set to WAIT_FOR all hoisted components.

Additionally, hoisted components are assumed to be meta-information or very basic information, so they are not considered for type analysis.
#### SINK
Optional. This is a boolean, and is the opposite of HOIST. If it is true, this component will be "sunk" to the bottom of the execution order. Internally, all sunk components are set to WAIT_FOR all non-sunk components.

Additionally, sunk components are assumed to be meta-information or very basic information, so they are not considered for type analysis.
#### SUPPRESS_TYPE
Optional. This is a boolean. If is is true, this component will be excluded from the type analysis system. HOIST and SINK also automatically enable SUPPRESS_TYPE.

### Functions
#### trigger
This function accepts only a `Component.Context`, and returns a boolean. The result of the boolean determines whether or not the current entity has this component. If a component should process on all components, this can simply return true.

Default: checks if `Component.KEY` exists in the data.
#### getData
This function accepts only a `Component.Context`, and returns component-specific data from the context.

Default: `return EntityData[Component.KEY]`

#### process
This function accepts data (from `getData`) and a `Component.Context`, and returns processed data ready to go into the output manifest. If this function does not return or returns `undefined`, the `transform` function will not be run.

Default: `return data`

#### transform
This function accepts processed data (from `process`) and a `Component.Context`, and has no return. The transform function is responsible for adding the processed data to the output manifest. If data should go somewhere other than `ctx.parent[Component.KEY]`, the behavior should be defined here.

Default: `ctx.parent[Component.KEY] = data`

### The Component `resolve` process
This takes place after this entity has been validated using `EntityData`'s structure.
1. `trigger` checked. If false, ignore this entity.
2. Add this entity's `id` to this component's `passed` array.
3. Check if the required components are also present. If not, Entity is removed from output and ignored.
4. Call `getData`.
5. Call `process` on the output of `getData`.
6. If the output of `process` is not undefined, call `transform` on the output of `process`.