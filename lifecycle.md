# Lifecycle Methods

## Table of Contents
- [Mounting](https://github.com/Luke-zhang-04/DeStagnate/wiki/lifecycle#mounting)
- [State](https://github.com/Luke-zhang-04/DeStagnate/wiki/lifecycle#state)
- [Render](https://github.com/Luke-zhang-04/DeStagnate/wiki/lifecycle#render)
- [Updating](https://github.com/Luke-zhang-04/DeStagnate/wiki/lifecycle#updating)
- [Error catching](https://github.com/Luke-zhang-04/DeStagnate/wiki/lifecycle#error-catching)
- [Unmounting](https://github.com/Luke-zhang-04/DeStagnate/wiki/lifecycle#unmounting)

## Mounting
These methods are related the the mouning of a component

Components must be manually mounted initially using the `mount()` or `mountComponent()` methods. A component cannot mount itself.

```ts
/**
 * Initial mounting to be manually called
 * @public
 * @instance
 * @readonly
 * @returns {HTMLElement | Array.<HTMLElement> | error} - result of append child to parent element
 */
public readonly mountComponent = () => HTMLElement | HTMLElement[] | Error
public readonly mount = this.mountComponent

/**
 * What to call right after component mounting
 * @public
 * @instance
 * @returns {void} void
 */
public componentDidMount = () => void // Note that this function may return anything, but return void by default

/**
 * What to call just before component mounting
 * @public
 * @instance
 * @returns {void} void
 */
public componentWillMount = () => void // Note that this function may return anything, but return void by default
```

## State
Every time state mutates, the component also updates.

```ts
export default abstract class DeStagnate
    <Props = Record<string, unknown>, State = Record<string, unknown>> {

    /**
     * Sets state
     * @public
     * @instance
     * @param {State} obj - state to set
     * @returns {void} void
     */
    public setState = (obj: State) => void

    /**
     * State of component. Works similar React State
     * @type {Object.<string, unknown> | undefined}
     * @protected
     * @instance
     */
    protected state: State // State is protected. To access state outside, see the getState getter

    /**
     * Public getState getter as this.state itself is protected
     * @public
     * @instance
     * @returns {State} component state
     */
    public get getState () => State

}
```
See [this example](https://github.com/Luke-zhang-04/DeStagnate/blob/master/docs/examples/counter.js) for help on using state


## Render
This method is compulsory

Render is the output a component gives off and displays to the DOM. You can use `document.createElement`, or better, use [DeStagnate.createElement method](https://github.com/Luke-zhang-04/DeStagnate/wiki/createElement)
```ts
/**
 * Rendering HTML, must be part of extended class
 * @public
 * @instance
 * @abstract
 * @returns {null | HTMLElement | Array.<HTMLElement> | Element | Array.<Element>} if returns null error will be thrown
 */
public abstract render = (): null | HTMLElement | HTMLElement[] | Element | Element[] => null
```

## Updating
These methods are called on state mutation
```ts
/**
 * What to call after component update (state mutation)
 * @public
 * @instance
 * @returns {void} void
 */
public componentDidUpdate = (): void => undefined

/**
 * What to call before component update (state mutation)
 * @public
 * @instance
 * @returns {void} void
 */
public componentWillUpdate = (): void => undefined
```

## Error catching
```js
/**
 * Called when component catches error. Default behaviour is console.error
 * @param {Error} error - error object with info
 * @returns {void} void
 */
public componentDidCatch = (error: Error) => void
```

## Unmounting
```ts
/**
 * Unmounting to be manually called 
 * @public
 * @instance
 * @readonly
 * @returns {void} - void
 */
public readonly unmountComponent = () => void
public readonly unmount = this.unmountComponent

/**
 * What to call before component unmounting
 * @public
 * @instance
 * @returns {void} void
 */
public componentWillUnmount = () => void // Note that this function may return anything, but return void by default
```
