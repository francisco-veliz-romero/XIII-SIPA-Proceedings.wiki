# How to bypass the proceedings' TOC and bookmark's rules

The proceedings' template was created in order to follow a determined TOC and bookmark format. However, we are all aware that there might be some occasions where it might be necessary to overrule the main format's rules.

This section was specifically created to show how you can bypass the TOC and bookmark format in the proceedings; however, given that these codes were employed in a very specific chapter of the document, there could be some places or codes that could clash with them.

## Add a different TOC, document and bookmark content for the same entry

The following function uses the "\\texorpdfstring" function to print different content in the bookmark and TOC, while the "\\mychaptertwo" code prints a different content in the document and TOC:

``` tex
\mychaptertwo{\texorpdfstring{TOC text}{Bookmark text}}{Document text}
```

## Add a section title that behaves as a chapter one

If for some reason you need a inner document title being shown up as a chapter title in TOC, you can use the following code:

``` tex
\cftsetindents{section}{0.5cm}{2cm}
\phantomsection
\cftaddtitleline{toc}{section*}{%
    \hspace{0.49cm}\textbf{\MakeUppercase{Title}}\vspace{-2.5mm}%
}{}
\cftsetindents{section}{1.5cm}{2cm}
```

This code alters the indent for the section title to mask it as a chapter, and restores the indentation for the following entries. Moreover, it removes the page number and adds a "\\vspace" after the title to allows you to print an author name for the entry.

## Add only an author's name in TOC

Although this code works as an additional line for the code above, you can actually use it to print only an Author's name in the text and TOC – altogether with it's affiliation and email – while reducing the space to place it under the title, and mask it as an ordinary document's header in the proceedings:

``` tex
\phantomsection
\pdfbookmark[0]{\MakeUppercase{Bookmark title}}{}
\section*{\MakeUppercase{Title}}

\vspace{-0.2cm}
\tocauthor{Ma. Guadalupe Calderón Leyva}
\author{%
    Ma. Guadalupe Calderón Leyva
}
\affiliation{%
    Jefa del postgrado en Ciencias en Producción Agropecuaria
}
\corresponding{}{}
\title{\vspace{-5mm}}

\begingroup
\authorbookmarkfalse
\maketitle
\endgroup
```

As you can see, you need to add two different "\\vspace" functions, given that the TOC entries have a different in-line length than the document's text.

The "\\pdfbookmark[0]{**bookmark text**}{}" function allows you to print a chapter bookmark different.

The "\\authorbookmarkfalse" function prevents "\\maketitle" to print a bookmark

## Add a numbered section title without author

If you want to add only a title in the document and TOC without an author, the following code can help you to do that:

``` tex
\phantomsection
\section*{Title}
\addcontentsline{toc}{section}{\hspace{-0.1cm}\texorpdfstring{\MakeUppercase{TOC Title}}{\MakeUppercase{Bookmark Title}}}
\vspace{1.5cm}
```

The code adds the title both as a bookmark and in TOC

Don't forget to add a "\\phantomsection" before every "\\addcontentsline" to allow TOC jump to that specific line.

## Add the author's name as a bookmark instead of it's work title

The proceedings places the author's work as a bookmark instead of it's name. However, if you want to print it's name instead of the title, all you need to do is change the following lines in the **sipa-documents.sty** file:

``` tex
\addcontentsline{toc}{chapterwithsub}{%
  \texorpdfstring{\textit{\@tocauthor}}{\MakeUppercase{\@title}}%
}%
```

For the following lines:

``` tex
\addcontentsline{toc}{chapterwithsub}{%
  \texorpdfstring{\textit{\@tocauthor}}{\MakeUppercase{\@tocauthor}}%
}%
```