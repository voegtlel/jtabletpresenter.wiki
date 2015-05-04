# Configuration #

The config.ini file has a simple format:
- Comments start with # (Hash)
- Key-Value pair consists of: `\w*([a-zA-Z.])\w*=\w*(.*)\w*` where \1 is the key and \2 is the value.

## Configuration Variables ##

### Editor ###
  * `editor.variableThickness` (boolean, false): If true and a real pen is used, the pressure of the pen is used for drawing.
  * `editor.voidColor` (color, FF000000): Background color for void space (outside of aspect ratio clipping)
  * `editor.eraser.thickness` (float, 15.0): Thickness (radius) of the eraser
  * `editor.eraser.fastCollide` (boolean, true): If true, a fast collision algorithm will be used for erasing (only erase vertexes), otherwise line segments can be partially erased
  * `editor.selectMove.thickness` (float, 1.0): Thickness of the select-move-tool borders
  * `editor.defaultPen.thickness` (float, 1.0): Thickness of the pen
  * `editor.defaultPen.color` (Color, FF000000): Color of the pen
  * `editor.scribble.drawThreshold` (float, 0.0): The Threshold, at which drawing will start. Can be used to prevent squiggles.

### Document ###
  * `document.background.color` (color, FFFFFFFF): Background color for the whole document
  * `document.useDefaultRatio` (boolean, false): If true, use the default ratio for pages (see `document.defaultRatio` and `pdf.useRatio`)
  * `document.defaultRatio` (float, 4.0/3.0): If using default ratio (see `document.useDefaultRatio`), this specifies the ratio (width/height)

### PDF ###
  * `pdf.renderer` (int, 0): Specifies the PDF renderer (0: JPod, 1: JMuPDF)
  * `pdf.useRatio` (boolean, false): If true, for PDF pages the ratio of the PDF page is used (overrides `document.useDefaultRatio`)
  * `pdf.defaultWidth`, `pdf.defaultHeight` (int, 1024x768): Default PDF width/height for exporting as PDF if there is no PDF page set for the rendered page
  * `pdf.ignoreEmptyPages` (boolean, false): If true, empty pages won't be exported to PDF
  * `pdf.showPageNumber` (boolean, true): If true, the page number is printed on the lower right on PDFs
  * `pdf.ignoreEmptyPageNumber` (boolean, true): If true and empty pages are printed (`pdf.ignoreEmptyPages`) these won't have page numbers
  * `pdf.thicknessFactor` (float, 0.2): The factor for line thickness for rendering to PDF

### General ###
  * `color.red`, `color.green`, `color.blue`, `color.black` (Color, FFBB0000, FF00BB00, FF0000BB, FF000000): Color values for the color-square selected colors.
  * `fullscreen.autotoggleToolbar` (boolean, true): If true, the toolbar is hidden when changing into fullscreen and shown when switching to windowed mode

### Save/Load ###
  * `autosave.next`, `autosave.previous`, `autosave.spinner` (boolean, true): If true, the current page will be autosaved on next/previous/spinner selected page
  * `autosave.saveExit` (boolean, false): If true, the current session is autosaved as session.dat (see `autosave.loadStartup`)
  * `autosave.loadStartup` (boolean, false): If true, the autosaved session.dat is loaded on startup (see `autosave.saveExit`)
  * `save.defaultExt`, `open.defaultExt` (string, jpd): Default selected extension for the save/open-dialog
  * `file.dialog.saveLocation` (boolean, false): If true, the last location of saving/loading dialog will be remembered (see `file.dialog.location`)
  * `file.dialog.location` (string, empty): If the location is saved (see  `file.dialog.saveLocation`), then this stores the last location.

### Shortcuts ###
`shortcut.*`: Configuration for shortcuts, Actions:
  * `shortcut.tools.new.*`: New Document
  * `shortcut.tools.open.*`: Open file dialog
  * `shortcut.tools.save.*`: Save file dialog
  * `shortcut.tools.toggleToolbar.*`: Toggle the toolbar
  * `shortcut.tools.primary.scribble.*`: Select scribble tool as primary tool
  * `shortcut.tools.primary.eraser.*`: Select eraser tool as primary tool
  * `shortcut.tools.primary.deleter.*`: Select deleter tool as primary tool
  * `shortcut.tools.primary.image.*`: Select image tool as primary tool
  * `shortcut.tools.primary.selectMove.*`: Select selectMove tool as primary tool
  * `shortcut.tools.secondary.scribble.*`: Select scribble tool as primary tool
  * `shortcut.tools.secondary.eraser.*`: Select eraser tool as primary tool
  * `shortcut.tools.secondary.deleter.*`: Select deleter tool as primary tool
  * `shortcut.tools.secondary.image.*`: Select image tool as primary tool
  * `shortcut.tools.secondary.selectMove.*`: Select selectMove tool as primary tool
  * `shortcut.tools.page.new.*`: Create new page
  * `shortcut.tools.page.clone.*`: Clone current page
  * `shortcut.tools.page.delete.*`: Delete current page
  * `shortcut.tools.page.clear.*`: Clear current page
  * `shortcut.tools.document.new.*`: New Document (clear all)
  * `shortcut.tools.document.clearPdf.*`: Clear the background PDF
  * `shortcut.tools.document.openPdf.*`: Open a PDF for the background
  * `shortcut.tools.screenshotArea.*`: Take a screenshot of an area of the screen
  * `shortcut.tools.screenshotFull.*`: Take a screenshot of a selectable screen
  * `shortcut.tools.screenshotDirect.*`: Take a screenshot of the screen under the cursor
  * `shortcut.next.*`: Next page
  * `shortcut.previous.*`: Previous page
  * `shortcut.undo.*`: Undo
  * `shortcut.redo.*`: Redo
  * `shortcut.toggleFullscreen.*`: Toggle fullscreen
  * `shortcut.color.*`: Show color square

### Global Shortcuts
These define system-wide shortcuts being registered for the running application. Actions are the same as for application shortcuts.
`shortcut.<action>.global.*`: Where `<action>` is an action from the application shortcuts.