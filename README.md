# AI-ready-resources

The EMBL-EBI AI-readiness assessment criteria as machine-readable JSON-LD, plus a static
website for browsing them.

## Build

Requires Python 3 and Zensical (`pip install zensical`).

```sh
# python3 src/build_jsonld.py   # data/*.txt to JSON-LD (criteria/, principles/, assessment-objects/, schemas/)
# python3 src/build_site.py     # JSON-LD to website/ Markdown pages

# Download the repo
git clone https://github.com/npechl/ai-ready-resources.git

# local preview at http://localhost:8000
zensical serve                

# static site in site/ (deploy that folder, e.g. to GitHub Pages)
zensical build                
```

The JSON-LD identifiers use a placeholder namespace (`https://example.org/embl-ebi/ai-readiness/`);
change `BASE` in `src/build_jsonld.py` once a persistent one exists.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).
