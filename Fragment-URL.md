### How it works
The table bellow describes options allowing control over the lightbox directly from the URL fragment. Parameters are written in the same format as query strings.

| Name | Type | Default | Description |
| :---: | :--- | :---: | :--- |
| g | `string` | | Target lightbox UID |
| k | `string` | | Target element by UID (has priority over the index parameter if present) |
| i | `number`, `string` | `0` | Target element by index or keywords (`first`, `last` or `random`) |
| * s | `number` | `-1` | Target lightbox element UID |
| * d | `number` | `-1` | Target lightbox element UID |
| * f | `number` | `1` | Target lightbox element UID |

### Example
```
http://localhost:1234/#g=lightbox-1&d=1000&i=5
```