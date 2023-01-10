# Updating a React Applications' Dependencies

Over time,dependencies are updated with new features, increased stability, and security updates. To check which dependencies are outdated, run the following command:

```
npm outdated
```

A result with outdated dependencies will look like:

```
Package           Current   Wanted   Latest  Location                       Depended by
@emotion/react    11.10.4  11.10.5  11.10.5  node_modules/@emotion/react    Virtual-FTIR-Spectrometer
@emotion/styled   11.10.4  11.10.5  11.10.5  node_modules/@emotion/styled   Virtual-FTIR-Spectrometer
@mui/material      5.10.7   5.11.1   5.11.1  node_modules/@mui/material     Virtual-FTIR-Spectrometer
@sentry/react      7.14.0   7.28.0   7.28.0  node_modules/@sentry/react     Virtual-FTIR-Spectrometer
@sentry/tracing    7.14.0   7.28.0   7.28.0  node_modules/@sentry/tracing   Virtual-FTIR-Spectrometer
react-redux         8.0.4    8.0.5    8.0.5  node_modules/react-redux       Virtual-FTIR-Spectrometer
react-router-dom    6.4.1    6.5.0    6.5.0  node_modules/react-router-dom  Virtual-FTIR-Spectrometer
react-to-print     2.14.7  2.14.10  2.14.10  node_modules/react-to-print    Virtual-FTIR-Spectrometer
redux-thunk         2.4.1    2.4.2    2.4.2  node_modules/redux-thunk       Virtual-FTIR-Spectrometer
```

If nothing needs to be updated, the command will return nothing. To update these dependencies, run the following command:

```
npx npm-check-updates -u
```

This command will update the `package.json` file with the latest version. A result that successfully updates `package.json` will look like:

```
[====================] 16/16 100%

 @emotion/react    ^11.10.4  →  ^11.10.5
 @emotion/styled   ^11.10.4  →  ^11.10.5
 @mui/material      ^5.10.7  →   ^5.11.1
 @sentry/react      ^7.14.0  →   ^7.28.0
 @sentry/tracing    ^7.14.0  →   ^7.28.0
 react-redux         ^8.0.4  →    ^8.0.5
 react-router-dom    ^6.4.1  →    ^6.5.0
 react-to-print     ^2.14.7  →  ^2.14.10
 redux-thunk         ^2.4.1  →    ^2.4.2

Run npm install to install new versions.
```

After updating `package.json`, run the following command to install the new versions:

```
npm install
```
