# Extensions

List of available extensions:
- `useDraggable()`
- `usePanel()`
- `useOnCircuitChange()`

## `useDraggable()`

Enable drag and drop

![useDraggable](https://user-images.githubusercontent.com/37777232/183132486-c6d731fd-02d8-4b19-b6c8-6a6fcd278939.gif)

```js
qviz.create(sampleCircuit)
    .useDraggble()
    .draw(sampleDiv)
```

## `usePanel(options?)`

Enable add and edit panel

![usePanel](https://user-images.githubusercontent.com/37777232/183132981-178b64ca-b5d9-4f37-951c-fcf636dabee4.gif)

**Params**
- options `PanelOptions` - user-provided options (optional)

```js
qviz.create(sampleCircuit)
    .useDraggable()
    .usePanel() /* without options */
    .draw(sampleDiv)
```

```js
const customGateDictionary = {/* ... */}
qviz.create(sampleCircuit)
    .useDraggable()
    .usePanel({gateDictionary: customGateDictionary}) /* pass in gateDictionary will extend available gates in Add Panel */
    .draw(sampleDiv)
```

## `useOnCircuitChange(callback)`

Trigger callback function when circuit changes

![useOnCircuitChange](https://user-images.githubusercontent.com/37777232/183134401-8e91abb8-659a-4510-95fa-c73b4f326134.gif)


**Params**
- callback `(circuit) => void` - user-provided callback to trigger when circuit changes

```js
const callback = (circuit) => {
    console.log(circuit);
    /* ... */
}

qviz.create(sampleCircuit)
    .useDraggable()
    .useOnCircuitChange(callback)
    .draw(sampleDiv)
```