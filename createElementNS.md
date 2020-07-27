# CreateElementNS
Creates an element with a namespace

`DeStagnate.createElement(namespaceURI, tagName, props?, children?, ...childrenArgs)`

Type definitions can be found below

```ts
type ChildrenFlatArrayType = HTMLElement[]
    | string[]
    | number[]
    | Element[]
    | ((HTMLElement | Element) | string)[]
    | ((HTMLElement | Element) | number)[]
    | (string | number)[]
    | ((HTMLElement | Element) | string | number)[]
    | (HTMLElement | Element)[]

type ChildrenArrayType = ChildrenFlatArrayType
    | ChildrenArrayType[]

type ChildrenType = HTMLElement
    | string 
    | number 
    | ChildrenArrayType
    | Element
    
/**
 * Creates a child element to deStagnate
 * @param {string | null} namespaceURI - namespace uri
 * @param {string} tagName - name of HTML element
 * @param {undefined | Object.<string, string | number>} props - element properties, such as class, innerHTML, id, style, etc
 * @param {undefined | Element | string | number | Array.<Element> | Array.<string> | Array.<number>} children - children of this element. Can be nothing, number (converted to string), string (text), or another element. An array of any of these will create multiple children
 * @param {...(HTMLElement | string | number)} childrenArgs - rest parameter of children
 * @returns {HTMLElement} html element
 */
export const createElementNS = (
    namespaceURI: keyof SVGElementTagNameMap | "http://www.w3.org/1999/xhtml" | "http://www.w3.org/2000/svg" | null,
    tagName: keyof SVGElementEventMap | string,
    props?: {[key: string]: string | number},
    children?: ChildrenType,
    ...childrenArgs: ChildrenArrayType
) => Element
```

## Usage
[See example](https://luke-zhang-04.github.io/DeStagnate/http://127.0.0.1:5501/docs/#svg-h)
[See source code of example](https://github.com/Luke-zhang-04/DeStagnate/blob/master/docs/src/svg.js)
