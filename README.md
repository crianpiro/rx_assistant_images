# MRI and X-ray teaching images

Synthetic MRI and X-ray teaching images for medical students and radiographers. They show
normal anatomy and are illustrations, not patient data: do not use them for
diagnosis.

This repository is generated automatically. Do not edit it by hand: every
change is overwritten by the next publish.

- `catalog.json` lists every image with its protocol, sequence, path, SHA-256,
  size in bytes, pixel dimensions and whether it passed its review (`approved`).
- `images/<Protocol>/<image>.png` are the images, at the paths given in the catalog.
  `images/<Protocol>/<image>/<view>.png` are single views cropped from a
  composite image; their catalog entries add `view` and `source`.
- `images/RX/<body part>/<xray_id>.png` contains one X-ray projection per file.

The files are served with GitHub Pages, for example
`https://<owner>.github.io/<repository>/catalog.json`.
