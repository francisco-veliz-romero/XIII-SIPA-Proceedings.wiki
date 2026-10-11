# Document’s general configurations
## Proceedings' main configurations

The template is fully customizable, and you can rewrite literally everything inside of it.

The functions showed in the following code chart allows you to specify the congress number (*numero*), title (*titulo*), title's abbreviation (*titulocorto*) &mdash; which is going to be printed in the pages' header &mdash; subtitle (*subtitulo*) and date (*fecha*).

``` tex
\numero{}
\titulo{}
\titulocorto{}
\fecha{}
\titulodos{}
```

Moreover, you can also declare the authors, editors, compilers or translators involved in the creation of the document.

It might be preferable to write the authors' names inside a "**{}**" in order to avoid trouble, and the Orcid identifier must be written after a "**,**". Moreover, every author must be separated by "**;**".

As it's evidenced in the example document showed in the GitHub repository, you can leave in blank the Orcid identifier if the author doesn't have one.

``` tex
\authors{
  {Author's name},Orcid identifier;
  {Francisco Véliz},0000-0002-3456-7890;
}
```

The authors' specific job can be changed from "Editores" to anything you want via the **sipa-cover-sub.sty** document.

As it's shown in the follwing "_hypersetup_", the functions "\\eventnumber", "\\eventtile" and "\\eventsubtitle" save the main information of the proceedings, and allows it to be printed in the document's tags. Also, the function "\\eventnumber" was created in order to be able to show the event's number in roman style in the **.pdf** metadata, instead of Arabic numbers.

``` tex
\hypersetup{
    pdftitle={Proceedings of the \eventnumber\space\eventtitle: \eventsubtitle},
    pdfauthor={Author 1; Author 2},
    pdfproducer={LaTeX with TeXworks},
    pdfcreator={Creator},
    pdfcreationdate = {D:20261002},
    pdfmoddate = {D:20260930},
    pdflang = {es-MX},
    pdfsubject = {XIII SIPA},
    pdfkeywords = {XIII; SIPA; proceedings}
}
```

## Customization of header's subtitles

The **pagenblanc** function reads only three options: "yes", "no" and "alone".

The function must be declared on the first line immediately after a "\\newpage" command, so it wont interfere with other header subtitle function.

``` tex
\pagenblanc{}
```

However, once you've declared an option you'll have to fill the corresponding function, or it would cause some trouble.

The header does not delete the corresponding function once it's declared, so if you want to change it in a specific page, you'll have to declare it in the document or place you want to change.

### "yes" option

Selecting "yes" creates a page header with space for a custom subtitle

**Figure 1.** Header with a custom header subtitle

<p align="center">
<img width="800" height="!" alt="pagenblanc yes" src="https://github.com/user-attachments/assets/b8dc3a34-a856-4ec1-a4b4-ddbc742fe6f7" />
</p>

<br/><br/>
<!-- 671-88 -->
The custom title can be declared using the function:<br/><br/>

``` tex
\nombsec{Custom title}
```

This function will print the custom title exactly as you write it inside the **{}**.

### "no" option

Selecting "no" creates a page header with space for the abbreviated name of the main author of the article/keynote/poster or other document showed in the proceedings

**Figure 2.** Header with the author's abbreviated name as a subtitle

<p align="center">
<img width="800" height="!" alt="pagenblanc no" src="https://github.com/user-attachments/assets/8c9367e1-fc7a-41f9-a150-a540caa58e86" />
</p>

<br/><br/>
<!--670-149-->
The abbreviated name can be declared using the function:

``` tex
\abbrevnombs{Surnames}{Name}{Name}{Name}
```

This function accepts hyphenated names such as "NameA-NameB" inside each **{}**, and if you leave blank the **{}** it won't print anything, so feel free to place even a single name on the code. Moreover, the surnames placed in "{Surname}" will be printed without any changes.

### "alone" option

Selecting "alone" creates an empty page header, with only the title of the part in which the page is located

**Figure 3.** Header without a custom header subtitle

<p align="center">
<img width="800" height="!" alt="pagenblanc alone" src="https://github.com/user-attachments/assets/f138644c-ccaf-4f96-8943-917a0fa74bdf" />
</p>

<!--677-91-->
_Note:_ It seems that this option is highly sensible to previously undefined "yes" and "no" headers' subtitles from the pages before, so be careful

## Part and Chapter titles in single pages

Parts are configured to start in a single page, although it's recommended to place a "\\newpage" after the command in order to avoid trouble with page links in TOC

On the other hand, in order to place a Chapter in a single page, you can use the custom functions:

``` tex
\mychapter{Chapter title}
\mychaptertwo{Chapter title in TOC}{Chapter title in the document}
```

**Figure 4.** Chapter and Part pages in single-page format

<p align="center">
<img width="800" height="!" alt="custom chapter" src="https://github.com/user-attachments/assets/28c386fb-861e-4a88-b87f-1b045259d99c" />
</p>

## Page inner titles

Aside from the Part and Chapter titles, you can declare two additional main titles that will be placed centered with respect the text area

### Main centered page title

The page main title (*subseccion*) serves to place an inner centered title that you can use to declare things such as the "Committees" or "Organization chart" of the proceedings

``` tex
\subseccion{prólogo}
```

**Figure 5.** Page main title printed at the beginning of the page

<p align="center">
<img width="486" height="148" alt="pagina - titulos" src="https://github.com/user-attachments/assets/cf2bae8d-39b5-4a04-9a27-0564fed3a9f7" />
</p>

<br/><br/>
The title is centered between two rules that extend to the page's or minipage's width, so be careful in what you declare it

### Main centered page subtitle

The page subtitle (*subtitulos*) serves to place an inner centered subtitle that you can use to declare things such as the "Proceedings editorial committee" or "Posters Evaluation Committee" related to the proceedings

``` tex
\subtitulos{Presidente organizador}
```

**Figure 6.** Page subtitle printed inside a columns environment

<p align="center">
<img width="275" height="160" alt="pagina - subtitulos" src="https://github.com/user-attachments/assets/c117dc96-5ebc-4397-9ce2-3e6bddfd9843" />
</p>

<br/><br/>
In this subtitle, the rule is set to be half of the main text area, and the font size is lower than the main title

## Bookmarks for Browser and Viewer TOCS

Given that, although all the titles of the inner documents are written in section format they are still read as chapter in the Browser and Viewer TOCS, it's necessary to change their bookmark format in order to fix their position in the browser's and viewer's TOC

This change can be performed via the "*browserSubsections*" environment:

``` tex
\begin{browserSubsections}
\mychapter{Maestría en Ciencias en Producción Agropecuaria}

\newpage
\input{contenido/mcpa/cuarto}

\end{browserSubsections}

\begin{browserSubsections}
\mychapter{Doctorado en Ciencias en Producción Agropecuaria}

\newpage
\input{contenido/dcpa/segundo}

\end{browserSubsections}
```

The "browserSubsections" environment lowers the bookmark of all the documents inside of it, but doesn't affect the bookmark of the first chapter in the environment

**Figure 7.** Bookmarks of the document with and without "browserSubsections" environment

<p align="center">
<img width="1000" height="!" alt="bookmarks - environment" src="https://github.com/user-attachments/assets/09e3c2e5-1151-435b-8fbc-8b1db11f111b" />
</p>

*Note:* The documents in the left document are not placed inside a "browserSubsections" environment, but the documents in the right image are placed inside the aforementioned environment

As you can see in the image, the code doesn't modify anything from the main document, but changes the bookmarks shown in the Viewer and Browsers TOCS, which makes the document easier to navigate.