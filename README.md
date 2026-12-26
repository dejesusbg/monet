<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="design/wordmark-dark.svg">
    <img src="design/wordmark.svg" width="349" alt="monet">
  </picture>
</h1>

<p align="center"><b>Pick one colour, and get a whole palette.</b><br>For CSS and Tailwind, in the style of Material Design 3.</p>

<p align="center">
  <img src="design/demo.svg" width="480" alt="Five rows of eleven tones, from white to almost black, all made from one purple.">
</p>


Monet makes the colours of your website from a single one. You get 5 families of 11 tones that go well together, and a dark mode.

## What you can do

- Give it any colour: `#6750A4`, `tomato`, `rgb(103, 80, 164)`.
- Add a second colour, if your brand has two.
- Use the result as CSS variables, or as Tailwind colours.
- Switch between light and dark. It remembers what the person chose.

## Get Monet

You need a project with a bundler, like webpack or esbuild.

It isn't published on npm, so this installs it straight from GitHub:

```sh
npm install dejesusbg/monet
```

## How to use it

**With CSS.** Set your colour once, and use the variables anywhere:

```js
import Theme from "monet-css";

Theme.set("#6750A4");
```

```css
.card {
  background: var(--primary-90);
  color: var(--primary-10);
}
```

**With Tailwind 3.** Ask for the colours in your `tailwind.config.js`:

```js
import Theme from "monet-css";

const colors = Theme.set("#6750A4", null, "tailwind");

module.exports = {
  content: ["./src/**/*.{js,jsx,ts,tsx}"],
  theme: { extend: { colors } },
};
```

Then write `bg-primary-200` or `text-neutral-900`, as always.

**For dark mode,** call `Theme.toggle()`. It puts `light` or `dark` as the class of `body`.

## The colours

- The families are `primary`, `secondary`, `tertiary`, `neutral` and `neutral-variant`.
- In CSS, tones go from 100 (white) to 10 (almost black): 100, 99, 95, 90, 80, 60, 50, 40, 30, 20 and 10.
- In Tailwind they use its own numbers, from 50 (white) to 950 (almost black).
- In CSS, the neutral families also have tones for raised surfaces, like `--neutral-99-e1` to `--neutral-99-e5`.

## Questions

**Why can't I find it on npm?** It isn't there. `npm install dejesusbg/monet` downloads this repository, and `npm install monet-css` won't work.

**Then why is it `monet-css` in the import?** That's the name written in its `package.json`, and it's the one your code uses.

**Why does it fail when I run it with plain Node?** It needs a bundler. Tailwind 3 already includes what it needs to read your config.

**Does `Theme.set` change my classes?** Yes. In CSS mode it replaces the classes of `body` with `light` or `dark`, so put your own classes somewhere else.

**Does it have types?** Yes, for TypeScript.

## Want to help?

[Open an issue](https://github.com/dejesusbg/monet/issues) if a colour looks wrong. To see Monet in use, look at [aura](https://github.com/dejesusbg/aura).

[MIT license](LICENSE)
