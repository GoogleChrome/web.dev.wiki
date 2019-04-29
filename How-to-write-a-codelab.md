## Overview

A codelab is a step-by-step coding exercise, paired with an embedded Glitch editor ([example](https://web.dev/codelab-remove-unused-code)). Currently all codelabs are associated with a post and must live inside of a learning path directory, like `src/site/content/en/fast`.

## Create a new codelab

There is a template codelab you can use as a starter in src/site/_drafts. Copy this _template-codelab directory over to `src/site/content/en/<YOUR_LEARNING_PATH>` and rename it. The name you give the directory will also become the URL for your codelab.

Codelabs always start with the `codelab-*` prefix. Example:

```
secure/
├── codelab-same-origin-fetch/
│   └── index.md
```

Add the name of your Glitch to the codelab's `glitch` YAML field.
Finally, add the slug for the referring post to your codelab's `related_post` field. This is a requirement for breadcrumbs to work.

Use the `npm run dev` command to preview the codelab.

## Authoring guidelines

### Instructions

- When you mention a Glitch panel or button, put its name in bold. Use a markdown unordered list when instructing the user to perform a single action. Use a markdown ordered lists when instructing the user to perform a series of actions.

Example:
```markdown
# A single action.
- To preview the site, mouse over the editor, press the **App** button, then the
  **Show** button.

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
