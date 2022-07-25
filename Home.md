## Introduction
Welcome to _JSC3D_. This project provides a 3d object viewer for presenting 3d models and small scenes on a web page. _JSC3D_ is coded entirely in Javascript and requires an HTML canvas to perform rendering and interactions.

_JSC3D_ does not target at a serious all-purpose 3d engine. It is especially for online **design sharing** and **product exhibition**.  _JSC3D_ is built on pure **software rendering** using canvas technology as well as an optional **WebGL** back-end that provides efficient drawing. It is designed to be widely compatible with major browsers that support HTML5 **Canvas** feature. _JSC3D_ has been tested on Opera, Chrome, Firefox, Safari, IE9 and more. A modified edition for Microsoft IE versions less than 9 is also available.

## Features
 * CAD-style orthographic view (namely no perspective projection)
 * Z-Buffering
 * Fixed directional lighting (aka headlight)
 * Render as points / wireframe / flat shading / smooth shading with sharp edges preserved
 * Texturing with mip-mapping
 * Environment mapping
 * Multi-level graphic qualities (0.5x0.5 / 1x1 / 2x2 FSAA)
 * Entity picking
 * Dual render back-ends (WebGL / software only)
 * Built-in loader for Wavefront obj files and STL files
 * Optional loader for Autodesk 3DS files and OpenCTM files
 * Multi-touch based control on mobile devices

## Demos
![Avatar](https://raw.github.com/humu2009/jsc3d/wiki/screenshots/avatar.png)
![BMW](https://raw.github.com/humu2009/jsc3d/wiki/screenshots/bmw.png)
![Mom & Baby](https://raw.github.com/humu2009/jsc3d/wiki/screenshots/statue.png)
![Fishing House](https://raw.github.com/humu2009/jsc3d/wiki/screenshots/house.png)

![City](https://raw.github.com/humu2009/jsc3d/wiki/screenshots/city.png)
![Dragon](https://raw.github.com/humu2009/jsc3d/wiki/screenshots/dragon.png)
![Globe](https://raw.github.com/humu2009/jsc3d/wiki/screenshots/earth.png)
![MD2 Animation](https://raw.github.com/humu2009/jsc3d/wiki/screenshots/md2.png)

![Map](https://raw.github.com/humu2009/jsc3d/wiki/screenshots/map.png)
![iPhone 4](https://raw.github.com/humu2009/jsc3d/wiki/screenshots/iphone4.png)
![Greek Temple](https://raw.github.com/humu2009/jsc3d/wiki/screenshots/temple.png)
![Street View](https://raw.github.com/humu2009/jsc3d/wiki/screenshots/street2.png)

![Submarine](https://raw.github.com/humu2009/jsc3d/wiki/screenshots/submarine.png)
![Tricera](https://raw.github.com/humu2009/jsc3d/wiki/screenshots/tricera.png)
![Skeletal Animation](https://raw.github.com/humu2009/jsc3d/wiki/screenshots/characteranimation.png)
![Japanese Architecture](https://raw.github.com/humu2009/jsc3d/wiki/screenshots/wallcorner.png)

## Support for IE <9
IE9 already makes good support for canvas element, on which _JSC3D_ has been tested to run smoothly.

For other older IE versions (IE7 and IE8), _JSC3D_ provides a slightly modified version which utilize Adobe **Flash** plugin to simulate an HTML5 compatible canvas and renders on it. You can see some IE7 and IE8 compatible demos here. Please note that you should have installed and enabled Flash plugin on your browser to run these.
