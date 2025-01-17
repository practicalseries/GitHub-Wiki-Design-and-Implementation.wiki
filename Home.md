<!-- TOP OF PAGE - MARKER     --><a name="idtop"></a>
<!-- TOP OF PAGE - LOGO IMAGE --><img width="896px" src="./ps-github-wiki-logo.svg" alt="PAL Logo showing Wiki Documentation heading">
<!-- TOP OF PAGE - WEB ID     --><p align="right"><img height="18" src="https://img.shields.io/badge/Web_ID-Home--eaq-blue"></p>  

# <!-- H1 -->GitHub Wiki — Design and Implementation 

These Wiki pages are designed to be a full guide to developing and implementing a GitHub Wiki documentation project.

It originally started as a template that stored a set of GitHub Wiki page examples that I could quickly access and copy to the other Wiki pages in a repository.

In doing so, I realised that there are various techniques *(some might call them hacks)* to get around the limitations of GitHub Flavoured Markdown (GFM), I also realised that while many features of Wikis are documented by GitHub<a name="rn-01" href="#fn-01"><!-- FOOTNOTE LINK--><sup>💠1</sup></a>, the explanations in the GitHub documentation don’t always cover everything (or at least the explanations can be hard to find) and you end up looking around all sorts of websites to find the information.

The upshot of all this is that what started as a simple template page has become a bit of a guide for producing GitHub Wiki files. I hope you find it useful.

The full guide can be found in its own repository within GitHub it can be found by following the link below:



