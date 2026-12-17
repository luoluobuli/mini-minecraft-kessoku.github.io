# Kessoku Mini Minecraft documentation

Documentation site for the Kessoku Mini Minecraft game engine.

## Implementation Instructions (Windows)
### Preview the site locally
#### Prerequisites

1. Install Ruby from [RubyInstaller](https://rubyinstaller.org/downloads/). Select the option to add Ruby to `PATH`.
2. Confirm Ruby and RubyGems are available:

   ```powershell
   ruby --version
   gem --version
   ```
3. Install Jekyll and this site's configured theme and plugin:

   ```powershell
   gem install jekyll minima jekyll-feed
   ```

#### Run

1. Start the local Jekyll server:

   ```powershell
   jekyll serve --livereload
   ```

2. Open [http://localhost:4000](http://localhost:4000) in a browser. 

   Pages with Mermaid charts load the Mermaid renderer from jsDelivr, so the browser needs internet access for those charts to appear. If the page loads but the chart does not, refresh after confirming the browser can reach `cdn.jsdelivr.net`.

### Add a new feature page

1. From the repository root, create a Markdown file named for the feature, for example `feature-water.md`.
2. Add Jekyll front matter at the top of the file. Set a page title and a URL permalink with a leading and trailing slash:

   ```yaml
   ---
   layout: default
   title: Water Simulation
   permalink: /water-simulation/
   ---
   ```

3. Add the page content below the closing `---` using Markdown.

4. Add a navigation link in `_includes/header.html` so visitors can find the page. Add it inside the `<div class="submenu">` within the `Features` navigation group. Use the permalink as the link destination and the page title as its label. For example:

   ```html
   <a class="page-link{% if page.url contains '/water-simulation' %} active{% endif %}" href="{{ '/water-simulation/' | relative_url }}">Water Simulation</a>
   ```
