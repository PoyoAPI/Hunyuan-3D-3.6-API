# Hunyuan 3D 3.6 API: cURL quickstart

```bash
export POYO_API_KEY="your-api-key"
export POYO_BASE_URL="https://api.poyo.ai"
```

## Text to 3D

```bash
curl -X POST "$POYO_BASE_URL/api/generate/submit" \
  -H "Authorization: Bearer $POYO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "model": "hunyuan-3d/v3.6/text-to-3d",
  "input": {
    "prompt": "A battle-worn dwarf blacksmith in a layered leather apron over chainmail, riveted steel pauldrons, a braided beard with iron rings, holding a forging hammer in one hand"
  }
}'
```

Only `prompt` is set, so the result is a textured model at 2,000,000 faces with 4K JPEG textures: 400 credits ($2.00).

## Styled text to 3D with PBR

```bash
curl -X POST "$POYO_BASE_URL/api/generate/submit" \
  -H "Authorization: Bearer $POYO_API_KEY" \
  -H "Content-Type: application/json" \
  -d @payloads/hunyuan-3d-3.6-text-to-3d-style-pbr.json
```

`style` takes `qinghuaci`, `china_style`, `sculpture`, `cartoon`, or `cyberpunk`. PBR is included in the textured price.

## Image to 3D

```bash
curl -X POST "$POYO_BASE_URL/api/generate/submit" \
  -H "Authorization: Bearer $POYO_API_KEY" \
  -H "Content-Type: application/json" \
  -d @payloads/hunyuan-3d-3.6-image-to-3d.json
```

`image_urls` holds exactly one front view: 280 credits ($1.40) textured.

## Multi-view image to 3D

```bash
curl -X POST "$POYO_BASE_URL/api/generate/submit" \
  -H "Authorization: Bearer $POYO_API_KEY" \
  -H "Content-Type: application/json" \
  -d @payloads/hunyuan-3d-3.6-image-to-3d-multi-view.json
```

Any of `back_image_url`, `left_image_url`, `right_image_url`, `top_image_url`, `bottom_image_url`, `left_front_image_url`, or `right_front_image_url` switches to multi-view generation: 400 credits ($2.00) textured.

## White model with an exact face count

```bash
curl -X POST "$POYO_BASE_URL/api/generate/submit" \
  -H "Authorization: Bearer $POYO_API_KEY" \
  -H "Content-Type: application/json" \
  -d @payloads/hunyuan-3d-3.6-text-to-3d-geometry.json
```

`generate_type: "Geometry"` returns an untextured GLB and a preview image: 160 credits ($0.80) from text, 120 credits ($0.60) from one image ([`hunyuan-3d-3.6-image-to-3d-geometry.json`](../payloads/hunyuan-3d-3.6-image-to-3d-geometry.json)).

## Check status

Save `data.task_id` from the submit response, then poll. Textured tasks take several minutes.

```bash
curl "$POYO_BASE_URL/api/generate/status/<task_id>" \
  -H "Authorization: Bearer $POYO_API_KEY"
```

The finished `files` list holds the GLB, then the OBJ ZIP (textured tasks only), then the PNG preview. For production, add a public HTTPS `callback_url` to the top-level request and make the receiver idempotent.

See the [full README](../README.md) and [production notes](../docs/production-notes.md).
