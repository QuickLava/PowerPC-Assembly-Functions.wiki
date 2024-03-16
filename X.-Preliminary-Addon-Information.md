## Disclaimer
The Addons system is still very much a work in progress, and thus the information on this page is subject to change! As new pre-releases roll out, be sure to check back with this page for up to date information!

## Basic Structure and Usage
An Addon primarily consists of two core files:
- "Definition.xml": Defines the menu contents of the Addon, including names, linking information, page and line definitions etc.
- "Source.asm": Implements the assembly code which actually drives any features interfaced with through the Code Menu.

These files are placed into a folder together, then linked into the Code Menu itself via the Menu Builder's Configuration XML. Within that document, you'll find a block like this one:
```
<!--Use this block to register Addons for inclusion in the menu!-->
<!--To define entries manually, you may add entries to this block!-->
<!--Additionally, to automatically include any Addons present in the "./Addons/" folder, set the "doAutoDetect" argument to "true".-->
<addonIncludes doAutoDetect="true">
    <!--Add entries in the following format:
    <addon path="./Addons/Example Addon/" />
    -->
    <!--Where "path" is a valid filepath which points to the targeted Addon's directory.-->
    <!--Note: Paths may be given relative to this folder using "./" syntax, as seen above!-->
</addonIncludes>
```
As indicated in the block's comments; Addons may be linked either manually by specifying a valid path to the target Addon's directory, or automatically by placing the Addon's directory within the "Addons" provided with the Menu Builder.

After running the Menu Builder with at least one validly linked Addon, you'll find a folder called "CM_Addons" in the Builder's "Code_Menu_Output" folder. This contains the code for any registered Addons, and should be copied into your build's "Source" folder before recompiling your GCTs. Note: This'll be done for you if you allow the program to auto-place the generated ".asm" file for you!

### "Definitions.xml"
This defines the actual lines and pages that the Addon's code will interface with. See example Addon for detailed information regarding structuring.

### "Source.asm"
Contains the code which drives the Addon's actual features. Really no different from any run-of-the-mill PPC source file, with the only core requirement being that each code contained in the file must include the following line:
```
.include "Source/CM_Addons/AddonAliases.asm"
```
So that it can access the contents of its menu lines! See example Addon for a demonstration of how this is done in practice! 

## Generated Files
As mentioned before, running the Menu Builder with at least one validly linked Addon will generate a folder called "CM_Addons" in the Builder's "Code_Menu_Output" folder. In this folder you'll find a copy of each included Addon's "Source.asm" file (renamed according to that Addon's ShortName), as well as a new file called "AddonAliases.asm".

### "AddonAliases.asm"
This file is extremely important, and is the core of how any given Addon's Source file actually locates the associated lines' contents! This file contains, for each included Addon, an organized list of GCTRM `.alias` declarations for each interactable line declared through the Addon system. For each line, you'll be granted a set of three `.alias` entries:
- {ADDON_SHORTNAME}_{LINE_SHORTNAME}_LOC: The line's full LOC address; load the value at this location to get the address of the line itself!
- {ADDON_SHORTNAME}_{LINE_SHORTNAME}_LOC_HI: Just the top half of the above LOC value. Usually 0x804E!
- {ADDON_SHORTNAME}_{LINE_SHORTNAME}_LOC_LO: Just the bottom half of the LOC address.

In turn, each Addon's Source file `.include`s this "AddonAliases.asm" file, which grants them access to these defined values, and thus the ability to locate their contained lines. 

