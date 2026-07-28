Reference source data - not read at runtime by `resume_parser.py`.

- `schema.json` matches the `SCHEMA` constant embedded in `resume_parser.py`.
- `countries_it_hubs.json` is the source the `KNOWN_PLACES` gazetteer tuple
  in `resume_parser.py` was generated from.

`resume_parser.py` is a single self-contained file by design (for simple
distribution and PyInstaller packaging), so these are kept here only so a
future update to the schema or the location gazetteer has a clear source to
regenerate from, instead of hand-editing the embedded Python literals.
