# CreateDSComponent
Creates a nested component

`DeStagnate.createDSComponent(Componnet, props?, ref?)`

Type definitions can be found below

```ts
type DeStagnateConstructor<Props, State> = new (
    parent: HTMLElement,
    props?: Props,
)=> DeStagnate<Props, State>

type Obj = Record<string, unknown>

/**
 * Creates nested DeStagnate component
 * @param {DeStagnateConstructor} Component - DeStagnate component
 * @param {Object<string, unknown>} props - props of component
 * @param {Object<string, undefined | DeStagnate>} ref - ref object
 * @returns {HTMLDivElement} parent of component
 */
const createDSComponent = <Props = Obj, State = Obj> (
    Component: DeStagnateConstructor<Props, State>,
    props?: Props,
    ref?: Ref<DeStagnate<Props, State>>,
) => HTMLDivElement
```

## Usage

[See example](https://luke-zhang-04.github.io/DeStagnate/#nested-h)
[See source code of example](https://github.com/Luke-zhang-04/DeStagnate/blob/master/docs/src/tictactoe.ts)
