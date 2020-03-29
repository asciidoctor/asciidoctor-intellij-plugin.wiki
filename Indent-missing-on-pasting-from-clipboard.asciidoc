When pasting content from a clipboard to the AsciiDoc file, the indent (spaces at the beginning of the line) might get lost.

When pasting the contents from the clipboard to a source code block, the indent will be preserved.

When pasting contents to a different area, the indent (spaces at the beginning of the line) will still be lost. This is due to the "Reformat on paste" option enabled by JetBrains as standard. The behavior can be changed here in the settings "Editor > Smart Keys" (see screenshot below).

Removing spaces from the beginning of a line should not lead to a different rendered output.
If the plugin removes spaces from the beginning of the line and this leads to a differently formatted output, please raise an issue with this plugin, as this indicates an error in this plugin's formatter.

image::https://user-images.githubusercontent.com/3957921/77860100-92b99a80-720d-11ea-9f17-945c1b1e8ede.png[]

