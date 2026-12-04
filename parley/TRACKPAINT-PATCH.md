# Parley 0.11.1 local patch

Source: crates.io parley 0.11.1, unchanged dependency versions and upstream licenses.
The patch only adds caller-supplied ranged styles to PlainEditor. TrackPaint owns UTF-8
runs and refreshes those ranges after each edit. Parley still owns the sole layout,
selection, caret and IME model; Vello/epaint still produces glyph coverage. No parallel
rich-text layout or editor is introduced. No new unit or library tests were added or run.
Validation is the production Text journey with mixed-font runs, selection and IME.
Upstream unit-test modules are excluded from the vendored runtime under the owner's e2e-only directive.
