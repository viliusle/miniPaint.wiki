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

### Tools

| Command | Tool |
|---|---|
| `tool/select` | Select (move) |
| `tool/selection` | Selection |
| `tool/lasso` | Lasso |
| `tool/magic_wand` | Magic Wand |
| `tool/brush` | Brush |
| `tool/pencil` | Pencil |
| `tool/pick_color` | Pick Color |
| `tool/erase` | Erase |
| `tool/magic_erase` | Magic Erase |
| `tool/fill` | Fill |
| `tool/shape` | Shapes (last used shape) |
| `tool/text` | Text |
| `tool/gradient` | Gradient |
| `tool/clone` | Clone |
| `tool/remove` | Remove |
| `tool/heal` | Heal |
| `tool/crop` | Crop |
| `tool/blur` | Blur |
| `tool/sharpen` | Sharpen |
| `tool/smudge` | Smudge |
| `tool/dodge_burn` | Dodge / Burn |
| `tool/desaturate` | Desaturate |
| `tool/bulge_pinch` | Bulge / Pinch |
| `tool/animation` | Animation |
| `tool/size_up`, `tool/size_down` | Increase / decrease brush size |
| `tool/hardness_up`, `tool/hardness_down` | Increase / decrease brush hardness |
| `tool/default_color` | Default color (black) |
| `image/rotate.left`, `image/rotate.right` | Rotate image left / right |

### Menu commands

### File

| Command | Menu item |
|---|---|
| `file/new.new` | New |
| `file/open.open_file` | Open > Open File |
| `file/open.open_dir` | Open > Open Directory |
| `file/open.open_webcam` | Open > Open from Webcam |
| `file/open.open_url` | Open > Open URL |
| `file/open.open_data_url` | Open > Open Data URL |
| `file/open.search` | Search Images |
| `file/save.save_file` | Save |
| `file/save.export` | Export |
| `file/save.save` | Save As |
| `file/save.save_data_url` | Save As Data URL |
| `file/print.print` | Print |
| `file/quicksave.quicksave` | Quick Save |
| `file/quickload.quickload` | Quick Load |

### Edit

| Command | Menu item |
|---|---|
| `edit/undo.undo` | Undo |
| `edit/redo.redo` | Redo |
| `edit/selection.delete` | Delete Selection |
| `edit/copy.cut` | Cut |
| `edit/copy.copy_to_clipboard` | Copy to Clipboard |
| `edit/paste.paste` | Paste |
| `edit/fill.fill` | Fill with Color |

### Select

| Command | Menu item |
|---|---|
| `edit/selection.select_all` | Select All |
| `edit/selection.deselect` | Deselect |
| `edit/selection.reselect` | Reselect |
| `edit/selection.invert` | Invert Selection |
| `image/remove_background.select_subject` | Subject |
| `edit/selection.color_range` | Color Range |
| `edit/selection.border` | Modify > Border |
| `edit/selection.smooth` | Modify > Smooth |
| `edit/selection.feather` | Modify > Feather |
| `edit/selection.expand` | Modify > Expand |
| `edit/selection.contract` | Modify > Contract |
| `edit/selection.quick_mask` | Quick Mask |

### View

| Command | Menu item |
|---|---|
| `view/zoom.in` | Zoom > Zoom In |
| `view/zoom.out` | Zoom > Zoom Out |
| `view/zoom.original` | Zoom > Original Size |
| `view/zoom.auto` | Zoom > Fit Window |
| `view/grid.grid` | Grid > Show / Hide |
| `view/grid.settings` | Grid > Settings |
| `view/guides.toggle` | Guides > Show / Hide |
| `view/guides.insert` | Guides > Insert |
| `view/guides.update` | Guides > Update |
| `view/guides.remove` | Guides > Remove all |
| `view/ruler.ruler` | Ruler |
| `view/status_bar.status_bar` | Status Bar |
| `view/panels.toggle(preview)` | Panels > Preview |
| `view/panels.toggle(colors)` | Panels > Colors |
| `view/panels.toggle(history)` | Panels > History |
| `view/panels.toggle(layers)` | Panels > Layers |
| `view/panels.toggle_all` | Panels > Show / Hide All Panels |
| `view/panels.reset` | Panels > Reset Panels |
| `view/full_screen.fs` | Full Screen |

### Image

| Command | Menu item |
|---|---|
| `image/information.information` | Information |
| `image/size.size` | Canvas Size |
| `image/trim.trim` | Trim |
| `image/resize.resize` | Resize |
| `image/upscale.upscale` | AI Upscale |
| `image/rotate.rotate` | Rotate |
| `image/transform.transform` | Free Transform |
| `image/skew.skew` | Skew |
| `image/flip.vertical` | Flip > Vertical |
| `image/flip.horizontal` | Flip > Horizontal |
| `image/remove_background.remove_background` | Remove Background |
| `image/adjust.levels` | Levels |
| `image/adjust.curves` | Curves |
| `image/auto_adjust.auto_adjust` | Auto Adjust Colors |
| `image/decrease_colors.decrease_colors` | Decrease Color Depth |
| `image/palette.palette` | Color Palette |
| `image/histogram.histogram` | Histogram |

