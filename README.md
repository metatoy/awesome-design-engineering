# Awesome Design Engineering [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> The work between a design file and a shipped interface: turning design decisions into code, and keeping them true.

Design engineers design in code and build what they design. This list is about that bridge: how a decision made in a design tool reaches the product, and how you check that it survived.

**The test for an entry:** does it help move a design decision into code, or check that the decision survived?

**What this list is not.** It is not a catalog of design systems or component libraries, a directory of people and portfolios, an inspiration gallery, or a guide to creative coding. Good lists for those already exist, and they are linked at the end, under Related lists.

## Contents

- [The role and practice](#the-role-and-practice)
- [Design tokens and theming](#design-tokens-and-theming)
- [Figma to code](#figma-to-code)
- [Color](#color)
- [Typography](#typography)
- [Motion and interaction](#motion-and-interaction)
- [Prototyping](#prototyping)
- [Accessibility](#accessibility)
- [Visual quality](#visual-quality)
- [Component contracts](#component-contracts)
- [AI enablement](#ai-enablement)
- [Adoption tracking](#adoption-tracking)
- [Governance](#governance)
- [Monthly roundup](#monthly-roundup)
- [Related lists](#related-lists)

## The role and practice

What the job is and how teams run it.

- [Design Engineering at Vercel](https://vercel.com/blog/design-engineering-at-vercel) - How one team defines the role and runs it day to day.
- [Design Engineering Handbook](https://designbetter.com/books/design-engineering-handbook) - A free book on how design and engineering teams work together.
- [What is a design engineer?](https://egor.digital/blog/what-is-a-design-engineer/) - One Monet 100 frame traced from concept render to live site, showing what designing and building in one role looks like.

## Design tokens and theming

How color, type and spacing decisions travel from design to code.

- [Design Tokens Format](https://www.designtokens.org) - The W3C community group's standard file format for design tokens.
- [Style Dictionary](https://styledictionary.com) - Turn one set of tokens into code for every platform.
- [Tokens Studio](https://tokens.studio) - Manage design tokens in Figma and sync them to code.
- [Open Props](https://open-props.style) - Ready-made CSS custom properties, useful as a starting token set.

## Figma to code

Getting what is in the design file into the codebase.

- [Figma Dev Mode](https://www.figma.com/dev-mode/) - Inspect designs and read their values, variables and code.
- [Figma Plugin API](https://www.figma.com/plugin-docs/) - Build plugins that read and change Figma files.

## Color

Building color that holds up in code.

- [Radix Colors](https://www.radix-ui.com/colors) - Accessible color scales with light and dark variants.
- [OKLCH Color Picker](https://oklch.com) - Pick and convert colors in the OKLCH space.
- [Huetone](https://huetone.ardov.me) - Build accessible color palettes with predictable contrast.
- [Leonardo](https://leonardocolor.io) - Generate colors from target contrast ratios.

## Typography

Type as it is built, not as it is chosen.

- [Utopia](https://utopia.fyi) - Fluid type and space scales that grow with the viewport.
- [Wakamai Fondue](https://wakamaifondue.com) - See what a font file can do: features, variable axes and characters.

## Motion and interaction

Why an interface feels right, and the tools to build it.

- [Invisible Details of Interaction Design](https://rauno.me/craft/interaction-design) - Why some interfaces feel right, taken apart one gesture at a time.
- [animations.dev](https://animations.dev) - A paid course on web animation and the reasoning behind each choice.
- [Motion](https://motion.dev) - Animation library for React, JavaScript and Vue.
- [GSAP](https://gsap.com) - A long-standing, high-performance JavaScript animation platform.
- [Theatre.js](https://www.theatrejs.com) - Animate in the browser with a visual timeline editor.
- [Lottie](https://airbnb.io/lottie/) - Render After Effects animations natively on web and mobile.
- [View Transitions API](https://developer.mozilla.org/en-US/docs/Web/API/View_Transition_API) - Native animated transitions between page states.
- [prefers-reduced-motion](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion) - The media query for people who ask for less motion.

## Prototyping

Trying an interaction before building it for real.

- [Framer](https://www.framer.com) - Design and publish interactive sites.
- [Origami Studio](https://origami.design) - Build interactive, native-feeling prototypes.
- [ProtoPie](https://www.protopie.io) - High-fidelity prototypes with sensors and variables.

## Accessibility

Making interactions work for everyone.

- [ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/) - Patterns for accessible widgets, with their keyboard behavior.
- [Inclusive Components](https://inclusive-components.design) - How to build common components so everyone can use them.
- [axe DevTools](https://www.deque.com/axe/devtools/) - Automated accessibility checks in the browser.

## Visual quality

Checking that what shipped matches what was designed.

- [Storybook](https://storybook.js.org) - Build and review components in isolation.
- [Chromatic](https://www.chromatic.com) - Visual regression testing for Storybook.
- [Playwright](https://playwright.dev) - Browser testing, including screenshot comparisons.
- [Ladle](https://ladle.dev) - A fast, lightweight alternative to Storybook.

## Component contracts

Machine-readable descriptions of a component, shared by design and code.

- [Figma Code Connect](https://www.figma.com/code-connect-docs/) - Map Figma components to the code that implements them.
- [Component Story Format](https://storybook.js.org/docs/api/csf) - Describe a component's states as plain modules that tools can read.
- [Custom Elements Manifest](https://custom-elements-manifest.open-wc.org/) - A JSON description of a web component's API, generated from its source.
- [shadcn/ui registry](https://ui.shadcn.com/docs/registry) - A schema for publishing components so tools and agents can install them.

## AI enablement

Making a design system usable by coding agents.

- [llms.txt](https://llmstxt.org) - A proposed file that gives language models a short, readable index of your docs.
- [Cloudscape LLMs.txt files](https://cloudscape.design/gen-ai/ai-tools/llms-txt-files/) - A working example of a design system publishing its docs and component APIs for agents.
- [Model Context Protocol](https://modelcontextprotocol.io) - The open protocol for giving coding agents access to tools and context.
- [shadcn/ui MCP server](https://ui.shadcn.com/docs/mcp) - Lets agents browse and install components from a registry.
- [Agents, Meet the Figma Canvas](https://www.figma.com/blog/the-figma-canvas-is-now-open-to-agents/) - Figma on letting agents write to the canvas, guided by a team's own conventions.
- [How Coinbase Used Code Connect to Guide Agents](https://www.figma.com/blog/how-coinbase-used-code-connect-to-shrink-token-costs/) - A vendor-published test of whether component mappings make agents cheaper.

## Adoption tracking

Measuring whether the system is used in real code and real files.

- [Omlet](https://omlet.dev) - Component analytics that show which components are used where.
- [react-scanner](https://github.com/moroshko/react-scanner) - Extract component and prop usage from React code.
- [Figma library analytics](https://help.figma.com/hc/en-us/articles/360039238353) - See how often a library's components, styles and variables are used in design files.
- [Design System Adoption Tracker](https://engineering.brevo.com/how-to-track-design-system-adoption/) - How one team scans every repo and charts the results.

## Governance

How changes get proposed, decided, released and enforced.

- [GOV.UK Design System contribution criteria](https://design-system.service.gov.uk/community/contribution-criteria/) - A public example of the bar a new component has to clear.
- [Design System Governance](https://www.figma.com/resource-library/design-system-governance/) - Who approves changes, and what standards apply.
- [Where to Lint Design Tokens](https://www.alwaystwisted.com/articles/where-to-lint-design-tokens) - Where in the workflow to check tokens, and who owns each check.
- [Changesets](https://github.com/changesets/changesets) - Versioning and changelogs, so every change is recorded and released on purpose.

## Monthly roundup

Each month, a short list of the best new articles that fit the scope above. Every issue, and how to suggest an article, is in [the roundups folder](roundups/).

## Related lists

Subjects this list leaves to others.

- [Awesome Design Systems](https://github.com/alexpate/awesome-design-systems) - Design systems from companies around the world.
- [Awesome Design Systems (resources)](https://github.com/klaufel/awesome-design-systems) - Tools, articles and books about building a design system, including agent tooling.
- [DesEngs](https://desengs.com) - People, portfolios and jobs for design engineers.
- [Awesome Creative Coding](https://github.com/terkelg/awesome-creative-coding) - Generative art, shaders and creative coding.
- [Awesome Web Animation](https://github.com/sergey-pimenov/awesome-web-animation) - Animation libraries and examples.
- [Awesome Accessibility](https://github.com/brunopulis/awesome-a11y) - General web accessibility references.

## Contributing

Suggestions are welcome. Please read the [contribution guidelines](https://github.com/metatoy/awesome-design-engineering/blob/main/contributing.md) first; they explain the scope.
