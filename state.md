# State
Stores the state of a component

Every time state is mutated, the component is updated.

During state mutation, `componentWillUpdate()` and `componentDidUpdate()` [lifecycle methods](https://github.com/Luke-zhang-04/DeStagnate/wiki/lifecycle) are called.

The type definition of the props object is defined my a generic, as shown below.

```ts
import DeStagnate, {createElement} from "destagnate"

interface State {
    count: number,
}

class MyComponent extends DeStagnate<{}, State> {

    public constructor (parent: HTMLElement) {
        super(parent)

        this.state = {
            count: 0,
        }
    }

    public componentDidMount = (): void => {
        setInterval(() => {
            this.setState({count: this.state.count + 1})
        }, 1000)
    }

    public render = (): HTMLElement => createElement(
        "div",
        {},
        createElement(
            "p",
            {},
            "Seconds:",
        ),
        createElement(
            "p",
            {}.
            this.state.count,
        ),
    )

}

const myComponent = new MyComponent(document.querySelector("#props"))
```