### Layer

| Command | Menu item |
|---|---|
| `layer/new.new` | New |
| `layer/new.new_selection` | New from Selection |
| `layer/duplicate.duplicate` | Duplicate |
| `layer/duplicate.via_copy` | Layer via Copy |
| `layer/duplicate.via_cut` | Layer via Cut |
| `layer/visibility.toggle` | Show / Hide |
| `layer/lock.toggle` | Lock / Unlock |
| `layer/delete.delete` | Delete |
| `layer/raster.raster` | Convert to Raster |
| `layer/move.up` | Move > Up |
| `layer/move.down` | Move > Down |
| `layer/move.top` | Move > To Top |
| `layer/move.bottom` | Move > To Bottom |
| `layer/align.left` | Align > Left Edges |
| `layer/align.center` | Align > Horizontal Centers |
| `layer/align.right` | Align > Right Edges |
| `layer/align.top` | Align > Top Edges |
| `layer/align.middle` | Align > Vertical Centers |
| `layer/align.bottom` | Align > Bottom Edges |
| `layer/align.distribute_left` | Distribute > Left Edges |
| `layer/align.distribute_center` | Distribute > Horizontal Centers |
| `layer/align.distribute_right` | Distribute > Right Edges |
| `layer/align.distribute_top` | Distribute > Top Edges |
| `layer/align.distribute_middle` | Distribute > Vertical Centers |
| `layer/align.distribute_bottom` | Distribute > Bottom Edges |
| `layer/align.distribute_horizontal` | Distribute > Horizontal Spacing |
| `layer/align.distribute_vertical` | Distribute > Vertical Spacing |
| `layer/composition.composition` | Composition |
| `layer/rename.rename` | Rename |
| `layer/clear.clear` | Clear |
| `layer/adjustment.levels` | Adjustment Layer > Levels |
| `layer/adjustment.curves` | Adjustment Layer > Curves |
| `layer/adjustment.hue_saturation` | Adjustment Layer > Hue / Saturation |
| `layer/adjustment.exposure` | Adjustment Layer > Exposure |
| `layer/adjustment.color_balance` | Adjustment Layer > Color Balance |
| `layer/adjustment.edit` | Adjustment Layer > Edit Adjustment |
| `layer/adjustment.clip` | Adjustment Layer > Clip to Layer Below |
| `layer/style.drop_shadow` | Layer Style > Drop Shadow |
| `layer/style.inner_shadow` | Layer Style > Inner Shadow |
| `layer/style.outer_glow` | Layer Style > Outer Glow |
| `layer/style.inner_glow` | Layer Style > Inner Glow |
| `layer/style.bevel` | Layer Style > Bevel and Emboss |
| `layer/style.stroke` | Layer Style > Stroke |
| `layer/style.color_overlay` | Layer Style > Color Overlay |
| `layer/style.gradient_overlay` | Layer Style > Gradient Overlay |
| `layer/style.copy` | Layer Style > Copy Layer Style |
| `layer/style.paste` | Layer Style > Paste Layer Style |
| `layer/style.clear` | Layer Style > Clear Layer Style |
| `layer/group.new` | Group > New Group |
| `layer/group.group` | Group > Group Layer |
| `layer/group.ungroup` | Group > Ungroup |
| `layer/mask.add` | Mask > Add Mask |
| `layer/mask.add_hidden` | Mask > Add Mask: Hide |
| `layer/mask.edit` | Mask > Edit Mask |
| `layer/mask.toggle_enabled` | Mask > Disable / Enable Mask |
| `layer/mask.invert` | Mask > Invert Mask |
| `layer/mask.apply` | Mask > Apply Mask |
| `layer/mask.delete` | Mask > Delete Mask |
| `layer/differences.differences` | Differences Down |
| `layer/merge.merge` | Merge Down |
| `layer/flatten.flatten` | Flatten Image |

### Effects

