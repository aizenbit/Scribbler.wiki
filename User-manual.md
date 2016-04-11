#User Manual [**en**|[ru](https://github.com/aizenbit/Scribbler/wiki/Руководство-пользователя)]

====
Scribbler allows you to make handwritten text from a typed in text by simulating your own handwriting. It can be used to design invitations, greetings and inscriptions of celebrations. However, Scribbler is designed to generate large amounts of text, not only short inscriptions, so it can also be used for writing handwritten letters. It takes the characters that you have prepared beforehand in a graphical editor, and places them on a sheet, which you can then save and print. If you can not or do not want create your own font, you can use the default one.

![How it works](https://cloud.githubusercontent.com/assets/5664923/13682545/452ed660-e713-11e5-9f32-57b19f3fcbbc.PNG)

###How to:

1. Draw the characters in any vector editor with the freehand tool and save them in SVG format. It is better to name your files meaningfully because it greatly simplifies uploading files to the editor. Add the prefix "UP_" to the names of images with uppercase letters. Here are some examples of correct naming of images: a.svg, a_1.svg, a_2.svg, a3.svg, UP_A.svg, UP_B_1.svg, UP_B_2.svg, ..svg, !.svg, colon.svg, less.svg.
2. Put them all in any folder. 
3. Use the font editor to create a new font file in the same folder, where the SVG-files locates.
4. Try to upload images automatically via font editor, or upload them, manually specifying which image belongs to which character.
5. Set the points of connection with nearby letters, line height and character width.
6. Go to preferences and set the Scribbler's output up as you want.
7. Convert text to handwritten using your font. You can now save or print the result.

To make it clearer, here is the font editor:

![Font Editor](https://cloud.githubusercontent.com/assets/5664923/14422678/b25fea40-ffe0-11e5-9d77-ee01e388094c.PNG)

And there are different output settings:

![Preferences](https://cloud.githubusercontent.com/assets/5664923/14422683/b584f58a-ffe0-11e5-8c2f-5c393a7b0489.PNG)

###Shortcuts:
####In the main window:
* **Ctrl + R** - Convert to handwritten
* **Ctrl + P** - Print
* **Ctrl + S** - Save
* **Ctrl + →** - Next Sheet
* **Ctrl + ←** - Previous sheet

####In the font editor:
* **Alt + 1** - Set the connection point with the previous letter
* **Alt + 2** - Set the connection point with the next letter
* **Alt + 3** - Set the row height and the width of the letter