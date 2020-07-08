# Lifecycle Methods

## Table of Contents

## State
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
    protected state: State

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

## Mounting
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
 * Unmounting to be manually called 
 * @public
 * @instance
 * @readonly
 * @returns {void} - void
 */
public readonly unmountComponent = () => void
public readonly unmount = this.unmountComponent

/**
 * What to call after component mounting
 * @public
 * @instance
 * @returns {void} void
 */
public componentDidMount = () => void // Note that this function may return anything, but return void by default

/**
 * What to call before component mounting
 * @public
 * @instance
 * @returns {void} void
 */
public componentWillMount = () => void // Note that this function may return anything, but return void by default

/**
 * What to call before component unmounting
 * @public
 * @instance
 * @returns {void} void
 */
public componentWillUnmount = () => void // Note that this function may return anything, but return void by default
```

## Render
This method is compulsory
```ts
/**
 * Rendering HTML, must be part of extended class
 * @public
 * @instance
 * @abstract
 * @returns {null | HTMLElement | Array.<HTMLElement>} if returns null error will be thrown
 */
public abstract render = (): null | HTMLElement | HTMLElement[] => null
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
