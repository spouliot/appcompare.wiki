You can run existing tools or scripts to help you identify the
differences between the two app bundles.

First select the files to compare. The selected line must have
two files to be compared.

![screenshot 1](dct1.png)

Next press `CTRL+T` to show the analyzer dialog.

Type the name of the tool (e.g. `otool`, `nm`, `strings`) inside
`Tool Executable` and the optional arguments inside `Arguments`.

By default the output is sorted alphabetically. You can disable
this by unchecking the `Sort` checkbox.

![screenshot 2](dct2.png)

Select (or click) on `Open...` to run the tool, on both files,
then run `diff -u` on their respective output. The application
associated with `.diff` will be opened with the result.

Alternatively you can select `Gist...` which will also run the
tool and then create a private gist and open your default web
browser to display it.

## Examples

* See the differences between the strings embedded in both files with
`strings`, no argument, and sorting the output files.

* See the differences between the linked libraries of both files with
`otool`, `-L` for argument and sorting the output files.

* See the differences between the global (exported) symbols of both files
with `nm`, `-g` for arguments. Sorting is not required since the tool
already output the symbols alphabetically.

* For `Info.plist` files, which are (should) be in binary format you
can use the tool `/usr/libexec/PlistBuddy` and `-c print` to see a 
textual diff of the contents.
