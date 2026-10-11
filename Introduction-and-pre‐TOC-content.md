# Introduction and pre-TOC content

## Include pre-content pdfs

The introduction part serves to place the committees established to organize the congress or event to which the proceedings belongs to.

You can include **.pdf** documents with the command:

``` tex
{\hoffset=0pt
\includepdf[fitpaper=true,pages=-,width=\paperwidth]{pdf link}
}
```

The "\\hoffset=0pt" is highly important here, given that the cover's geometry is set to "-0.5in". So, if you don't add it, it'll place the pdf to the right page side and will leave a white line.

Once you've included all the pdf content that will be placed between the cover and sub-cover pages and the rest of the proceedings, you can declare the document's inner geometry and format with:

``` tex
\bookbodygeometry
\pagenumbering{roman}
\pagestyle{preindex}
\setcounter{page}{number of page you'll start with}
```

Those line will turn automatically the page numbers into Arabic ones, and will change the page style for the "preindex" one.

## Organizing committee

You can place the main "Organization Chart", consisting of a small number of names inside an horizontally-centered environment with the following code:

``` tex
\vspace*{\fill}
\begin{center}
    \fontsize{13}{16}\selectfont
    
    \textbf{CEO}
    
    Name
    
    \textbf{Regional CEO}
    
    Name
    
\end{center}
\vspace*{\fill}
```

Or a two column "Organization Chart", with the possibility to include a main title and subtitle centered with respect the page before the columns content

``` tex
\makebox[\textwidth][c]{%
\begin{minipage}{1.1\textwidth}
\begin{multicols}{2}
[\subseccion{Main title}\vspace{.3cm}\subtitulos{Main subtitle}\vspace*{.5cm}]
\centering
Lic. Francisco Gerardo Véliz

Name

Name

Name

X

Lic. Francisco Gerardo Véliz
\end{multicols}
\end{minipage}
}
```

Or a simple two column environment where you can also include subtitles inside the text

``` tex
\makebox[\textwidth][c]{%
\begin{minipage}{1.1\textwidth}
\begin{multicols}{2}
[\subseccion{Comités}\vspace*{1cm}]
\centering
\vspace*{-.8cm}
\subtitulos{Proceeding's editor committee}
Lic. Francisco Gerardo Véliz

\subtitulos{Other committee}
Lic. Francisco Gerardo Véliz

Lic. Francisco Gerardo Véliz
\subtitulos{Colaborators}
Lic. Francisco Gerardo Véliz

Lic. Francisco Gerardo Véliz
\end{multicols}
\end{minipage}
}
```

## keynote lectures' and Discussion semblance boxes

The semblance boxes for keynote lectures and the discussion members in this proceedings are all based on the same code. The sole difference is that keynote lecture boxes have a small place where you can place the Author's organization logo.

But before filling it, the following codes print the Orcid, Researchgate and Scholar Google Profile logos with the hyperlink to the author's profile, and will be shown in the boxes as {Orcid}, {Researchgate} and {Google Scholar}.

``` tex
\href{https://scholar.google.com/citations?user=Author's identifier}{\aiGoogleScholar}
\href{https://www.researchgate.net/profile/Author's identifier}{\aiResearchGate}
\href{https://orcid.org/Author's identifier}{\aiOrcid}
```

### Document's keynote lecture boxes

In order to fill the Keynote lecture's semblance box originally used in the proceedings document, you can use the code in the following code:

Inside this code you can write multiple Author's information such as:

- **\\bandera:** If you leave this place in blank it wont print anything, so don't worry. This function works with the wordflags package (<https://ctan.org/pkg/worldflags>)

- **\\confname:** It prints the author's name, although you should avoid extremely long names

- **\\confsch**: The author's school or workplace it comes from

- **\\conffac:** If necessary, you can write the faculty or satellite work location

- **\\confjob:** The author's job. Moreover, in this place you can also write the author's {Orcid}, {Researchgate} or {Scholar Google} identifier, alongside the lint to the conference/discussion video available online, or any other thing you may think it could be necessary to place

- **\\confimgone:** A picture of the author, preferably in a height-shorter 3:4 format

- **\\confimgtwo:** The workplace/faculty/school logo, preferably an image that matches the logo, leaving as little white space as possible at the side edges

- **\\conftext{**1**}{**2**}{**3**}:** the conftext allows you to print the author's semblance or whatever you want in the box, and the numbers inside the **{}** are the lines which are going to be cut to allow the images to be seen. Inside the **{1}** you can write the number of lines that the logo spans, inside the **{2}** you can place the remaining number of lines that the author's image spans. The **{3}**, it's a wild cart that restores the text line format, so it's Ok if you simply leave **1** on it.

``` tex
\bandera{Wordflags identifier}
\confname{Dra. Cristina González Montelongo}
\confsch{Universidad de La Laguna}
\conffac{Facultad de Ciencias Químcias}
\confjob{Profesora e investigadora\, {Orcid}/{Researchgate}{Scholar Google}\, \href{video link}{\faTv}}
\confimgone{images/speakers/Author}
\confimgtwo{images/speakers/logo}
\conftext{4}{3}{1}{%
    Text.%
}

\conference
```

#### Bug solving

However, it seems that the first box has a bug where it places the text too low with respect the author's picture. For that reason, i used this code to solve it:

``` tex
\conftext{4}{3}{1}{%
  \vspace{-12mm}%
    \raisebox{-4.5mm}{\\}\newline
    El Ing. Romeo Velasco Santiago.%
}
```

Although i couldn't fin a way to solve the bug, the *vspace* and *raisebox* codes allows you to rise the text lines to force the text to be where it should be in the firs place. If you find a way to solve this thing, you can write it in a forum or idk where.

### Discussion's forum semblance boxes

In order to fill the Discussion Forum's semblance box used in the proceedings document you can use the code in the following code:

Inside the code you can write multiple Author's information such as:

- **\\bandera:** If you leave this place in blank it wont print anything, so don't worry. This function works with the wordflags package (<https://ctan.org/pkg/worldflags>)

- **\\confname:** It prints the author's name, although you should avoid extremely long names

- **\\confsch:** The author's school/Faculty/Workplace, in the case of this proceedings i wrote the author's master's degree program

- **\\confimgone:** A picture of the author, preferably in a height-shorter 3:4 format

- **\\conftext{**1**}{**2**}:** the conftext allows you to print the author's semblance or whatever you want in the box, and the numbers inside the **{}** are the lines which are going to be cut to allow the images to be seen. Inside the **{1}** you can write the number of lines that the author's image spans. The **{2}**, it's a wild cart that restores the text line format, so it's Ok if you simply leave **1** on it.

``` tex
\bandera{worlflags code}
\confname{Lic. Francisco Véliz}
\confsch{Maestría en Ciencias en Producción Agropecuaria}
\confimgone{images/semblance/Author's image}
\semblancetext{7}{1}{%
  Text.%
}

\semblance
```

#### Bug solving

However, as it happens in the keynote lectures' semblance boxes, it seems that the first box has a bug where it places the text too low with respect the author's picture. For that reason, i used the same code to solve it:

``` tex
\semblancetext{7}{1}{%
  \vspace{-12mm}%
  \raisebox{-4.5mm}{\\}\newline
  El Ing. Romeo Velasco Santiago.%
}
```

Although i couldn't fin a way to solve the bug, the *vspace* and *raisebox* codes allows to rise the text lines to force the text to be where it should be in the firs place. If you find a way to solve this thing, you can write it in a forum or idk where.