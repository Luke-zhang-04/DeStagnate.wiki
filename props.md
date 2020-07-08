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
