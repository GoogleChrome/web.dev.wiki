## Overview

A codelab is a step-by-step coding exercise, paired with an embedded Glitch editor ([example](https://web.dev/fast/use-imagemin-to-compress-images/codelab-imagemin-webpack)).

To create a codelab, add a markdown file to a content subdirectory and name it anything other than `index.md`.

```
/content/fast/avoid-invisible-text/codelab-avoid-invisible-text.md
# Produces the URL: https://web.dev/fast/avoid-invisible-text/codelab-avoid-invisible-text
```

## Authoring guidelines

### Instructions

- When you first mention a Glitch panel or button, put its name in bold, followed by a screenshot. You can use `<web-screenshot>` ([preview](https://glitch.com/edit/#!/web-screenshot)) to add the screenshot.

Example:
```markdown
- Click the **Remix This** button to make the project editable.

<web-screenshot type="remix"></web-screenshot> # Remember to close the element!

- Click the **Status** button.

<web-screenshot type="status"></web-screenshot>

- Click the **Console** button.

<web-screenshot type="console"></web-screenshot>
```

- Most codelabs should start with an instruction for the user to Click the **Remix This** button, followed by `<web-screenshot type="remix"></web-screenshot>`

- Not everyone knows how to open the DevTools, so it can be helpful to give an instruction:

```markdown
Open DevTools by pressing `CMD + OPTION + i` / `CTRL + SHIFT + i`.
```
