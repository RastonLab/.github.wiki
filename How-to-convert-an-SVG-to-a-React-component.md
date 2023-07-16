# How to convert an SVG to a React component

The library we will be using is called [`SVGR`](https://github.com/gregberge/svgr). Currently the only SVG that we need to convert to a React component (`.jsx` file) is the [FTIR's Instrument Window](https://github.com/RastonLab/Virtual-Instrument-Diagrams/tree/main/ftir#instrument-window).

To complete this task, we will use a custom `npm` script that targets `instrument-window.svg`. The script uses `SVGR`, which also optimizes the SVG using [`SVGO`](https://github.com/svg/svgo). The `SVGO` configuration is stored in `svgo.config.js`:

```js
// svgo.config.js
module.exports = {
  multipass: true, // boolean. false by default

  js2svg: {
    indent: 2, // string with spaces or number of spaces. 4 by default
    pretty: true, // boolean, false by default
  },

  plugins: [
    {
      name: "preset-default",
      params: {
        overrides: {
          cleanupIds: false, // keeps group IDs
          removeHiddenElems: false, // keeps hidden elements
          removeViewBox: false, // keeps viewBox
        },
      },
    },
    "removeDimensions", // removes width/height from <svg>
  ],
};
```

`instrument-window.svg` should be placed in `src/components/svgs/` before running `npm run svgr` in the terminal.

---

The `npm` command is:

```json
"svgr": "npx @svgr/cli src/components/svgs/instrument-window.svg > src/components/svgs/InstrumentSVG.jsx --svgo-config svgo.config.js ; scripts/svg_props.sh ; rm src/components/svgs/instrument-window.svg"
```

The three combined commands are:

- `npx @svgr/cli src/components/svgs/instrument-window.svg > src/components/svgs/InstrumentSVG.jsx --svgo-config svgo.config.js`
  - This command takes `instrument-window.svg` and performs `SVGO` and `SVGR` operations at the same time. The output is placed in `InstrumentSVG.jsx`.
    - You may need to run `npx @svgr/cli` in the terminal first to install the application

- `scripts/svg_props.sh`
  - This find-and-replace script works to replace hardecoded SVG values with the proper variables used to add interactivity based on user-selected parameters.

- `rm src/components/svgs/instrument-window.svg`
  - This command removed the `instrument-window.svg` file from the `src/components/svgs/` directory.

---

If an error occurs with the script, you can:

- Use the [`SVGR Playground`](https://github.com/jakearchibald/svgomg) to manually optimize and convert the SVG to a `.jsx` file. The following must be done:

  1. Set the SVGO config to the following:

    ```json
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

  2. Copy the raw SVG or drag an SVG file into the `SVG INPUT`.

  3. Copy the `JSX OUTPUT` and place it in a file called `InstrumentSVG.jsx` in the `src/components/svgs/` directory

  4. Run the `svg_props.sh` script in the `scripts/` directory to properly convert the placeholder text into variables.

  5. If needed, remove the `width` and `height` from the SVG, but leave the `viewBox`

---

Locations in the SVG that need manual entry of props for interactivity with user parameters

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

- The detector and detector laser groups:

  - `flat-rotatable-mirror-insb` and `beam-insb`
    ```
    style={{
        display: props.detector.insb,
    }}
    ```

  - `flat-rotatable-mirror-mct` and `beam-mct`
    ```
    style={{
        display: props.detector.mct,
    }}
    ```

- The source and source laser groups:

  - `flat-rotatable-mirror-globar` and `beam-globar`
    ```
    style={{
        display: props.source.globar,
    }}
    ```

  - `flat-rotatable-mirror-tungsten` and `beam-tungsten`
    ```
    style={{
        display: props.source.tungsten,
    }}
    ```

- The window groups:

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

- The readout text values:

  - `props.opd`
  - `props.scan`
  - `props.range`
  - `props.resolution`

- The lecture bottle text value:

  - `props.molecule`