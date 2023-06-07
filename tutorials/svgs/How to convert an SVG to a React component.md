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

- The detector laser groups: `mct-laser` and `insb-laser` need to be provided the correct props for the `display` property:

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

- The source laser groups: `tungsten-laser` and `globar-laser` need to be provided the correct props for the `display` property:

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

- Some groups may have a hardcoded `display` property that needs to be removed if they need to me animated.
