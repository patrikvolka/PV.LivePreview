# PV Live Preview for Orchard Core

A responsive live preview right in the content editor of [Orchard Core](https://orchardcore.net/) 3.0.1 (.NET 10). While you type, the preview shows the content item rendered by your front-end theme. The preview never saves or publishes the content.

![Content editor with the live preview panel on the right](https://raw.githubusercontent.com/patrikvolka/PV.LivePreview/main/docs/editor-with-live-preview.jpg)

## Features

- Flicker-free updates that keep the scroll position and highlight the changed element
- Mobile, tablet, laptop, desktop and custom device sizes, with rotation and scaling
- Panel on the left, right or bottom, fullscreen, or a separate window for a second monitor
- Detail and Summary display types
- Multilingual content rendered in the culture of the item
- Validation errors shown above the preview
- Keyboard shortcuts and a manual refresh mode for demanding pages

## Installation

1. Add the package to your Orchard Core web project:

   ```shell
   dotnet add package PatrikVolka.OrchardCore.LivePreview
   ```

2. Run the website and enable **PV Live Preview** in **Tools → Features**.
3. In **Design → Content Definition → Live Preview**, select the content types and set the position of the preview.

For the Czech translation, copy [PV.LivePreview.cs.po](https://github.com/patrikvolka/PV.LivePreview/blob/main/Localization/cs/PV.LivePreview.cs.po) to `Localization/cs/` of your web project.

Rendered previews are kept in the memory of the server process. With several server instances behind a load balancer, use sticky sessions.

## Documentation

- Administrator guide: [English](https://github.com/patrikvolka/PV.LivePreview/blob/main/GUIDE.md), [Czech](https://github.com/patrikvolka/PV.LivePreview/blob/main/NAVOD.md)
- Developer documentation: [English](https://github.com/patrikvolka/PV.LivePreview/blob/main/README.md), [Czech](https://github.com/patrikvolka/PV.LivePreview/blob/main/README.cs.md)
- [Report an issue](https://github.com/patrikvolka/PV.LivePreview/issues)

The module ID in Orchard Core is `PV.LivePreview`. The first three numbers of the package version match the Orchard Core version. The fourth is the package revision.

License: MIT