| Command | Menu item |
|---|---|
| `effects/browser.browser` | Effect browser |
| `effects/common/blur.blur` | Common Filters > Gaussian Blur |
| `effects/common/brightness.brightness` | Common Filters > Brightness |
| `effects/common/contrast.contrast` | Common Filters > Contrast |
| `effects/common/grayscale.grayscale` | Common Filters > Grayscale |
| `effects/common/hue-rotate.hue_rotate` | Common Filters > Hue Rotate |
| `effects/common/invert.invert` | Common Filters > Negative |
| `effects/common/saturate.saturate` | Common Filters > Saturate |
| `effects/common/sepia.sepia` | Common Filters > Sepia |
| `effects/instagram/1977.1977` | Instagram Filters > 1977 |
| `effects/instagram/aden.aden` | Instagram Filters > Aden |
| `effects/instagram/clarendon.clarendon` | Instagram Filters > Clarendon |
| `effects/instagram/gingham.gingham` | Instagram Filters > Gingham |
| `effects/instagram/inkwell.inkwell` | Instagram Filters > Inkwell |
| `effects/instagram/lofi.lofi` | Instagram Filters > Lo-fi |
| `effects/instagram/toaster.toaster` | Instagram Filters > Toaster |
| `effects/instagram/valencia.valencia` | Instagram Filters > Valencia |
| `effects/instagram/xpro2.xpro2` | Instagram Filters > X-Pro II |
| `effects/black_and_white.black_and_white` | Black and White |
| `effects/blueprint.blueprint` | Blueprint |
| `effects/denoise.denoise` | Denoise |
| `effects/dither.dither` | Dither |
| `effects/dot_screen.dot_screen` | Dot Screen |
| `effects/edge.edge` | Edge |
| `effects/emboss.emboss` | Emboss |
| `effects/grains.grains` | Grains |
| `effects/heatmap.heatmap` | Heatmap |
| `effects/mosaic.mosaic` | Mosaic |
| `effects/night_vision.night_vision` | Night Vision |
| `effects/oil.oil` | Oil |
| `effects/pencil.pencil` | Pencil |
| `effects/sharpen.sharpen` | Sharpen |
| `effects/solarize.solarize` | Solarize |
| `effects/tilt_shift.tilt_shift` | Tilt Shift |
| `effects/vignette.vignette` | Vignette |
| `effects/vibrance.vibrance` | Vibrance |
| `effects/vintage.vintage` | Vintage |
| `effects/zoom_blur.zoom_blur` | Zoom Blur |

### Tools

| Command | Menu item |
|---|---|
| `tools/sprites.sprites` | Sprites |
| `tools/content_fill.content_fill` | Extend edges |
| `tools/color_to_alpha.color_to_alpha` | Color to Alpha |
| `tools/replace_color.replace_color` | Replace Color |
| `tools/search.search` | Search |
| `tools/settings.settings` | Settings |

### Help

| Command | Menu item |
|---|---|
| `help/shortcuts.shortcuts` | Keyboard Shortcuts |
| `file/open.open_sample` | Open Sample Image |
| `help/about.about` | About |

---

## 5. Advanced: layers, document and history

These globals of the iframe window give direct access to the app. They are for advanced use: they are internal
classes and can change between versions. Prefer `miniPaint` API and `Shortcuts.run()` when they are enough.
They exist after `miniPaint.ready`.

| Global | Description |
|---|---|
| `Layers` | Layers of document (see below). |
| `State` | Undo history: `undo_action()`, `redo_action()`, `can_undo()`, `can_redo()`, `do_action(action)`. |
| `Selection` | Selection: `select_all()`, `deselect()`, `invert()`, `select_rect(x, y, width, height)`, `has_selection()`, `get_bounds()`. |
| `DocumentFile` | File of document: `has_unsaved_changes()`, `file` (name and type of opened file). |
| `FileOpen` | Opening: `open_resource(url)`, `load_json(json)`. |
| `FileSave` | Saving dialogs. |
| `Shortcuts` | Commands, see above. |
| `AppConfig` | Settings and state: `WIDTH`, `HEIGHT` (document size), `ZOOM`, `COLOR`, `LANG`, `layers` (all layers), `layer` (active layer). Treat as read only, except `ai_models` (see below). |

All changes made with `Layers` methods below go into undo history.

| Method | Description |
|---|---|
| `Layers.insert(settings)` | Adds layer, see example below. |
| `Layers.get_layers()` | All layers (array). |
| `Layers.get_layer(id)` | Layer by id, active layer without id. |
| `Layers.select(id)` | Makes layer active. |
| `Layers.delete(id)` | Deletes layer. |
| `Layers.toggle_visibility(id)` | Shows / hides layer. |
| `Layers.set_opacity(id, value)` | Opacity 0-100. |
| `Layers.move(id, direction)` | Moves layer up (`1`) or down (`-1`). |
| `Layers.layer_clear(id)` | Clears layer. |
| `Layers.reset_layers()` | Deletes all layers. |
| `Layers.update_layer_image(canvas, id)` | Replaces pixels of image layer. |
| `Layers.convert_layer_to_canvas(id, true)` | Returns canvas with pixels of layer. |
| `Layers.get_dimensions()` | `{ width, height }` of document. |
| `Layers.add_filter(id, name, params)` | Adds live filter to layer. |
| `Layers.Base_gui.set_size(width, height)` | Changes document size (not undoable; prefer **Image > Canvas Size**: `image/size.size`). |
| `Layers.Base_gui.GUI_preview.zoom(percent)` | Zoom, for example `100`; `1` / `-1` zoom in / out. |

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