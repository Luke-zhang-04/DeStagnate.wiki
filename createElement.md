# CreateElement
Creates an HTML element

`DeStagnate.createElement(tagName, props?, children?)`

Type definitions can be found below

```ts
/**
 * All types the children parameter can be
 */
type ChildrenType = HTMLElement[]
    | HTMLElement
    | string 
    | string[] 
    | number 
    | number[]
    | (HTMLElement | string)[]
    | (HTMLElement | number)[]
    | (string | number)[]
    | (HTMLElement | string | number)[]
    
/**
 * Creates a child element to DynamComponent
 * @param {string} tagName - name of HTML element
 * @param {undefined | Object.<string, string | number>} props - element properties, such as class, innerHTML, id, style, etc
 * @param {undefined | Array.<HTMLElement> | HTMLElement | Array.<string> | string | Array.<number> | number} children - children of this element. Can be nothing, number (converted to string), string (text), or another element. An array of any of these will create multiple children
 * @returns {HTMLElement} html element
 */
createElement = <T extends keyof HTMLElementTagNameMap>(
    tagName: T,
    props?: {[key: string]: string | number},
    children?: ChildrenType,
) => HTMLElement
```
