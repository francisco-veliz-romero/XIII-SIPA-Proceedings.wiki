# Proceeding's inner documents (keynotes, abstracts, etc.)

## Steps prior to writing a document

Before starting to write the documents inside the proceedings, there are some codes it could be useful to take into account.

### TexWorks helper

If you also have the program **TexWorks**, placing this code in the **.tex** file can allow you to identify the specific documents you're working with.

The "wrap" environment hides everything inside it, without needing to remove it form the file

``` tex
\begin{wrap}
    \chapter{Identifier}
\end{wrap}
```

### Bibliography

The biblatex "*refsection*" environment allows you to write the specific references of the inner document you're working with. You only need to write everything, including the "\\printbibliography" inside the aforementioned environment.

Don't forget to add "\\parshape 0" to force the references to be inside the text margins

``` tex
\begin{refsection}
  Anything you want to write with specific references
\end{refsection}
```

Also, depending on how you want the inner document's sections to appear, there are different tools you can work with:

``` tex
\parshape 0
\printbibliography[heading={subbibintoc,misubseccion}]
```

The "*subbibintoc*" option allows you to print the Bibliography name in TOC, while the "*misubseccion*" option hides the Bibliography title from TOC

**Figure 8.** Bibliography's title shown in TOC

<p align="center">
<img width="583" height="227" alt="referencias - subbibintoc" src="https://github.com/user-attachments/assets/d03541d2-567e-425d-95d0-530000cdbaf5" />
<p/>

*Note.* The document from Gonzalez-Montelongo has the option of "*misubseccion*", while the document from López-López has the "*subbibintoc*" option.

<br/>
Although unused in this proceedings document, its possible to change the way the references are printed in the document.

The option "*env=numberedbibliography*" numbers the bibliography but doesn't affect the content order, in order to get a natbib-numbered-like bibliography, you'll have to load the cites inside a \\newrefcontext environment.

If you're using only the \\nocite command, you can place it after the environment, but if it's an ordinary document with cite commands, you'll have to place it at the beginning of the document.

With this option, you'll need to compile the document from scratch (remove log and other files) for the references to appear. Likewise, if you make any changes in the **.bib** file, you'll also need to compile the document from scratch (remove log and other files).

<table align="center">
<tr>
<th>Numbered but ordered Bibliography</th>
<th>Numbered and unordered Bibliography</th>
</tr>
<tr>
<td><pre><code>\parshape 0
\printbibliography[env=numberedbibliography]</code></pre></td>
<td><pre><code>\newrefcontext[sorting=none]
\parshape 0
\printbibliography[env=numberedbibliography]
\endrefcontext</code></pre></td>
</tr>
</table>

**Figure 9.** Unordered and Ordered numbered references.

<p align="center">
<img width="905" height="368" src="https://github.com/user-attachments/assets/6d868e7b-6089-4318-8036-c8ce5b1c0d88" />
<img width="889" height="400" src="https://github.com/user-attachments/assets/34d4fb9e-a487-4d78-9f5b-f2827e657739" />
<p/>

*Note.* The references in the upper image (inside the "*newrefcontext*" environment) are numbered and placed as the text cited them, while the references in the lower image are numbered but ordered based on author’s name, date and work’s title.

## Document's writing

Once you've decided how you're going to write the inner document and the main formats, the time comes to write the inner documents on the proceedings.

### Document's main information (header)

The document's main information can be filled using the following commands. Although some of the commands can be omitted based on the Header Customization you've selected.

- **\\abbrevnombs** and **\\nombsec** can be filled or omitted depending on what option you choose for the header's title

- **\\tocauthor:** prints the name as you write it on it in the TOC under the work's title, the dotted line and page number is printed alongside the name.

- **\\author:** Prints the author or authors names in the text, all the names are going to be printed on the same line unless you declare a row change (\\\\ or \\newline).

- **\\affiliation:** Prints the author or authors affiliations

- **\\corresponding{**Aditional text**}{**email**}:** Prints the email and any additional text you want. The code prints automatically an space between the text and the email. If for some reason you have to write multiple mails, you can use the function

  ``` tex
  \href{mailto:example@gmail.com}{\nolinkurl{example@gmail.com}}
  ```

- **\\title:** Prints the work's title

``` tex
\cero
\abbrevnombs{Véliz-Romero}{Francsico}{Gerardo}{}
\nombsec{Custom section's title}
\tocauthor{Véliz-Romero, Francisco Gerardo}
\author{%
    Véliz-Romero Francisco Gerardo \textsuperscript{1} \orcidlink{0000-0001-9236-890X} *.,
    Véliz-Romero Francisco Gerardo \textsuperscript{2} \orcidlink{0000-0001-9236-890X}.,
}
\affiliation{%
    \textsuperscript{1} Universidad Autónoma Agraria Antonio Narro.,
    \textsuperscript{2} Universidad Juárez del Estado de Durango
}
\corresponding{* Correspondence author}{example@gmail.com}
\title{Work's title}

\maketitle
```

**Figure 10.** Proceedings' inner document's header

<p align="center">
<img width="620" height="232" alt="inner document - header" src="https://github.com/user-attachments/assets/f8f9ef60-48c5-4c6c-a8a9-e0d285632804" />
<p/>

<br/><br/>
The header is supposed to work without affiliations and correspondence author's mail, however, any printing error can be easily solver with a "\\vspace{-.5cm}" before the abstract

