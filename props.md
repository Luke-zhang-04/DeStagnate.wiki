# Props
You can pass in props to your component so they can be accessed later
See [this example](https://github.com/Luke-zhang-04/DeStagnate/blob/master/docs/examples/props.js) for help on using props
```ts
import DeStagnate, {createElement} from "destagnate"

class MyComponent extends DeStagnate {
    
    render = () => createElement("div")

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
