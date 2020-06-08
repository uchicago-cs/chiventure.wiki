As libzip and json-c aren't installed on the CSIL machines, linking these libraries is different from linking other libraries Chiventure has that are installed to the system directory (such as Criterion, LibYAML, etc.).

Right now, a workaround is to checkout this repositories and then point pCMake to the local folders that will be stored in your home directory on the CSIL machines. This document will describe how to achieve the local library linking process.

**Step 1**: Set up a directory to store your installations in