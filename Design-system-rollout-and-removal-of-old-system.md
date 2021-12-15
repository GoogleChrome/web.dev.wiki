The [new design system](https://web.dev/design-system/)’s initial phase is all but complete, but it is not yet fully rolled out. The [old system](https://github.com/GoogleChrome/web.dev/blob/main/src/styles/) continues to exist too, so this document should be useful as a reference for what needs to change and what measures are in place to allow the two systems to co-exist. 

## New design system documentation 

The new system has plenty of documentation. The [homepage of this section](//web.dev/design-system) will be able to direct you to more specific documentation regarding tools, methodologies and frameworks. 

It also features an extensive pattern library and design tokens reference. 

## `w-` prefixed classes

The `w-` prefixed classes are an artefact from the old system. In **most cases they are not an issue** because the new system mostly ignores them.

There are a [few edge cases that have been accounted for](https://github.com/GoogleChrome/web.dev/blob/main/src/scss/next.scss#L753) because it reduced the overall risk of content rendering issues.

### Rules of thumb

- If you see a `w-` prefixed class in content, head over to [the handbook](https://web.dev/handbook/web-dev-components/) and see what its purpose is, what the new markup should be and change it
- If you see a `w-` prefixed class in a code file:
	1. Check to see if that file is being used by the old system 
	2. If it isn't check the [pattern library](https://web.dev/design-system/component/aside/) to find a newer alternative 
	3. If that exists, refactor the component's markup to match the pattern
	4. If not, you may need to add a new pattern which should be discussed with the team first

## Shortcodes and temporary design system detection system 

In order for shortcodes to render both in the old system context and the new design system context, we had to get creative with their render logic.

A [helper](https://github.com/GoogleChrome/web.dev/blob/main/src/lib/utils/is-design-system-context.js) was created to detect if the current page was in the design system and if so, the new markup is rendered. Every instance of this has the same comment line, which signifies that all code after that can be deleted:

```
/// DELETE THIS WHEN ROLLOUT COMPLETE
```

Each of these components features the same intro comment too:

```

/* NOTE: This component is in a transition period to support both new design system contexts
and the existing system. Once the new design system has been *fully* rolled out, this component
can be cleaned up with the following:

1. The isDesignSystemContext conditional can be removed and code in that block should run as normal
2. Everything from the '/// DELETE THIS WHEN ROLLOUT COMPLETE' comment *downwards* can be removed
*/
```

When all of these components have been cleaned up, the following can be safely removed: 

1. [Helper](https://github.com/GoogleChrome/web.dev/blob/main/src/lib/utils/is-design-system-context.js)
2. [Custom collection](https://github.com/GoogleChrome/web.dev/blob/main/.eleventy.js#L158)
3. Any references to `isDesignSystemContext`

## Temporary CSS patches 

In order to support two systems co-existing, we had to implement some CSS patches to stitch the two together. 

1. `_rollout.scss` [exists in the new design system](https://github.com/GoogleChrome/web.dev/blob/main/src/scss/_rollout.scss) and handles old elements that had styles embedded, such as web components 
2. `legacy-rollout` [exists in the old system](https://github.com/GoogleChrome/web.dev/blob/main/src/styles/legacy-rollout.scss) and provided a namespaced area for old content in the new system. **Once all article posts are using the new system, this can be removed.**

## `-next` suffixed Nunjucks files 

There are templates such as `home-next.njk` that are designed to usher the new design system in. They are the older equivalents of their non-suffixed siblings, so in the case of `home-next.njk`: `home.njk` is the old equivalent. 

Once everything is rolled out, the `-next` suffix needs removing from these files and **the old equivalents need deleting**.

## `next.scss` to be name-changed 

The only reason `next.scss` is named as it is, is because `main.scss` is the old system. Once this has been removed, `next.scss` should be renamed to `main.scss`

## Web components 

Web components, ongoing, should **never have specific stylsheets**. Instead, a partial in `src/scss/web-components` should be created. Web components that still pull in their own stylesheet should be refactored accordingly.

## Closing remarks 

There will be teething issues as the last parts of the old system are removed because web.dev is a _massive website_. Make sure when issues occur that you lean as much into the design system as you can. There is a lot of existing stuff that can be used now.