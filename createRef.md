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

## Usage
[See example](https://luke-zhang-04.github.io/DeStagnate/http://127.0.0.1:5501/docs/#ref-h)
[See source code of example](https://github.com/Luke-zhang-04/DeStagnate/blob/master/docs/src/ref.ts)
