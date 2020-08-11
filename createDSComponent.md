# CreateDSComponent
Creates a nested component

**WARNING** This function has been depreciated since verison 1.6.0. It is still usable for backwards compatibility, but it is highly discouraged.

`DeStagnate.createDSComponent(Component, props?, ref?)`

Type definitions can be found below

```ts
type DeStagnateConstructor<Props, State> = new (
    parent: HTMLElement,
    props?: Props,
)=> DeStagnate<Props, State>

type Obj = Record<string, unknown>

/**
 * Creates nested DeStagnate component
 * @deprecated do not use this function, since 1.6.0
 * @see {@link https://github.com/Luke-zhang-04/DeStagnate/wiki/createDSComponent}
 * @see {@link https://github.com/Luke-zhang-04/DeStagnate/wiki/nestedComponents}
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

## Depreciation
The main problem with this method is that it's use causes it to create a new instance each time. For the new alternative, see [nested components](https://github.com/Luke-zhang-04/DeStagnate/wiki/nestedComponents)
