# Using miniPaint in your website (iframe, URL parameters, JavaScript API)

miniPaint runs fully in the browser, so you can put it into your own page and control it from there:
open an image or a file, change the language, run any menu command, add layers, and get the edited image back.

Working examples are in the repository: [`examples/`](https://github.com/viliusle/miniPaint/tree/master/examples).

> **Note:** the `miniPaint` API (`open()`, `export()`, `save()`, `on_save`) is available in versions newer than 4.16.0.
> Older versions have only URL parameters and the `Layers` / `AppConfig` globals.

---

## 1. Requirements

* Host miniPaint yourself (copy `index.html`, `dist/` and `images/` from a release, or build it with `npm run build`).
* For the JavaScript API, **your page and miniPaint must be on the same origin** (same protocol, domain and port).
  The browser does not let a page access an iframe from another domain. There is no `postMessage` API.
* Open pages from a web server (`http://` or `https://`), not as `file://`.
* Images loaded by address from another domain must be served with CORS headers (`Access-Control-Allow-Origin`),
  otherwise the browser does not allow to read their pixels.

```html
<iframe id="editor" src="/minipaint/" style="width:100%; height:80vh; border:0;"
	allow="camera; clipboard-read; clipboard-write"></iframe>
```

`allow` is needed only for "Open from Webcam" (`camera`) and the clipboard (copy / paste).

---

## 2. URL parameters

They work for direct links too, no JavaScript needed.

| Parameter | Example | Description |
|---|---|---|
| `image` | `?image=https://example.com/photo.jpg` | Opens image on start. Also works with miniPaint JSON (`.json`) and Photoshop (`.psd`, `.psb`) files. The server of the file must allow CORS. |
| `lang` | `?lang=de` | Interface language. It is also remembered in a cookie for next visits. |

Both can be combined: `https://viliusle.github.io/miniPaint/?lang=fr&image=https://example.com/photo.jpg`

Address in `image` should be URL-encoded if it has `&`, `?` or `#` (`encodeURIComponent(url)`).

### Languages

| Code | Language | Code | Language |
|---|---|---|---|
| `en` | English (default) | `ja` | Japanese |
| `ar` | Arabic (right-to-left) | `ko` | Korean |
| `de` | German | `lt` | Lithuanian |
| `el` | Greek | `nl` | Dutch |
| `es` | Spanish | `pt` | Portuguese |
| `fr` | French | `ru` | Russian |
| `it` | Italian | `tr` | Turkish |
| `uk` | Ukrainian | `zh` | Chinese |

---

## 3. JavaScript API: `miniPaint`

Get it from the iframe: `iframe.contentWindow.miniPaint`. It exists right after miniPaint script is loaded, before
the app is ready; all methods wait until the app is loaded.

```js
var iframe = document.getElementById('editor');
//"load" of your page waits for the iframe. If you create iframe later, use its own "load" event.
window.addEventListener('load', async function () {
	var editor = iframe.contentWindow.miniPaint;
	await editor.ready;
	//...
});
```

| Member | Description |
|---|---|
| `ready` | Promise, resolved when app is loaded. |
| `open(source, options)` | Replaces the whole document. Returns Promise, rejected if source can not be opened. Calls are run one by one. |
| `export(options)` | Returns Promise with `Blob` of the current document. |
| `save()` | Same as **File > Save** (Ctrl+S). Calls `on_save` if it is set. |
| `on_save` | Your function, or `null` (default). If set, **File > Save** (Ctrl+S) gives the image to it instead of saving to disk. |

### `open(source, options)`

`source` can be:

* address (string): image, JSON or PSD file. Relative address is resolved from miniPaint page. Data URLs and blob URLs also work.
* `File` or `Blob`: image, miniPaint JSON or PSD.
* `<img>` element (must be loaded from the same domain or with CORS), `<canvas>`, `ImageBitmap`.
* parsed miniPaint JSON object (`{ info: {...}, layers: [...], data: [...] }`).

`options`:

| Option | Description |
|---|---|
| `name` | File name, for example `"photo.jpg"`. Shown in title; its extension is also the format that `on_save` receives. |

Image becomes the only layer, and document gets the image size. JSON and PSD files keep their layers.

```js
await editor.open('https://example.com/photo.jpg');
await editor.open(document.querySelector('img#photo'), { name: 'photo.jpg' });
await editor.open(file_input.files[0]);
```

### `export(options)`

| Option | Description |
|---|---|
| `type` | `PNG` (default), `JPG`, `WEBP`, `AVIF`, `TIFF`, `JSON` (all layers, can be opened again with `open()`), `PSD` |
| `quality` | 1-100, for `JPG`, `WEBP` and `AVIF` |

```js
var jpg = await editor.export({ type: 'JPG', quality: 85 });
var layers = await editor.export({ type: 'JSON' }); //save it, so user can continue editing later
```

### `on_save`

Called with `{ blob, name }` when user saves (Ctrl+S, **File > Save**, or your call of `save()`). `blob` is always an
image: of the same format as the opened file, or PNG (JSON and PSD documents give PNG). Return a Promise: document is
marked as saved when it is resolved. If it is rejected (or throws), user sees the error and document stays unsaved.

```js
editor.on_save = async function (file) {
	var data = new FormData();
	data.append('image', file.blob, file.name);
	var response = await fetch('/upload', { method: 'POST', body: data });
	if (!response.ok) {
		throw new Error('Upload failed: ' + response.status);
	}
};
```

Keyboard shortcuts go to the iframe only when it has focus: call `iframe.contentWindow.focus()` after opening an image,
so Ctrl+S works right away.

### Full example: edit an image from your page and get it back

```html
<iframe id="editor" src="/minipaint/" style="width:100%; height:70vh; border:0;"></iframe>
<img id="image" src="/images/photo.jpg" style="max-height:100px; cursor:pointer;">
<button id="save">Save</button>

<script>
window.addEventListener('load', function () {
	var iframe = document.getElementById('editor');
	var editor = iframe.contentWindow.miniPaint;
	var image = document.getElementById('image');

	editor.on_save = async function (file) {
		image.src = URL.createObjectURL(file.blob);
	};
	image.addEventListener('click', async function () {
		await editor.open(image, { name: 'photo.jpg' });
		iframe.contentWindow.focus();
	});
	document.getElementById('save').addEventListener('click', function () {
		editor.save();
	});
});
</script>
```

See also [`examples/open-edit-save.html`](https://github.com/viliusle/miniPaint/blob/master/examples/open-edit-save.html).

---

## 4. Running menu commands and tools: `Shortcuts.run()`

Any menu item, and any tool, can be run from your page, the same way as a click on it or its keyboard shortcut:

```js
var win = iframe.contentWindow;
await win.miniPaint.ready;
win.Shortcuts.run('image/rotate.right');   //rotate image right
win.Shortcuts.run('layer/new.new');        //new layer
win.Shortcuts.run('tool/brush');           //activate brush tool
win.Shortcuts.run('view/zoom.auto');       //fit zoom
```

* Items with `...` in menu (for example **Image > Resize...**) open their dialog, user fills it.
* Unknown command throws an error. The list for the running version is in `win.Shortcuts.commands` (a `Map`:
  command => `{ category, path, ... }`).
* Language is changed with `?lang=` (see above), it has no command here.

### Adding layers

```js
var Layers = iframe.contentWindow.Layers;

//image layer: data is a data URL, image, or canvas
var canvas = document.createElement('canvas');
canvas.width = 100;
canvas.height = 100;
canvas.getContext('2d').fillRect(25, 25, 50, 50);
await Layers.insert({
	type: 'image',
	name: 'My image',
	data: canvas,
	x: 50,
	y: 50,
	width: canvas.width,
	height: canvas.height,
});

//rectangle shape
await Layers.insert({
	name: 'Rectangle',
	type: 'rectangle',
	params: {
		fill: true,
		fill_color: '#1b1bd8',
		border: true,
		border_color: '#000000',
		border_size: 2,
		radius: 0,
	},
	render_function: ['rectangle', 'render'],
	x: 100,
	y: 100,
	width: 200,
	height: 100,
});
```

Layer keys are documented in
[`src/js/core/base-layers.js`](https://github.com/viliusle/miniPaint/blob/master/src/js/core/base-layers.js).
Easiest way to see the format of any layer type: create it in miniPaint, then **File > Save As** JSON and look at the file.

See also [`examples/add-edit-layers.html`](https://github.com/viliusle/miniPaint/blob/master/examples/add-edit-layers.html).

### Self-hosted AI models

AI features (remove background, remove object) download models from huggingface.co, user is asked before first
download. To host them on your server, change addresses before they are used:

```js
iframe.contentWindow.AppConfig.ai_models = {
	background: { url: '/models/model_quantized.onnx' }, //remove background
	inpaint: { url: '/models/migan.onnx' },              //remove object
};
```

The file must be exactly the same (size and SHA-256 are checked). Models are listed in
[`src/js/libs/ai/models.js`](https://github.com/viliusle/miniPaint/blob/master/src/js/libs/ai/models.js).

---

## 6. Troubleshooting

| Problem | Reason |
|---|---|
| `contentWindow.miniPaint` is `undefined`, or "Blocked a frame with origin" error | Page and miniPaint are on different domains, or iframe is not loaded yet. |
| Image from URL does not open | Server of the image does not send CORS headers. Download it on your server, or open it as `Blob`. |
| `open(img)` throws "The operation is insecure" | Same: `<img>` from other domain without CORS. |
| Ctrl+S saves to disk instead of calling `on_save` | `on_save` was set after user pressed it, or set on other window. |
| Ctrl+S does nothing | Iframe has no focus: call `iframe.contentWindow.focus()`. |
