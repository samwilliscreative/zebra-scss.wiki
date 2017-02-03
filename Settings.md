Zebra comes with a number of `SASS variables` which can be modified to control the output `CSS`. To take advantage of these customization options, you must include the `/src/sass/_zebra-settings.scss` and `/src/sass/_zebra.scss` files in a `SASS` environment, where you can then compile the modified files into `CSS`.

These settings variables are all stored within `/src/sass/_zebra-settings.scss`.

| Setting         | Type    | Default        | Description |
|-----------------|---------|----------------|-------------|
| $site-width     | string  | 1400px         | The max width of your site, used in the `row--contained` class. |
| $columns        | list    | 1, 2, 3, 4, 12 | Each value represents the number of columns that a row can be split into. |
| $enable-offset  | boolean | true           | Enable the generation of column offset classes. |
| $enable-push    | boolean | false          | Enable the generation of column push classes. |
| $enable-pull    | boolean | false          | Enable the generation of column pull classes. |
| $enable-padding | boolean | false          | Enable the generation of padding classes. |
| $enable-margin  | boolean | false          | Enable the generation of margin classes. |
| $spacings       | list    | 10, 25         | Each value here is used for the padding and margin classes, if enabled. |