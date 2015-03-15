Welcome to the gEDA_Symbols wiki!
# How to Globalize Custom gEDA Symbols
The custom gEDA symbol library can be placed in any directory, and requires no permission restrictions. To globally access these symbols in the gEDA Schematic Editor enter the .gEDA located in your home directory (NOTE: This is a hidden directory, so it will not appear with ls or ll). Now edit the gafrc file and add the line '(component-library "THE PATH TO THE CUSTOM gEDA Symbols")' [remove the 's]. <br>

EXAMPLE: <br>
My custom gEDA Symbol library is located at "~/gEDA_Component_Library". Therefore the line in ~/.gEDA/gafrc file is: (component-library "${HOME}/gEDA_Component_Library")
<br>
<br>
To confirm that this has worked, open gEDA Schematic Editor and on the text window one of the lines should read: Read user config file [/home/-YOUR USER NAME-/.gEDA/gafrc]  

#More Questions Regarding gEDA?
Checkout the FAQ on gEDA's [website](http://wiki.geda-project.org/geda:faq-gschem).
