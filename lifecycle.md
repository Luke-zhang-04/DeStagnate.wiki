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
If no parent was passed in initially or set before, the parent parameter is required.

```ts
/**
 * Initial mounting to be manually called
 * @public
 * @instance
 * @readonly
 * @param {HTMLElement | undefined} parent - parent element to mount with; optional
 * @returns {HTMLElement | Array.<HTMLElement> | error} - result of append child to parent element
 */
public readonly mountComponent = (parent?: HTMLElement) => HTMLElement | HTMLElement[] | Element | Element[] | Error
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
     * Public getState getter as this.state itself is protected
     * @public
     * @instance
     * @returns {State} component state
     */
    public get getState (): State

    /**
     * Get component state
     * @protected
     * @instance
     * @returns {State} component state
     */
    protected get state (): State

    /**
     * Sets component state
     * WARN: do not use this method to mutate the state directly. Only do this in the constructor.
     * @protected
     * @instance
     * @param {State} obj - state to set
     */
    protected set state (obj: State)

    /**
     * Sets state
     * @public
     * @instance
     * @readonly
     * @param {Partial<State>} obj - state to set
     * @returns {void | Error} void
     */
    public readonly setState = (obj: Partial<State>): => void | Error
}
```
See [this example](https://luke-zhang-04.github.io/DeStagnate/state) for help on using state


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
```ts
/**
 * Called when component catches error. Default behaviour is console.error
 * @param {Error} error - error object with info
 * @returns {void} void
 */
public componentDidCatch = (error: Error) => void

/**
 * Called when component catches a warning. Default behaviour is console.warn
 * @param {string} msg - warning message
 * @returns {void} void
 */
public componentDidWarn = (msg: string) => void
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

## Force Update
```ts
/**
 * Forces a component to update
 * Follows the same component updating procedure as setState without modifying state
 * @public
 * @instance
 * @readonly
 * @returns {void | Error} returns error if error is thrown
 */
public readonly forceUpdate = () => void | Error
```
