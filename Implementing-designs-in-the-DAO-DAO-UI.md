## Colors

In our designs colors have names, you can find them when viewing the css Figma suggests. For example, the color in the css below corresponds to the tailwind color `background-interactive-hover`.

```css
/* Background/Interactive/Hover */
background: rgba(243, 246, 248, 0.1);
```

We opt not to use [theme customization](https://tailwindcss.com/docs/theme#customizing-the-default-theme) in tailwind, so to actually set a div's background color, you'd need to do `<div className="bg-background-interactive-hover"></div>`. This is a little long winded, but matches the reality of designs better where often things like background colors will get used for outlines and borders.

### Adding new colors

All of our colors are stored in css variables in the [`packages/ui/styles/index.css`](https://github.com/DA0-DA0/dao-dao-ui/blob/development/packages/ui/styles/index.css) file. They are then imported into tailwind in `packages/ui/tailwind.config.js`. If you find yourself in need of a color that does not exist please consider using this system if it isn't a one-off color.

## Fonts

In our designs fonts also have names. For example a font may be named `Text Primary`. These fonts correspond to font classes we have written in `packages/ui/styles/index.css`, in this case `primary-text`. We use the `primary-text` class instead of `text-primary` to avoid conflicting with tailwind class names.

## Development

We have storybook set up in `packages/ui` for developing components. To start storybook, move to the ui package directory and run `yarn storybook`.

To add a new component, create a new file in `components` with a component inside. Write your component so it returns something non-null, for example `<div></div>` (this is needed so that the generator script can see that the component returns a `ReactNode` and, thus, is a component), then run `yarn storybook:generate` to have a new story file generated in `packages/ui/stories`. The generator may leave some `TODO` comments for you if some of the defaults need to be specified to be valid.