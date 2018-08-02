## Default style

> Import the default bundled file

```sass
@import 'lightbox-novembre/src/assets/sass/lightbox';
```

## How to customize the lightbox

> You can import files separately and replace the config and theme files
> The core file should not be modified as it contains only structural rules

```sass
// 'lightbox-novembre/src/assets/sass/config'

$lightbox-bgcolor : rgba(20, 20, 20, 0.925);
$lightbox-font : Arial, sans-serif;

$lightbox-vspacing-mobile : 32px;
$lightbox-hspacing-mobile : 16px;

$lightbox-vspacing : 64px;
$lightbox-hspacing : 96px;

@import 'lightbox-novembre/src/assets/sass/core';
@import 'lightbox-novembre/src/assets/sass/default-theme';
```