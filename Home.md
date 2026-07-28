# Foblex Flow

[`@foblex/flow`](https://www.npmjs.com/package/@foblex/flow) is an Angular-native node editor library for production workflow builders, AI pipelines, and interactive diagram editors. It is MIT licensed and built for Angular rather than wrapping a React editor.

The documentation portal at [flow.foblex.com](https://flow.foblex.com/) is the canonical source for current APIs and examples.

## Start here

- [Get started](https://flow.foblex.com/docs/get-started)
- [Documentation](https://flow.foblex.com/docs/intro)
- [Examples](https://flow.foblex.com/examples/overview)
- [Angular version compatibility](https://flow.foblex.com/docs/angular-version-compatibility)
- [Managed Flow State](https://flow.foblex.com/docs/managed-flow-state)
- [React Flow vs Foblex Flow for Angular teams](https://flow.foblex.com/docs/react-flow-vs-foblex-flow-for-angular-teams)
- [Changelog](https://github.com/Foblex/f-flow/blob/main/CHANGELOG.md)

## Install

For a new Angular application:

```bash
ng add @foblex/flow
```

For an Nx workspace:

```bash
nx g @foblex/flow:add
```

The schematic installs the required companion packages and wires the shipped default theme. See the [installation guide](https://flow.foblex.com/docs/get-started) for manual setup and version compatibility.

## Minimal editor

```html
<f-flow fDraggable>
  <f-canvas>
    <f-connection fSourceId="a-out" fTargetId="b-in"></f-connection>

    <div fNode fDragHandle [fNodePosition]="{ x: 24, y: 24 }">
      Drag me
      <div fConnector fConnectorType="source" fConnectorId="a-out"></div>
    </div>

    <div fNode fDragHandle [fNodePosition]="{ x: 244, y: 24 }">
      Drag me too
      <div fConnector fConnectorType="target" fConnectorId="b-in"></div>
    </div>
  </f-canvas>
</f-flow>
```

Connections reference `fConnectorId` values through `fSourceId` and `fTargetId`. Use the unified `fConnector` directive for new code.

## State ownership

Classic mode keeps graph records in your application and emits interaction events. Optional Managed Flow State adds typed records, snapshots, batching, undo, and redo through `provideFFlow(withFlowState())`. In both modes your application owns validation, permissions, persistence, and business meaning.

## AI and LLM resources

- [`llms.txt`](https://flow.foblex.com/llms.txt) — documentation index for agents
- [`llms-full.txt`](https://flow.foblex.com/llms-full.txt) — complete LLM-readable reference
- [`AI.md`](https://github.com/Foblex/f-flow/blob/main/libs/f-flow/AI.md) — verified code-generation rules for `@foblex/flow`

## Support

- [GitHub Discussions](https://github.com/Foblex/f-flow/discussions)
- [Issue tracker](https://github.com/Foblex/f-flow/issues)
- [MIT License](https://github.com/Foblex/f-flow/blob/main/LICENSE)