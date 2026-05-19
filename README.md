# beamertheme-avenirnext

A local Beamer theme forked from Metropolis, modified to use Avenir Next instead of Fira Sans.

## Install locally in a project

Copy the contents of this folder into the same folder as your `.tex` file, or place the folder where TeX can find local style files.

Use it in your document with:

```latex
\documentclass[10pt]{beamer}
\usetheme{avenirnext}
```

Compile with **XeLaTeX** or **LuaLaTeX**. pdfLaTeX will not load Avenir Next.

## Important

This package does not include the Avenir Next font file. The font must already be installed on your system. On Windows, install the font first, then restart TeXstudio.

## TeXstudio

`Options -> Configure TeXstudio -> Build -> Default Compiler -> XeLaTeX`
