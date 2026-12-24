# damla

Portfolio site: ceramics, photography, and flowers grown from equations.

Plain HTML, CSS and JavaScript. No build step and no dependencies.

## Run locally

```
python3 -m http.server
```

Then open http://localhost:8000

## Where things are

- `index.html`: the whole site
  - `TUR`: the numbers behind each flower
  - `ALB`: ceramics series and photo albums; the first 4 photos of each photo album are its preview
- `img/`: photos, named after the camera file number

## Add a photo

Put the file in `img/`, then add a line to the album in `ALB`:
`["file name without .jpg", width, height, "page color", "text color", "description"]`

## Rights

All photographs and ceramics © Damla. All rights reserved.
