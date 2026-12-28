# DevIndex UI

By Devs, For Devs. HTML, CSS and JavaScript component library.

Documentation: https://docs.devindex.org

Include ui.css and ui.js in your project. Version 0.1.0; browser and accessibility testing pending.


## Documentation website

The documentation shell uses the original Ricko UI documentation stylesheet and Button component from https://github.com/rickosde/ricko-ui (vendored locally under `vendor/ricko-ui/`, MIT license included). `docs.css` adds DevIndex brand tokens; `docs.js` provides DevIndex-specific navigation, search and isolated previews. The downloadable `ui.css` and `ui.js` remain the separate DevIndex UI product. No external runtime dependencies or build step are needed.

## Documentation features

Global search (Ctrl/Cmd+K or /) indexes guides, section deep links, component names, aliases and HTML keywords, with typo tolerance and local recent searches. Component catalog filters, saved components and recent pages are stored locally. Preview tabs show the original HTML, full library CSS/JS and a self-contained HTML page; examples can be copied or downloaded. Viewport controls and preview theme settings are separate from the downloadable product. No tracking or external runtime dependencies are introduced.

## Integrations

The new Integrations category includes a GitHub Pages workflow generator, an optional public repository check and a Discord invite/widget HTML generator. These browser tools do not request credentials or automatically modify external accounts. Install the generated GitHub Actions workflow and enable Pages to deploy future pushes; enable the Discord server widget to use widget output.
