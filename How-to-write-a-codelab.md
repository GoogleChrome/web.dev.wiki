## Overview

A codelab is a step-by-step coding exercise, paired with an embedded Glitch editor ([example](https://web.dev/codelab-remove-unused-code)).

## Create a new codelab

There is a template codelab you can use as a starter in src/site/_drafts. Copy this _template-codelab directory over to src/site/content/<YOUR_LEARNING_PATH> and rename it. The name you give the directory will also become the URL for your post.

Codelabs always start with the `codelab-*` prefix. Example:

```
secure/
├── codelab-same-origin-fetch/
│   └── codelab-same-origin-fetch.md
```

Use the npm run dev command to preview the codelab. There are a number of components that the template post shows off. Use these as much as possible to stylize your post and give it some visual punch. Avoid walls of text :)

```
/content/fast/avoid-invisible-text/codelab-avoid-invisible-text.md
# Produces the URL: https://web.dev/fast/avoid-invisible-text/codelab-avoid-invisible-text
```

## Authoring guidelines

### Instructions

- When you mention a Glitch panel or button, put its name in bold. Use a markdown unordered list when instructing the user to perform a single action. Use a markdown ordered lists when instructing the user to perform a series of actions.

Example:
```markdown
# A single action.
- Click the **Show Live** button to see your work!

# A series of actions.
1. Click the **Remix To Edit** button to make the project editable.
1. Click the **Tools** button.
1. Click the **Console** button.
```

- Most codelabs should start with an instruction for the user to Click the **Remix To Edit** button.
- Not everyone knows how to open the DevTools, so it can be helpful to give an instruction:

```markdown
Open DevTools by pressing `CMD + OPTION + i` / `CTRL + SHIFT + i`.
```

## Working with npm

Because dependencies can get out of date and break the codelab, always add your dependencies to a `package.json` file, instead of asking the user to open the console and run `npm install <name-of-dependency>`.

You can also ask the user to add a dependency to the `package.json` file themselves if you want to explicitly call it out. Any time the `package.json` file is edited, Glitch will automatically run `npm` again.

## Working with Glitch

See the guide on [[Working with Glitch]].
