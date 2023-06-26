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

- The beamsplitter groups:

  - `beamsplitter-caf2`
    ```
    style={{
        display: props.beamsplitter.caf2,
    }}
    ```

  - `beamsplitter-znse`
    ```
    style={{
        display: props.beamsplitter.znse,
    }}
    ```

- The detector laser groups:

  - `beam-insb`
    ```
    style={{
        display: props.detector.insb,
    }}
    ```

  - `beam-mct`
    ```
    style={{
        display: props.detector.mct,
    }}
    ```

- The detector mirror groups:

  - `flat-rotatable-mirror-insb`
    ```
    style={{
        display: props.detector.insbMirror,
    }}
    ```

  - `flat-rotatable-mirror-mct`
    ```
    style={{
        display: props.detector.mctMirror,
    }}
    ```

- The source laser groups:

  - `beam-globar`
    ```
    style={{
        display: props.source.globar,
    }}
    ```

  - `beam-tungsten`
    ```
    style={{
        display: props.source.tungsten,
    }}
    ```

- The source laser groups:

  - `flat-rotatable-mirror-globar`
    ```
    style={{
        display: props.source.globarMirror,
    }}
    ```

  - `flat-rotatable-mirror-tungsten`
    ```
    style={{
        display: props.source.tungstenMirror,
    }}
    ```

- The window IDs:

  - `sample-compartment-caf2`
    ```
    style={{
        display: props.window.caf2,
    }}
    ```

  - `sample-compartment-znse`
    ```
    style={{
        display: props.window.znse,
    }}
    ```

- Some groups may have a hardcoded `display` property that needs to be removed if they need to me animated.
