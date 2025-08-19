### 1. Open, edit images, save using miniPaint on iframe

[open-edit-save.html](/viliusle/miniPaint/blob/master/examples/open-edit-save.html)

### 2. Add miniPaint in page as iframe

`<iframe style="box-sizing:border-box; width:100%; height:100vh;" id="miniPaint" src="https://viliusle.github.io/miniPaint/" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>`

***

**Note:** You can access layers class globally: `window.Layers`, import it using `import` or `document.getElementById('miniPaint').contentWindow.Layers` if you try to access code inside other iframe.