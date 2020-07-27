# Props
You can pass in props to your component so they can be accessed later
See [this example](https://github.com/Luke-zhang-04/DeStagnate/blob/master/docs/examples/props.js) for help on using props

The type definition of the props object is defined my a generic, as shown below.

```ts
import DeStagnate, {createElement} from "destagnate"

interface Props {
    exampleArr: string[],
    exampleProp: number,
}

class MyComponent extends DeStagnate<Props> {
    
    render = () => createElement(
        "div",
        {},
        this.props.exampleProp,
    )

}

const myComponent = new MyComponent(
    document.querySelector("#props"),
    {
        exampleArr: [
            "example1",
            "example1",
            "example1",
        ],
        exampleProp: 2,
    }
)
```

## Usage
[See example](https://luke-zhang-04.github.io/DeStagnate/http://127.0.0.1:5501/docs/#props-h)
[See source code of example](https://github.com/Luke-zhang-04/DeStagnate/blob/master/docs/src/props.js)
