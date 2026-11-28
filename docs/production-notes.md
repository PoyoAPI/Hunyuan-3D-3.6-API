# Hunyuan 3D 3.6 API production notes

## Confirmed contract

- Endpoint: `POST /api/generate/submit`
- Model IDs: `hunyuan-3d/v3.6/text-to-3d`, `hunyuan-3d/v3.6/image-to-3d`
- Authentication: `Authorization: Bearer <POYO_API_KEY>`
- Status: `GET /api/generate/status/{task_id}`

## Input limits

| Field | Requirement | Constraint |
| --- | --- | --- |
| prompt (text-to-3d) | required | Up to 1,024 characters with non-whitespace text. |
| style (text-to-3d) | optional | qinghuaci, china_style, sculpture, cartoon, or cyberpunk. |
| image_urls (image-to-3d) | required | Exactly 1 public JPG, PNG, or WEBP front view, 128–5000 px per side, under 10 MB; array. |
| view fields (image-to-3d) | optional | back, left, right, top, bottom, left_front, right_front `_image_url`: one JPG or PNG each, 128–5000 px per side. |
| generate_type | optional | Normal (default) or Geometry. |
| face_count | optional | Integer 1000–2000000; default 2000000. |
| face_strict_mode | optional | Default false. |
| enable_pbr | optional | Default false. Normal tasks. |
| texture_resolution | optional | 2k, 4k (default), or 8k. Normal tasks. |
| texture_format | optional | png, jpeg (default), jpg, or webp. Normal tasks. |
| seamless_texture | optional | Default false. Normal tasks. |
| bake_lighting (image-to-3d) | optional | Default false (unlit albedo). Normal tasks. |
| ao_strength (image-to-3d) | optional | Number 0–1; default 0. Normal multi-view tasks. |

## Output and timing

`files` lists a GLB model (`file_type` `3d`), an OBJ ZIP with MTL and texture maps (`3d`, Normal tasks only), and a PNG preview (`image`). In PoYo testing, textured tasks at the defaults took 6–9 minutes and produced a 65–75 MB GLB and a 40–47 MB OBJ archive; a 300,000-face Geometry task took about 2.5 minutes with a 5.4 MB GLB.

## Operational checklist

- Keep API keys in a server-side secret manager.
- Validate user input before calling the API.
- Persist `data.task_id` immediately after submission.
- Poll no more than every 10 seconds in development; prefer `callback_url` in production.
- Make webhook processing idempotent and reconcile status before fulfilling an order.
- Download the GLB and OBJ files to durable storage after the task finishes; budget for files up to about 75 MB at the default face count.
- Recheck the live model page before hard-coding prices.

## Failure handling

Treat non-2xx HTTP responses and non-success API `code` values as errors. Preserve the HTTP status, API code, and a redacted response body for debugging.

Schema: [PoYo API documentation](https://docs.poyo.ai/api-manual/3d-series/hunyuan-3d-3-6?utm_source=github&utm_medium=social&utm_campaign=hunyuan-3d-3-6-launch)
