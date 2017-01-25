These settings variables are all stored within `_zebra-settings.scss` and can be modified for your project.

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