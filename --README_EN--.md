# **--README\_EN--**

##### ====================================================================



##### **How to use "PSD Layer Viewer" (hereinafter referred to as "this application").**

\----------------------------------------------------------------------------------------------------

###### **【Supported File Formats】**

.psd / .psb



###### **【Loading Files】**

Drag and drop any PSD/PSB file, or click the "Open" button in the upper left to select and open a file.



###### **【Editing Layers】**

Select the layers you want to show/hide using the tree view, checkboxes, or radio buttons on the left side of the screen.



###### **【Saving as PNG】**

Export the image as a PNG file to any desired location by clicking the export button in the upper left.



###### **【Favorites Settings】**

Save a preset using the save button in the lower left, load it using the load button, or delete it using the delete button. You can also export all registered favorites as PNG files at once.



###### **【Expanding/Collapsing Files】**

Expand all layers using the expand-all button in the upper left. Collapse all layers using the collapse-all button.



###### **【Special Layer Syntax】**

**\*(Prefix)**: Exclusive selection (Radio button) -> Only one layer with an asterisk in the same group will be active at a time.

Example) \*Smile, \*Angry



**!(Prefix)**: Forced display (Lock) -> Always stays visible and disables user toggling. Combining with an asterisk (!\* or \*!) sets it as the default initial selection.

Example) !Body, !\*Default Eyebrows



**:flipx / :flipy / :flipxy**: Layer-level flipping -> Flips only that specific layer (or folder) horizontally/vertically. (The syntax is automatically hidden in the UI.)

Example) Accessory:flipx



###### **【Keyboard Shortcuts】**

\----------------------------------------------------------------------------------------------------

**・Ctrl + O : Open file**

**・Ctrl + S : Export image**

**・Ctrl + C : Copy to clipboard**

**・Ctrl + Z / Y : Undo / Redo**

**・Ctrl + 0 (including Numpad) : Fit view to window**

**・Ctrl + 1 : Actual size (100%)**





##### **Terms of Use \& Disclaimer**

\----------------------------------------------------------------------------------------------------

###### **【Terms of Use】**

1\. This application is free to use for both personal and commercial purposes.



2\. Unauthorized reproduction, redistribution, sale, modification, or reverse engineering of this application (executable files, source code, bundled files, etc.) is strictly prohibited under any circumstances.



3\. These terms are subject to change without notice.



###### **【Disclaimer】**

1\. The creator assumes no responsibility for any damages or losses (including data corruption or loss) arising from the use of this application. Use at your own risk.



2\. The creator is under no obligation to provide warranties, support, or bug fixes for this application.





##### **Open Source Libraries \& Credits**

\----------------------------------------------------------------------------------------------------

This application uses the following open-source libraries. Deep thanks to all their respective authors.



**Janome                  0.5.0      Apache Software License**

**PyYAML                  6.0.3      MIT License**

**Pygments                2.21.0     BSD-2-Clause**

**customtkinter           6.0.0      MIT License**

**pillow                  13.0.0     MIT-CMU**

**psd-tools               1.26.1     MIT**

**tkinterdnd2             0.7.0      MIT License**



Full license texts are available in THIRD\_PARTY\_LICENSES.txt.



##### **Version History**

\----------------------------------------------------------------------------------------------------

2026/11/17 ---- V1.0.0

