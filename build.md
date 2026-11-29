# How to Build

Last updated: November 28, 2026

---

This project is published on GitHub Pages from the `docs/` directory.

Most of the site is built with Flutter. When building for the web, compile with WebAssembly (Wasm) using the following command:

```sh
flutter build web --wasm --base-href /myhomepage/ -o docs
```

> **Note:** Make sure to keep `docs/404.html`.
>
> Because this is a Single Page Application (SPA), direct access to subpage URLs cannot be resolved as static files on GitHub Pages. When a page is not found, GitHub Pages serves `docs/404.html` (which serves `/home`).

works products

```sh
flutter build web --wasm --base-href /myhomepage/mine/
```