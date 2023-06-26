# How to convert an SVG to a React component

The library we will be using is called [`SVGR`](https://github.com/gregberge/svgr). Currently the only SVG that we need to convert to a React component (`.jsx` file) is the [FTIR's Instrument Window](https://github.com/RastonLab/Virtual-Instrument-Diagrams/tree/main/ftir#instrument-window).

To complete this task, we will use the [SVGR Playground](https://react-svgr.com/playground/). On the left, you insert the SVG code and on the right the JSX code is generated. By default, this works. However, the default `SVGO` settings remove IDs. The `SVGO` config can be updated to not clean up IDs:

```
{
  "plugins": [
    {
      "name": "preset-default",
      "params": {
        "overrides": {
          "removeTitle": false,
          "cleanupIds": false,
          "removeDimensions": true,
          "removeViewBox": false
        }
      }
    }
  ]
}
```

## Possible manual edits

- The SVGO config above is setup to remove `height` and `width` parameters but they may be present.

- The beamsplitter groups: `beamsplitter-caf2` and `beamsplitter-znse` need to be provided the correct props for the `display` property:

  ```
  style={{
      display: props.beamsplitter.caf2,
  }}
  ```

  ```
  style={{
      display: props.beamsplitter.znse,
  }}
  ```

- The detector laser groups: `mct-beam` and `insb-beam` need to be provided the correct props for the `display` property:

  ```
  style={{
      display: props.detector.insb,
  }}
  ```

  ```
  style={{
      display: props.detector.mct,
  }}
  ```

- The detector mirror groups: `flat-rotatable-mirror-insb` and `flat-rotatable-mirror-mct` need to be provided the correct props for the `display` property:

  ```
  style={{
      display: props.detector.insbMirror,
  }}
  ```

  ```
  style={{
      display: props.detector.mctMirror,
  }}
  ```

- The source laser groups: `tungsten-beam` and `globar-beam` need to be provided the correct props for the `display` property:

  ```
  style={{
      display: props.source.globar,
  }}
  ```

  ```
  style={{
      display: props.source.tungsten,
  }}
  ```

- The source laser groups: `flat-rotatable-mirror-globar` and `flat-rotatable-mirror-tungsten` need to be provided the correct props for the `display` property:

  ```
  style={{
      display: props.source.globarMirror,
  }}
  ```

  ```
  style={{
      display: props.source.tungstenMirror,
  }}
  ```

- The window IDs: ``, ``, ``, and `` need to be provided the correct props for the `display` property:

  ```
  style={{
      display: props.window.caf2,
  }}
  ```

  ```
  style={{
      display: props.window.znse,
  }}
  ```

- Some groups may have a hardcoded `display` property that needs to be removed if they need to me animated.
