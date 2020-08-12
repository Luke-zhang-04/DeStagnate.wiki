# Events
Components and their elements can have event listeners attached to them

## Elements
Elements can have any hypothetical event attached to them. For a full list of events, see the [MDN docs](https://developer.mozilla.org/en-US/docs/Web/Events).

Events are bound with props. For an example.
```js
createElement(
    "button", 
    {
        onClick: () => alert("Clicked!")
    },
    "Click Me!",
)
```
Will trigger an alert on click.

Events should all be prefixed with the "on" string. For an example, `mouseenter` becomes `onMouseEnter`.

## DeStagnate Components
Binding event listeners to deStagnate components is a bit different.

Keep in mind that binding listeners to deStagnate components will bind the whole parent. If your parent is larger than the rest of your component, listeners can be triggered from the area around the visible component.

Event listeners are bound by adding a class member to a component class, with the same name pattern as element listeners.

```js
import DeStagnate from "destagnate"

class EventListener extends DeStagnate {

    onClick = () => console.log("CLICKED")

    render = () => this.createElement("div", {}, "Click me!")

}
```

Full list of component event listeners:
- onFocus: "focus"
- onBlur: "blur"
- onFocusIn: "focusin"
- onFocusOut: "focusout"

- onAnimationStart: "animationstart"
- onAnimationCancel: "Aaimationcancel"
- onAnimationEnd: "animationend"
- onAnimationIteration: "animationiteration"

- onTransitionStart: "transitionstart"
- onTransitionCancel: "transitioncancel"
- onTransitionEnd: "transitionend"
- onTransitionRun: "transitionrun"

- onAuxClick: "auxclick"
- onClick: "click"
- onDblClick: "dblclick"
- onMouseDown: "mousedown"
- onMouseEnter: "mouseenter"
- onMouseLeave: "mouseleave"
- onMouseMove: "mousemove"
- onMouseOver: "mouseover"
- onMouseOut: "mouseout"
- onMouseUp: "mouseup"

## Usage
[See example](https://luke-zhang-04.github.io/DeStagnate/eventListener.html)
[See source code of example](https://github.com/Luke-zhang-04/DeStagnate/blob/master/docs/src/eventListener.js)
