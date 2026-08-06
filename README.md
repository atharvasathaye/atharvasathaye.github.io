# Online Curriculum Vitae and Portfolio

This repository hosts a Jekyll-based personal website and portfolio for showcasing interactive data visualizations, analytics projects, and technical publications.

## Repository Setup and Usage

### Dependencies and Local Execution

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

## Configuration Overview

- `_config.yml`: Global site configuration including title, metadata, base URL, and build exclusions.
- `pages/about.md`: Introduction content and primary background details.
- `_data/`: Data definitions for skill sets (`programming-skills.yml`, `other-skills.yml`) and timeline events (`timeline.yml`).
- `_projects/`: Markdown documents defining individual project pages and embedded interactive visualizations.
- `pages/projects.html`: Integration page mapping both local site pages and external GitHub repository links.
- `python_notebooks/`: Repository directory for standalone Jupyter notebooks and exploratory analysis code.
- `assets/json/` & `assets/pngs/`: Storage locations for Vega-Lite JSON chart schemas and static image assets.

## Integration Details

- **Vega-Lite Integration**: Custom Jekyll plugins and client-side scripts located in `_plugins/` and `assets/js/` enable rendering of dynamic Vega-Lite chart schemas using HTML custom elements (`<vegachart>`).
- **Jekyll Structure**: Built on portfolio layout patterns using modular Jekyll layouts (`_layouts/`) and include templates (`_includes/`).

## Author
Atharva Sathaye
