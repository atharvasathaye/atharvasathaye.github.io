# atharvasathaye.github.io

Source for my portfolio site, [atharvasathaye.github.io](https://atharvasathaye.github.io). It is a Jekyll site on GitHub Pages, built from a portfolio theme.

## Running it locally

1. Clone or download the repository.
2. Ensure Ruby and Bundler are installed on the local environment.
3. Install required Ruby gems:
   ```bash
   bundle install
   ```
4. Run the local Jekyll development server:
   ```bash
   bundle exec jekyll serve
   ```
   To enable live reloading during development:
   ```bash
   bundle exec jekyll serve -l
   ```

## Where things live

- `_config.yml`: Global site configuration including title, metadata, base URL, and build exclusions.
- `index.html`: the single-page home: projects, skills, experience and contact.
- `pages/about.md`: experience, education and tools.
- `_data/social-media.yml`: icons for the social links in the footer.
- `_projects/`: Markdown documents defining individual project pages and embedded interactive visualizations.
- `pages/projects.html`: Integration page mapping both local site pages and external GitHub repository links.
- `assets/json/` & `assets/pngs/`: Storage locations for Vega-Lite JSON chart schemas and static image assets.

## Charts

- **Vega-Lite Integration**: Custom Jekyll plugins and client-side scripts located in `_plugins/` and `assets/js/` enable rendering of dynamic Vega-Lite chart schemas using HTML custom elements (`<vegachart>`).
- **Jekyll Structure**: Built on portfolio layout patterns using modular Jekyll layouts (`_layouts/`) and include templates (`_includes/`).

## Author
Atharva Sathaye
