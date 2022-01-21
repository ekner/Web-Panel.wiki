### Why are some pages not displayed?

This is because some web sites use x-frame-options to prevent the web page from being displayed in a frame, such as an iframe, which Web Panel uses. The extension uses code to ignore x-frame-options, but it only works on some sites. You can find this code in web-panel-extension/background.js.