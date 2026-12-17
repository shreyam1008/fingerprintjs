# Extending FingerprintJS

You can exclude built-in entropy components and add custom entropy components,
for example, when a component is too unstable for your needs.
Use the built-in hash function to hash your custom list of components.

Moving a browser window between monitors can change `screenResolution` and `screenFrame`.
Even monitors with the same resolution can have different `screenFrame` values because of their positions on the desktop.
To ignore these differences, exclude both components when computing a custom identifier.
This can make different browsers harder to distinguish.

```js
// ...

const result = await fp.get()
const { screenResolution, screenFrame, ...components } = result.components
const customVisitorId = FingerprintJS.hashComponents(components)
```

This leaves `result.visitorId` unchanged. Other components can still cause `customVisitorId` to change.

An example of component addition:

```js
// ...

const result = await fp.get()

// New components will be added: `foo` and `bar`.
// You should implement the `getFooComponent` and `getBarComponent` functions by yourself,
// they can return any value.
const components = {
  ...result.components,
  foo: { value: await getFooComponent() },
  bar: { value: await getBarComponent() },
}

// Optionally, you can make a visitor identifier from your custom list of components
const visitorId = FingerprintJS.hashComponents(components)
```

An example of both component exclusion and addition:

```js
// ...

const result = await fp.get()

// The `languages` and `audio` components will be excluded
const { languages, audio, ...components } = result.components

// New components will be added: `foo` and `bar`
const extendedComponents = {
  ...components,
  foo: { value: await getFooComponent() },
  bar: { value: await getBarComponent() },
}

// Optionally, you can make a visitor identifier from your custom list of components
const visitorId = FingerprintJS.hashComponents(extendedComponents)
```

You can format your custom list of components into a human-friendly text:

```js
// ...

const debugOutput = document.querySelector('pre')
debugOutput.textContent = FingerprintJS.componentsToDebugString(components)
```

## Canvas stabilization

The [canvas entropy source](https://github.com/fingerprintjs/fingerprintjs/blob/master/src/sources/canvas.ts) consists of 2 images.
The first (with a geometry only) is more stable, the second (with a text) gives more entropy.
Agent uses both the images by default.
If you need more stability, you can exclude the text image.
Example:

```js
// ...

let { components } = await fp.get()

if ('value' in components.canvas) {
  components.canvas.value.text = ''
}

// Optionally, you can make a visitor identifier from your custom list of components
const visitorId = FingerprintJS.hashComponents(components)
```
