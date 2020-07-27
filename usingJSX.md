# Using JSX
## Wtf? JSX?
Yes, you can use JSX within your DeStagnated components as of 1.2.0. It's not perfect, and is missing a lot of features, but it gets the job done

## Notes
-   Code using JSX must be transpiled, hence, it cannot be written directly to the browser
-   You can use the CLI to transpile your JSX. See [https://github.com/Luke-zhang-04/DeStagnate/wiki/usingJSX#CLI](https://github.com/Luke-zhang-04/DeStagnate/wiki/usingJSX#CLI)

## JSX vs DeStagnate.createElement
We'll be using the counter example from [https://github.com/Luke-zhang-04/DeStagnate/tree/master/docs/src](https://github.com/Luke-zhang-04/DeStagnate/tree/master/docs/src)
### This is Destagnate without JSX
```js
/* eslint-disable multiline-comment-style, no-undef */
const DS = DeStagnate,
    {createElement} = DS

class Counter extends DS.default {

    constructor (parent) {
        super(parent)

        this.state = {
            count: 0,
        }
    }

    componentDidMount = () => {
        setInterval(() => {
            this.setState({count: this.state.count + 1})
        }, 1000)
    }

    render = () => <div>
        <p>Seconds:</p>
        <p>{this.state.count}</p>
    </div>

    render = () => createElement("div", {}, [
        createElement("p", {}, "Seconds:"),
        createElement("p", {}, this.state.count),
    ])

}

const counter = new Counter(document.querySelector("#counter"))

counter.mount() // Must call once
```
### This is Destagnate with JSX
```js
/* eslint-disable multiline-comment-style, no-undef */
const DS = DeStagnate

class Counter extends DS.default {

    constructor (parent) {
        super(parent)

        this.state = {
            count: 0,
        }
    }

    componentDidMount = () => {
        setInterval(() => {
            this.setState({count: this.state.count + 1})
        }, 1000)
    }

    render = () => <div>
        <p>Seconds:</p>
        <p>{this.state.count}</p>
    </div>

}

const counter = new Counter(document.querySelector("#counter"))

counter.mount() // Must call once
```

## TypeScript and TSX
TypeScript is a bit of a different story. Because of TypeScript's robust null and type checking, you may run into some problems. Here are some workarounds:
-   You'll want to make sure `jsx` is set to `JsxEmit.Preserve` (Defualt)
-   You'll have to use the `// @ts-ignore` comment every time you use JSX
-   The CLI does not read from tsconfig.json, as it can throw a lot of errors. Instead, you defined a custom set of rules for each config object you write. See (https://github.com/Luke-zhang-04/DeStagnate/wiki/usingJSX#Config-files)[https://github.com/Luke-zhang-04/DeStagnate/wiki/usingJSX#Config-files] for info on using config files.

### Example
### Here is an example for `counter.tsx`
```tsx
import DeStagnate from "."

class Counter extends DeStagnate<{}, {[key: string]: number}> {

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

    // @ts-ignore
    public render = (): HTMLElement => <div>
        <p>Seconds:</p>
        <p>{this.state.count}</p>
    </div>

}

const counter = new Counter(document.querySelector("#counter"))

counter.mount() // Must call once
```

### Here is my `destagnate.config.js` file
```js
const counterTs = {
        entry: "counter.tsx",
        output: "counter.js",
        mode: "production",
        typescript: {
            noImplicitAny: true,
        },
    }

module.exports = counterTs
```

### Here is the command I ran
```bash
npx destagnate destagnate.config.js
```

## CLI
Using the CLI is simple

You can get help with the following command
```bash
$ npx destagnate --help

Usage: destagnate [options]

Options:
  -o, --out <file>  output file stdout by default (default: "stdout")
  -p --production   production mode
  -V, --version     output the version number
  -h, --help        display help for command

Note that an input of config file is always required. Your command structure therefore should look like

        npx destagnate [input file or config file][options]]

```
Such that your command should look like
```bash
npx destagnate [input file] -o [output file] --production # Production or leave flag out for development

mpx destagnate [config file] # Config file from CWD
```

## Config files
Here is the definition of a config file
```ts
interface CLIConfig {
    [index: string]: string | ts.CompilerOptions | undefined,
    entry: string,
    output: string,
    mode: "development" | "production",
    typescript?: ts.CompilerOptions,
}
```
A config file needs to export either type `CLIConfig` or `CLIConfig[]`

To see an example config file, see [https://github.com/Luke-zhang-04/DeStagnate/tree/master/destagnate.config.js](https://github.com/Luke-zhang-04/DeStagnate/tree/master/destagnate.config.js)

## Usage
[See example](https://luke-zhang-04.github.io/DeStagnate/http://127.0.0.1:5501/docs/#counter-h)
[See source code of example](https://github.com/Luke-zhang-04/DeStagnate/blob/master/docs/src/counter.js)