If you're interested in how to print the document's title without some of its parts, or how to remove specific things like the author's name or the title from TOC, see the following section

### Document's abstract and keywords

Currently, two types of abstracts and keywords environment are declared in the document. One is in Spanish and the other is in English. However, they are quite simple to configure, so you can easily create another or modify one them.

<table align="center">
<tr>
<td><pre><code>\begin{resumen}
  Text
\end{resumen}
\pclave{key, words}</code></pre></td>
<td><pre><code>\begin{abstract}
  Text
\end{abstract}
\keywords{key, words}</code></pre></td>
</tr>
</table>

The words inside the keywords environment are separated by comma, and doesn't have any actual limit. Though it's not recommended to print more than 10 words

### Tables

The table environment used in this proceedings have special centered cells in which you can configure the width:

``` tex
\begin{table}[H]
    \caption{Caption}
    \label{tab:table 1}
    \begin{adjustbox}{center}
        \resizebox{\textwidth}{!}{
            \begin{tabular}{@{}%
                C{0.2\textwidth}
                C{0.2\textwidth}
                C{0.25\textwidth}
                C{0.35\textwidth}%
                @{}}
                \hline
                \textbf{Column 1} & \textbf{Column 2} & \textbf{Column 3} & \textbf{Column 4} \\
                \hline
                Text & Text & Text & Text \\
                Text & Text & Text & Text \\
                \hline
            \end{tabular}
        }
    \end{adjustbox}
\end{table}
```

In this specific table, the *adjustbox* and *resizebox* commands were employed to re-scale the table and center it with respect the text, the **C{width}** reate columns of specific width, in which the text is centered both horizontally and vertically.

The table caption name can be changed using the code:

``` tex
\renewcommand{\tablename}{Table}
```

### Figures

The figures in this proceedings didn't have any changes, although it's possible to add footnotes to them via the following code:

``` tex
\begin{englishfigure}[H]
    \caption{Figure Title}
    \label{fig:figure 1}
    \centering
    \begin{adjustbox}{center}
        \begin{minipage}{\textwidth}
            \includegraphics[width=\textwidth]{figure}
            {\footnotesize \textit{Note.} This is a figure's footnote.\par}
        \end{minipage}
    \end{adjustbox}
\end{englishfigure}
```

You can also include sub-figures using the *subcaptionbox* environment:

``` tex
\begin{figure}[t!]
    %\centering
    \caption{Caption}~\label{fig:figure label}
    \hbox to \textwidth{%
        \hfill
        \subcaptionbox{Sub-figure caption~\label{fig:subfigure label}}%
        {\includegraphics[width=.48\textwidth, height=.35\textwidth]{image}}%
        \hspace{0.019\textwidth}%
        \subcaptionbox{Sub-figure caption~\label{fig:subfigure label}}%
        {\includegraphics[width=.5\textwidth, height=.35\textwidth]{image}}%
        \hfill
    }
    \vspace{1mm}
    \hbox to \textwidth{%
        \hfill
        \subcaptionbox{Big sub-figure caption~\label{fig:subfigure label}}%
        {\includegraphics[width=\textwidth]{image}}%
        \hfill
    }
\end{figure}
```

However, in the case of figures, it seems that Babel package disables or prevents the caption name change, so the only way it to force it is to create another figure environment:

``` tex
\begin{englishfigure}[H]
    \caption{Figure Title}
    \label{fig:figure 1}
    \includegraphics[width=\textwidth]{figure}
\end{englishfigure}
```

## Add images to the document

This LaTeX template has four specific commands to include images within the text, which can be used to show the viewers specific moments that occurred during the event or congress to which the proceedings belong.

The *rightimage* and *leftimage* functions allows you to print an image next to a text, and are delcared with the following entries:

- **image minipage width** and **text minipage width:** Sets the width of the space where the image and the text are going to be printed, it can be filled with values between 0 and 1, as it's declared with respect the text width

- **height:** Sets the image height in cm

- **width:** Sets the image width, it can be filled with values between 0 and 1, as it's declared with respect the line width.

``` tex
\rightimage{image minipage width}{image}{height}{width}{text minipage width}{Text}

\leftimage{image minipage width}{image}{height}{width}{text minipage width}{Text}
```

**Figure 11.** Right and Left images functions

<p align="center">
<img width="491" height="385" alt="images - 1 y 2" src="https://github.com/user-attachments/assets/51ad1dd7-1909-40c0-acce-3ed43c56eeef" />
<p/>

<br/><br/>
The *images* and *bigimage* functions allows you to print two images side by side and a big image in the text, and they are declared with the following entries:

- **minipage width:** Sets the width of the space where the images are going to be printed, it can be filled with values between 0 and 1, as it's declared with respect the text width

- **height:** Sets the image height in cm

- **width:** Sets the image width, it can be filled with values between 0 and 1, as it's declared with respect the line width

In the case off *bigimage*, the image width is declared with respect the text width

``` tex
\images{minipage width}{image}{height}{width}{minipage width}{image}{height}{width}

\bigimage{image}{height}{width}
```

**Figure 12.** Two image and centered image environments

<p align="center">
<img width="487" height="401" alt="images - 3 y gen" src="https://github.com/user-attachments/assets/97f5330f-b003-4adb-8860-0d000fe35e7a" />
<p/>