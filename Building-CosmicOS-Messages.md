Hello good evening and welcome to the build system from beyond the moon.
This document assumes you made it through all the hurdles of building the
CosmicOS repo (see [README](https://github.com/paulfitz/cosmicos/blob/master/README.md#dependencies))
and are now interested in understanding how it works in order to change it.

# Message assembly

The message is assembled from parts.  The parts are listed in `src/README.cmake`, which looks like this:

```
set(COSMIC_DEPENDS
  COS_License
  COS_Intro
  COS_Compare
  COS_NotLogic
  COS_Unary
  ...)
```

The message is constructed by going through each of these in order and finding a matching file in the `src` directory.  For example, take `COS_Compare`.  In the `src` directory, we look for any file called `COS_Compare.*`.  We find (at the time of writing) `Cos_Compare.js`, a `.js` file.  Different parts of the message are assembled using different languages or notations.  To see what will happen `.js` file, we look in `transform/cmake/convert_js.cmake`:
```
...
execute_process(COMMAND node ${base}/${in} OUTPUT_FILE ${out} RESULT_VARIABLE result)
...
```
So basically we just run the file using `node` and store the output to append it directly to the message.
The same is true for `*.pl` files.  `*.java` files get compiled by `javac`, and then have their byte-code
inserted into the message (there's a minimal interpreter described within the message).  `*.scm` files
are copied directly into the message without any processing - this was me being lazy, using the `.scm`
extension cued my editor to do basically the right syntax highlighting and parenthesis matching.
`*.gate` files are circuit descriptions that get compiled into a few representations.


