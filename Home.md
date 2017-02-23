Zebra is a CSS grid system based on the [BEM][bem] methodology, that can be customized through the modification of built in SASS variables. Zebra provides a varying number of CSS classes (depending on what [settings][settings] you choose) that allow you to quickly add rows and columns to your project.

Base columns follow a slightly simplified version of the BEM methodology, combining the properties of `.col` (a block) with it's size `--XofX` or `--auto` (modifiers). This keeps your DOM cleaner, as classes have been combined when possible.

```css
<div class="col--3of12">Zebra's simplified column classes</div>
<div class="col col--9of12">Typical BEM usage</div>
```

## Key Information
### Font Size
Zebra utilizes the `font-size: 0;` [fix][font size fix] to remove whitespace between `inline-block` elements. This means that any elements within a `.row` will have no font size, unless you have declared your typography styles independently of the browser defaults.

### Structure
Structurally, columns should always be placed directly within rows, as this means that the `font-size: 0;` [fix][font size fix] will always be applied.

[bem]: http://getbem.com/introduction
[font size fix]: https://css-tricks.com/fighting-the-space-between-inline-block-elements/#article-header-id-3
[settings]: https://github.com/swillis93/zebra-scss/wiki/Settings