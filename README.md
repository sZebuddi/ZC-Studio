# ZC Studio - Beta

Free tools for [PureBasic](https://www.purebasic.com), made by **Zeb & Claude**.
They began as add-ons for E-PBIde (an enhanced PureBasic IDE) and work just as well from the normal PureBasic IDE:
*Tools > Configure Tools*, point it at the exe, no arguments needed.

**Download** - one zip per tool, unzip anywhere:
- [ZCStudio_Designer_v2.5_Beta.zip](https://github.com/sZebuddi/ZC-Studio/raw/main/downloads/ZCStudio_Designer_v2.5_Beta.zip)
- [ZCStudio_ConstantFinder_v1.8_Beta.zip](https://github.com/sZebuddi/ZC-Studio/raw/main/downloads/ZCStudio_ConstantFinder_v1.8_Beta.zip)
- [ZCStudio_IconMaker_v6_Beta.zip](https://github.com/sZebuddi/ZC-Studio/raw/main/downloads/ZCStudio_IconMaker_v6_Beta.zip)
- [ZCStudio_MDViewer_v1.2.1_Beta.zip](https://github.com/sZebuddi/ZC-Studio/raw/main/downloads/ZCStudio_MDViewer_v1.2.1_Beta.zip) *(new - with its source)*

## Please read first

- **Needs PureBasic 6.10 or later** to build anything - the tools, and everything the Designer makes, use the WebViewGadget (new in 6.10). Older versions stop with a clear message.
- **Windows only for the moment** (made and tested on Windows 10 / 11). There are Linux parts in the code, but they haven't been tested yet.
- Needs the Microsoft Edge **WebView2** runtime - part of Windows 11, and already on almost every Windows 10 PC.
- **Don't add DarkMode, ObjectTheme or any other dark-theme include** to these or to what the Designer makes. They're made for windows full of normal gadgets; on a WebView-only window they paint grey behind the page and make resizing lag. The page draws its own theme (Dark or Light) and a dark app's title bar is made dark through Windows - nothing else is needed.
- It's a **beta** - reports and ideas are welcome on the PureBasic forum thread.

## The tools

### ZC Studio Designer v2.5 Beta
**New in 2.5:** 17 new widgets, 48 in all - Tabs (pages that hold controls), Splitter, Toolbar, Status bar, Tree view, File / folder box, Hyperlink, Calendar, Tags, Accordion, Search box, Password box, Icon button, Button group, Separator, Steps and Web page - and the Controls list in 8 groups with a Find box.

**New in 2.4:** a font for each control (font, size, bold, italic - in the Properties, a user's request); controls grow to fit a bigger font and shrink back, and wrap their text at the window's edge. *2.4.1-2.4.2:* one size / Bold for the Label; menus stay open; overlapping controls outlined orange (in front) / blue (behind).
A drag-and-drop designer for WebView GUIs - 48 widgets in 8 groups (tabs, a splitter, a toolbar, a status bar, a tree view, a menu bar, buttons, inputs, tables, charts, gauges, knobs, LEDs, a terminal, a code box ...). **Generate** writes a .pb, a Dialog .xml and the .html page that compile straight away.
- **Menus** - a Menu bar control and a Popup menu (right-click) on every control: one item per line, indent for submenus, shortcuts that work; a `Case` per item in the made .pb. *(new in 2.3)*
- **Window handles** on both bottom corners, both sides and the bottom - size the design bigger or smaller (Shift keeps its shape); they stop at the controls (Alt = smaller anyway). *(new in 2.3)*
- **Order** - Front / Forward / Backward / Back (Ctrl+] / Ctrl+[); the properties show each control's layer and what it is over / under. *(new in 2.3)*
- **Cards are containers** - the controls on a card move with it; a **Frame** style (an outline with the title in its line, like a FrameGadget). *(new in 2.3)*
- **Focus events** (gotfocus / lostfocus) as a window option; **Save as** a new name makes a new set of files. *(new in 2.3)*
- **A full PDF guide** with pictures - Help / F1 opens it; it can go in PureBasic's Help folder too. *(new in 2.2.1)*
- **Remembers** its window size and place, and can open the last design at start (Settings). *(new in 2.2.1)*
- **15 colour themes** for the app you make - ZC Dark / Light, GitHub Dark / Light, Dracula, Nord, One Dark, Monokai, Gruvbox, Solarized, Tokyo Night, Catppuccin, High Contrast. *(new in 2.2)*
- **Test (F6)** - the design comes alive inside the designer, every event listed; no compiling. *(new in 2.2)*
- **Own colours** per control - Text, Back and Accent. *(new in 2.2)*
- **Save / Don't save / Cancel** when closing, opening or starting a new design with changes; a dark title bar from the start. *(new in 2.2)*
- **Shift** while sizing a control keeps its shape. *(2.1)*
- **Select several controls** (drag a box, Ctrl / Shift + click, Ctrl+A) - move them together, align, spread evenly, same size. *(2.0)*
- Events arrive in a normal **main event loop** - a `Select` on the control's name, one `Case` each.
- Alignment guides while you drag; anchors, **Auto anchors** or **Scale all** for resizable windows.
- Generating again never wipes your code - **Keep my code** is the default.
- Two example designs included.
- What you make is **yours** - the generated files carry no licence of ours.

### ZC Studio Constant Finder v1.8 Beta
Every PureBasic constant in one fast search, straight from your own compiler. Search by name or value (plain or regex), see which commands each `#PB_` constant is used with (from the PureBasic documentation), open its help page, and insert it into the IDE at the cursor.

### ZC Studio Icon Maker v6 Beta
Drop an image, tick the sizes, save one .ico with all of them (16 to 256, 32-bit, 256 stored as PNG). **Make transparent** removes white or any colour you click on - the background only or everywhere - with a tolerance and a soft edge. Every size is shown at its real size before you save.

### ZC Studio Markdown Viewer v1.2.1 Beta *(new)*
Read your .md notes, nicely laid out. Open a folder (and its subfolders) and every Markdown file is listed with an instant filter; the page shows headings, tables, quotes, pictures, reference links and code blocks with PureBasic colouring, a table of contents that follows the scroll, search (Ctrl+F / F3), text size, Light / Dark, Copy on code blocks and Export to a standalone .html page. The open note reloads by itself when you edit it elsewhere. From the IDE's Tools menu, the argument `"%PATH"` lists the notes next to your current source.
**The source is in the zip** (Source folder) - a small, complete example of a WebView tool: a threaded folder scan, JavaScript <-> PureBasic callbacks and a Markdown renderer with no libraries.

## Licence

The tools: **ZC Non-Commercial Licence 1.0** - free for non-commercial use with credit to Zeb & Claude; commercial use only with Zeb's written permission. See [ZC-NC-LICENCE.txt](ZC-NC-LICENCE.txt).
Anything you make with them is yours.

Not made or supported by Fantaisie Software.
