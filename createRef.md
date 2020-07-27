# CreateRef
Creates a reference to a DeStagnate class or HTMLElement

`DeStagnate.createRef()`

Type definitions can be found below

```ts
type DeStagnate = import("destagnate").default
 
interface Ref<T = DeStagnate | HTMLElement> {
    current: T | null,
}

/**
 * Creates a reference for a nested component
 * @returns {Object<string, null>} empty ref object
 */
const createRef = <T = DeStagnate | HTMLElement>() => Ref<T>
```