> [!NOTE]<!-- FOOTNOTE CONTENT -->
> <a name="fn-01" href="#rn-01"><sup>💠1</sup></a>&emsp;The GitHub documentation is located here:
> 
> &emsp;&emsp;&emsp;<!--- ENTER URL -->https://docs.github.com/en/enterprise-cloud@latest
> 
> Select [Get started](https://docs.github.com/en/enterprise-cloud@latest/get-started) and then [Writing on GitHub](https://docs.github.com/en/enterprise-cloud@latest/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/quickstart-for-writing-on-github).
> 
> There is also a style guide for GitHub documents (this is GitHub’s own style guide for its own documentation), and it has some useful tips and conventions:
>
> &emsp;&emsp;&emsp;<!--- ENTER URL -->https://docs.github.com/en/contributing
> <a href="#rn-01">↩</a>




<!--🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥-->
#   🟥🟥🟥🟥🟥             OLD STUFF
<!--🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥-->

These Wiki pages are designed to be a full guide to developing and implementing a GitHub Wiki documentation project.

All GitHub repositories can have an associated Wiki. The Wiki is designed to be a documentation area for the repository, it is intended to provide the full documentation *(“long-form content” in GitHub terminology)* for the repository, as opposed to the `README.md` file which is intended to provide a quick summary of the project.

GitHub Wikis *(as they are called)* are written using the same Markdown language used for the `README.md` file and other repository information files *(this is usually true, other formats can be used, but Markdown is by far the most common)*.

GitHub Wikis have some nice features: there is a sidebar (literally an area to the right-hand side of the main content that can hold a custom table of contents and navigation area), a footer (an area at the bottom of each page that can hold copyright and colophonic information), GitHub provides an expandable Pages index area that lists all the pages in the Wiki *(in a bit of a clunky way)* and the whole thing uses the GitHub Flavoured Markdown that is common to all repository Markdown files.

That said, GitHub Wikis are not perfect, there are hoops to jump through to make things work as you want (one of the main things is using a folder structure to allow individual Wiki pages to have their own individual sidebars and footers).

Many of these *“features”* are not well documented (certainly not within the GitHub documentation itself) and a lot of digging is required to find the necessary work arounds.

This guide addresses these issues and is intended to be a complete guide to producing good GitHub Wiki documentation.

The guide starts with the very basics of creating a Wiki page, but extends to all the tricks and techniques needed to make the Wiki work as you will want it to. It is intended to be a complete guide covering all aspects of GitHub Wikis.

There are lots of tips and tricks that are widely used (and some that aren’t so widely known) and all are documented within these pages.

The following table summarises the basic scope of this Wiki:



<table align="center"><!-- LIST TABLE START -->
  <tr><!-- MAIN LIST (numbered) -->
    <td>&emsp;</td>
    <td colspan="2">
      <ol>
        <li>&emsp;&emsp;Creating a Wiki for a repository</li>
        <li>&emsp;&emsp;Cloning a Wiki to a local machine</li>
        <li>&emsp;&emsp;Understanding how Wiki pages are stored and structured</li>
        <li>&emsp;&emsp;Basic concepts of a Wiki page</li>
        <li>&emsp;&emsp;Sidebars and footers</li>
        <li>&emsp;&emsp;Imposing a folder structure on a Wiki</li>
        <li>&emsp;&emsp;Creating different sidebars and footers for individual pages</li>
        <li>&emsp;&emsp;Understanding Markdown, Git Flavoured Markdown and HTML for Wiki pages&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;</li>
        <li>&emsp;&emsp;Basic Markdown:</li>
      </ol>
    </td>
  </tr><!-- END OF MAIN LIST -->
  <tr><!-- SUBLIST -->
    <td colspan="2">&emsp;&emsp;&emsp;&emsp;</td>
    <td>
      <ul>
        <li>&emsp;&emsp;Body text</li>
        <li>&emsp;&emsp;Paragraph</li>
        <li>&emsp;&emsp;Line breaks</li>
        <li>&emsp;&emsp;Horizontal lines</li>
        <li>&emsp;&emsp;Emphasis (bold, italic, underline, strikethrough)</li>
        <li>&emsp;&emsp;Lists (numbered, unnumbered, nested and combinations)</li>
        <li>&emsp;&emsp;Block quotes</li>
        <li>&emsp;&emsp;Headings</li>
        <li>&emsp;&emsp;Images</li>
        <li>&emsp;&emsp;Links</li>
        <li>&emsp;&emsp;Escape characters</li>
        <li>&emsp;&emsp;Using special space characters</li>
      </ul>
    </td>
  </tr><!-- END OF SUBLIST -->
  
  <tr><!-- MAIN LIST (numbered) -->
    <td>&emsp;</td>
    <td colspan="2">
      <ol start="10"><!-- Main list (numbered) -->
        <li>&emsp;&emsp;Extended Markdown (Git Flavoured Markdown):</li>
      </ol>
    </td>
  </tr><!-- END OF MAIN LIST -->
  <tr><!-- SUBLIST -->
    <td colspan="2">&emsp;&emsp;&emsp;&emsp;</td>
    <td>
      <ul>
        <li>&emsp;&emsp;Emojis</li>
        <li>&emsp;&emsp;Footnotes and alerts</li>
        <li>&emsp;&emsp;Link to headings</li>
        <li>&emsp;&emsp;Task lists</li>
        <li>&emsp;&emsp;Contents</li>
        <li>&emsp;&emsp;Tables (Markdown)</li>
        <li>&emsp;&emsp;Code fragments</li>
        <li>&emsp;&emsp;Code fragments with syntax highlights</li>
        <li>&emsp;&emsp;LaTex and Tex notation and coloured fonts</li>
        <li>&emsp;&emsp;Mathematical formulas, MathJax and AsciiMath</li>
        <li>&emsp;&emsp;Built in diagrams (Mermaid)</li>
        <li>&emsp;&emsp;Link by reference</li>
      </ul>
    </td>
  </tr><!-- END OF SUBLIST -->
   
  <tr><!-- MAIN LIST (numbered) -->
    <td>&emsp;</td>
    <td colspan="2">
      <ol start="11"><!-- Main list (numbered) -->
        <li>&emsp;&emsp;HTML within Markdown:</li>
      </ol>
    </td>
  </tr><!-- END OF MAIN LIST -->
  <tr><!-- SUBLIST -->
    <td colspan="2">&emsp;&emsp;&emsp;&emsp;</td>
    <td>
      <ul>
        <li>&emsp;&emsp;Names and IDs</li>
        <li>&emsp;&emsp;Tables (HTML)</li>
        <li>&emsp;&emsp;Tables vertical alignment</li>
        <li>&emsp;&emsp;Collapsable content</li>
        <li>&emsp;&emsp;Links with HTML</li>
        <li>&emsp;&emsp;Images with HTML</li>
        <li>&emsp;&emsp;Buttons</li>
       <li>&emsp;&emsp;Navigation bars</li>
      </ul>
    </td>
  </tr><!-- END OF SUBLIST -->
   
  <tr><!-- MAIN LIST (numbered) -->
    <td>&emsp;</td>
    <td colspan="2">
      <ol start="12"><!-- Main list (numbered) -->
        <li>&emsp;&emsp;Differences between Wiki pages and standard GitHub Markdown pages</li>
        <li>&emsp;&emsp;PracticalSeries conventions &mdash; How to make the Wiki look good:</li>
      </ol>
    </td>
  </tr><!-- END OF MAIN LIST -->
  <tr><!-- SUBLIST -->
    <td colspan="2">&emsp;&emsp;&emsp;&emsp;</td>
    <td>
      <ul>
        <li>&emsp;&emsp;Individual Sidebars and footers for each page</li>
        <li>&emsp;&emsp;IO Badges</li>
        <li>&emsp;&emsp;Conventions for folders, image storage and data storage</li>
        <li>&emsp;&emsp;Links to top, bottom and other points on a page</li>
        <li>&emsp;&emsp;Making footnotes work on Wiki pages</li>
      </ul>
    </td>
  </tr><!-- END OF SUBLIST -->
   
  <tr><!-- MAIN LIST (numbered) -->
    <td>&emsp;</td>
    <td colspan="2">
      <ol start="14"><!-- Main list (numbered) -->
        <li>&emsp;&emsp;Wiki revision control, commits and rebasing </li>
        <li>&emsp;&emsp;Examples, templates and good working practices</li>
        <li>&emsp;&emsp;Appendices of HTML escape codes, emojis and cheat sheets</li>
      </ol>
    </td>
  </tr><!-- END OF MAIN LIST -->
    
  <tr>
    <th> </th>
    <th> </th>
    <th align="left"><sup>&emsp;&#8202;Table Home.1 &mdash; Scope of this repository</sup></th>
  </tr>
</table><!-- LIST TABLE END -->

The main pages of this Wiki cover all these items *(in quite some detail)*, the Appendices at the end of the Wiki hold various reference tables that contain summaries, cheat sheets, templates and examples that you may find useful.

Everything in this Wiki is available to you, dear reader, under the MIT licence, even the documentation in the Wiki itself — feel free clone the Wiki and use or reproduce any parts the you may find worthwhile. 

Where there are lists of some aspect of the Wiki *(HTML escape codes for example)* I’ve attached a link to an Excel spread sheet that contains the information in a more manageable format. These spread sheets are available to you too.

There is also a pdf version of the Wiki that you can download and use. It’s available here:

<a href="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/00-0000/04-data/github-wiki-design.pdf" download><img height="30" src="https://img.shields.io/badge/Download_the_pdf_document-1F883D"></a>


<br><br><!--END OF PAGE PADDING -->
<hr><!-- BOTTOM LINE (END OF PAGE) -->
<a name="idend"></a><!-- END OF PAGE IDENTIFIER -->