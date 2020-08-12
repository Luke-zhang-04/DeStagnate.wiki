# CreateElement
Creates an HTML element

`DeStagnate.createElement(tagName, props?, children?, ...childrenArgs)`

Type definitions can be found below

```ts
type ChildrenFlatArrayType = (HTMLElement
    | Element
    | number
    | string
    | DeStagnate<unknown, unknown>
)[]

type ChildrenArrayType = ChildrenFlatArrayType
    | ChildrenArrayType[]

/**
 * All types the children parameter can be
 */
type ChildrenType = HTMLElement
    | string 
    | number 
    | ChildrenArrayType
    | Element
    | DeStagnate<unknown, unknown>

type EventFunc = (e: Event)=> void

interface Ref<T = DeStagnate | HTMLElement> {
    current: T | null,
}
    
/**
 * Creates a child element to DynamComponent
 * @param {string} tagName - name of HTML element
 * @param {undefined | Object.<string, string | number | Element | Ref | Function>} props - element properties, such as class, innerHTML, id, style, etc
 * @param {undefined | number | string | HTMLElement | Element | Array.<number | string | HTMLElement | Element>} children - children of this element. Can be nothing, number (converted to string), string (text), or another element. An array of any of these will create multiple children
 * @param {...(number | string | HTMLElement | Element)} childrenArgs - rest parameter of children
 * @returns {HTMLElement} html element
 */
const createElement = <T extends keyof HTMLElementTagNameMap>(
    tagName: T,
    props?: {[key: string]: string | number | Element | Ref | EventFunc},
    children?: ChildrenType,
    ...childrenArgs: ChildrenArrayType
) => HTMLElementTagNameMap[T]
```

## Usage
[See examples](https://luke-zhang-04.github.io/DeStagnate/)
[See source code of examples](https://github.com/Luke-zhang-04/DeStagnate/blob/master/docs/src/)
