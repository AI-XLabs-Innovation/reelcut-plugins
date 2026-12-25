# Thumbnail examples

## Travel vlog collage: "48 hours in Jibhi"

This is the classic Indian travel-vlogger look: a hero location shot with a giant place name, photo tiles with handwritten labels, and the creator cut out as stickers with white outlines.

```json
make_thumbnail {
  "format": "youtube", "layout": "collage",
  "kicker": "48 hours in", "title": "Jibhi", "accent": "#C8F560",
  "photos": [
    {"word": 412},
    {"word": 88,  "label": "my dreamy *cottage*"},
    {"word": 160, "label": "best *window* view"},
    {"word": 230, "label": "peaceful *walk*"},
    {"word": 610, "label": "*hummus* platter"},
    {"word": 702, "label": "cafe *hopping*"},
    {"word": 395, "cutout": true},
    {"word": 650, "cutout": true}
  ]
}
```

- **Hero (word 412):** the swing over the valley, the most iconic shot.
- **Cut-outs:** the creator waving (395) and holding a coffee (650).

## Talking head: face

Use the moment of biggest reaction, the "wait, what?" face.

```json
make_thumbnail {
  "format": "youtube", "layout": "face",
  "kicker": "I tested it", "title": "Cheap = *LOSS*", "accent": "#FFE135",
  "photos": [{"word": 133}]
}
```

The face layout cuts the creator out of the hero frame automatically. If the hero has a busy background, pass a second, cleaner frame with `"cutout": true`.

## Transformation: split

```json
make_thumbnail {
  "format": "cover", "layout": "split",
  "title": "30 days of *running*", "accent": "#FF375F",
  "photos": [
    {"clip": "a", "time": 3.0, "label": "day 1"},
    {"clip": "d", "time": 12.5, "label": "day *30*"}
  ]
}
```

## Aesthetic: minimal

```json
make_thumbnail {
  "format": "grid", "layout": "minimal",
  "kicker": "slow mornings", "title": "my 6am *routine*", "accent": "#FFE135",
  "photos": [{"reel_time": 4.2}]
}
```

## Reel cover from the hook

For a Reel, the cover usually repeats the hook text, so the profile grid reads like a menu:

```json
make_thumbnail {"format": "cover", "layout": "face", "title": "My $9 course made *3x less*", "photos": [{"reel_time": 0.8}]}
```
