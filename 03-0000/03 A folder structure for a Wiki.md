<a name="idtop"></a><!-- TOP OF PAGE IDENTIFIER -->

<!-- PAL LOGO AND WEB ID START-->
<img width="896px" src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/ps-github-wiki-logo.svg?bxno=1436" alt="PAL Logo showing Wiki Documentation heading">
<p align="right"><img height="18px" src="https://img.shields.io/badge/Web_ID-0300--djC-blue.svg"></p>
<!-- PAL LOGO AND WEB ID END-->

# 3.&emsp;&emsp;&emsp;<!-- H1 -->Imposing a folder structure on a Wiki

It is perfectly possible to impose a folder structure on a GitHub Wiki, but it is not possible to do so within GitHub itself. It must be done in a local repository (I use VS Code as my editor) and the folders then pushed back to GitHub.

It should be noted that GitHub largely ignores any applied folder structure, it will list any markdown files (files ending `.md`) in its contents area and allow them to be accessed without referring to the folder structure (see section&nbsp;xxx). Other files need to be referred to (as a minimum) with the full path from the root directory of the Wiki (I.e. all folders and subfolders that follow the `/wiki/` directory).

The big advantage to using a folder structure is that it allows different sidebars and footers for the pages in each subfolder.

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br><!-- No blank line below -->                               <!-- LINK TO TOP END -->
## 3.1.&ensp;&emsp;&emsp;&ensp;&puncsp;&thinsp;&thinsp;<!-- H2 -->The default arrangement

By default, any page created by GitHub in a Wiki will be in the repository folder:

&emsp;&emsp;&emsp;<!--- Enter URL --> $\color{black}\large{\textsf{https:&zwj;//github.com}}$  / $\color{red}\large{\textsf{[UserName]}}$ / $\color{red}\large{\textsf{[RepositoryName]}}$ / **wiki** 

In the case of *this Wiki*, it is in:

&emsp;&emsp;&emsp;<!--- Enter URL -->https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/

Entering the above link in a web browser will take you to the Home page of *this Wiki*.

<br name="f-03-01"><!-- Leave blank line above -->        <!-- IMAGE TABLE -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/03-0000/02-images/fig-03-01.png?bxno=0936" alt="The Wiki home page"></td></tr>
<tr><th align="center"><sup>Figure 3.1 &mdash; The Wiki home page</sup></th></tr>
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

In actuality, the link should be:

&emsp;&emsp;&emsp;<!--- Enter URL -->https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/home

Or more properly still:

&emsp;&emsp;&emsp;<!--- Enter URL -->https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/home.md

> [!IMPORTANT]
> All of these work, the reason it is not necessary to use the home addition or the file extension is that the GitHub Wiki server know that if no page is specified, it will default to the home page. This is similar to a website not having to specify index.html in their base URL.

To link to another page, the name of the page must be included:

&emsp;&emsp;&emsp;<!--- Enter URL -->https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/99-Template

The above will link to the template page of *this Wiki* *(note, if any spaces are in the name they must be replaced with a dash)*.

Again, it is not necessary to specify the `.md` extension, GitHub will figure this out.

If all the Wiki pages were built using GitHub and if that Wiki repository were copied to a local machine, everything would be in one directory, like this:

<br name="f-03-02"><!-- Leave blank line above -->        <!-- IMAGE TABLE -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/03-0000/02-images/fig-03-02.png?bxno=0937" alt="The Wiki home page"></td></tr>
<tr><th align="center"><sup>Figure 3.2 &mdash; The default GitHub folser arrangement for a Wiki</sup></th></tr>
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

Managing the repository locally gives much more flexibility to the structure of the repository. 

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
## 3.2.&ensp;&emsp;&emsp;&ensp;&nbsp;&thinsp;<!-- H2 -->Create a sidebar or footer locally

If a sidebar or footer was not created using GitHub, the `_sidebar.md` and `_footer.md` files will not be present in the root folder.

It is possible to create sidebars and footers in a local copy of the Wiki and then push them to GitHub. All that is required is that either or both the `_sidebar.md` and `_footer.md` files are created locally in the root directory (where the `Home.md` file is), the files must have some content.

A typical example of the `_Sidebar.md` file for *this Wiki* is shown below:

<br name="f-03-03"><!-- Leave blank line above -->        <!-- IMAGE TABLE -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/03-0000/02-images/fig-03-03.png?bxno=0937" alt="Editing a sidebar or footer in VS Code"></td></tr>
<tr><th align="center"><sup>Figure 3.3 &mdash; Editing a sidebar or footer in VS Code</sup></th></tr>
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

Creating or changing these files within VS Code and pushing the changes to GitHub will change the common sidebar and footer used by all pages.

A full discussion of sidebars and footers and their contents is given in section&nbsp;xxx

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br><!-- No blank line below -->                               <!-- LINK TO TOP END -->
## 3.3.&ensp;&emsp;&emsp;&ensp;&nbsp;&thinsp;<!-- H2 -->A practical Wiki folder structure

The default arrangement may be enough for small Wikis, but it is not sufficient for more complex Wikis like the PracticalSeries (PS) Wiki repositories, these contain quite comprehensive sets of documentation and need a little more sophistication. This sophistication is achieved by storing each Wiki page in its own subfolder.

The mechanism described here is the one used throughout the PracticalSeries Wiki pages (the ones you are looking at now).

There are the principal reasons for using a folder structure within a Wiki:
<br name="t-03-01"><!-- Leave blank line above -->        <!-- SIMPLE LIST TABLE START -->
<table align="center">
  <tr><!-- MAIN LIST POINTS -->
    <td>
                    &emsp; &emsp;1&emsp;&emsp;It allows each page to have its own, individual sidebar and footer<br>
                    &emsp; &emsp;2&emsp;&emsp;It allows the pages to be better organised<br>
                    &emsp; &emsp;3&emsp;&emsp;Each page subfolder has its own folders for images and data<br>
    </td>
  </tr><!-- END OF MAIN LIST -->

  <tr><!-- TABLE CAPTION START -->
    <th align="center"><sup>Table 3.1 &mdash; Advantages of a Folder structure</sup></th>
  </tr><!-- TABLE CAPTION END -->
</table>
<br><!-- Leave blank line below -->        <!-- SIMPLE LIST TABLE END-->

In the case of *this Wiki*, only the Home page, a common logo image and the home page sidebar and footer is in the root directory of the Wiki repository:
<br name="t-03-02"><!-- Leave blank line above -->        <!-- SIMPLE LIST TABLE START -->
<table align="center">
  <tr><!-- MAIN LIST POINTS -->
    <td>
                    &emsp; &emsp;&#x25cf;<!-- Bullet -->&emsp;&emsp;<code>Home.md</code><br>
                    &emsp; &emsp;&#x25cf;<!-- Bullet -->&emsp;&emsp;<code>ps-github-wiki-logo.svg</code><br>
                    &emsp; &emsp;&#x25cf;<!-- Bullet -->&emsp;&emsp;<code>_Sidebar.md</code><br>
                    &emsp; &emsp;&#x25cf;<!-- Bullet -->&emsp;&emsp;<code>_Footer.md</code><br>
    </td>
  </tr><!-- END OF MAIN LIST -->

  <tr><!-- TABLE CAPTION START -->
    <th align="center"><sup>Table 3.2 &mdash; Files in the root folder</sup></th>
  </tr><!-- TABLE CAPTION END -->
</table>
<br><!-- Leave blank line below -->        <!-- SIMPLE LIST TABLE END-->

All the other pages are in their own subfolder. This page (`03 Imposing a folder structure on a Wiki.md`), for example, is in the folder `03-0000 `, it can be seen here in VS Code:

<br name="f-03-04"><!-- Leave blank line above -->        <!-- IMAGE TABLE -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/03-0000/02-images/fig-03-04.png?bxno=0937" alt="A Wiki page subdirectory"></td></tr>
<tr><th align="center"><sup>Figure 3.4 &mdash; A Wiki page subdirectory</sup></th></tr>
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br><!-- No blank line below -->                               <!-- LINK TO TOP END -->
### 3.3.1&emsp;&emsp;&emsp;&ensp;&nbsp;&puncsp;&hairsp;<!-- H3 -->Page Numbering in the Wiki structure

All pages within the PAL Software Wikis are given chapter, section and division numbers (with the exception of the Home page, the CaseNotes page and the Licence page &mdash; all of which are covered in section&nbsp;xxx), the following diagram shows the folder and file structure for the first two chapters of *this* Wiki:

<br name="f-03-05"><!-- Leave blank line above -->        <!-- IMAGE TABLE -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/03-0000/02-images/fig-03-05.png?bxno=0937" alt="Chapter, section and division numbering"></td></tr>
<tr><th align="center"><sup>Figure 3.5 &mdash; Chapter, section and division numbering</sup></th></tr>
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

The numbering is always in the format:

&emsp;&emsp;&emsp;`Chapter.Section.Division`

Thus, `1.5.2  Contents area` is **Division 2**, of **Section 5** in **Chapter 1**.
**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br><!-- No blank line below -->                               <!-- LINK TO TOP END -->
### 3.2.2&emsp;&emsp;&emsp;&emsp;<!-- H3 -->Rules for page numbering

The Chapter, Section, Division numbering of pages within the PracticalSeries Wikis is important, it affects how the folders for each page are numbered in the Wiki folder structure. This was covered to some extent in <a href="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/01-Introducing-the-GitHub-Wiki#153listing-pages-in-the-order-you-want">section&nbsp;1.5.3</a>, but is summarised below for clarity:

**The rules for naming Wiki pages are:**
<table align="center"><!-- LIST TABLE START -->

  <tr><!-- MAIN LIST (numbered) -->
    <td>&emsp;</td>
    <td colspan="2">
      <ol start="1">
        <li>&emsp;&emsp;Always use a numbering structure </li>
      </ol>
    </td>
  </tr><!-- END OF MAIN LIST -->
  <tr><!-- SUBLIST -->
    <td colspan="2">&emsp;&emsp;&emsp;&emsp;</td>
    <td>
      <ul>
        <li>&emsp;&emsp;Chapter number only for small Wikis <code>Cc</code></li>
        <li>&emsp;&emsp;Chapter and Section <code>Cc.Ss</code> or</li>
        <li>&emsp;&emsp;Chapter, Section and division <code>Cc.Ss.Dd</code> for larger Wikis</li>
      </ul>
    </td>
  </tr><!-- END OF SUBLIST -->
  
  <tr><!-- MAIN LIST (numbered) -->
    <td>&emsp;</td>
    <td colspan="2">
      <ol start="2"><!-- Main list (numbered) -->
        <li>&emsp;&emsp;Pages that start with at a Chapter should be named:</li>
      </ol>
    </td>
  </tr><!-- END OF MAIN LIST -->
  <tr><!-- SUBLIST -->
    <td colspan="2">&emsp;&emsp;&emsp;&emsp;</td>
    <td>
      <ul>
        <li>&emsp;&emsp;<code>Cc Chapter title text.md</code></li>
      </ul>
    </td>
  </tr><!-- END OF SUBLIST -->
  
  <tr><!-- MAIN LIST (numbered) -->
    <td>&emsp;</td>
    <td colspan="2">
      <ol start="3"><!-- Main list (numbered) -->
        <li>&emsp;&emsp;Pages that start at a Section should be named:</li>
      </ol>
    </td>
  </tr><!-- END OF MAIN LIST -->
  <tr><!-- SUBLIST -->
    <td colspan="2">&emsp;&emsp;&emsp;&emsp;</td>
    <td>
      <ul>
        <li>&emsp;&emsp;<code>Cc.Ss Section title text.md</code></li>
      </ul>
    </td>
  </tr><!-- END OF SUBLIST -->
   
  
  <tr><!-- MAIN LIST (numbered) -->
    <td>&emsp;</td>
    <td colspan="2">
      <ol start="4"><!-- Main list (numbered) -->
        <li>&emsp;&emsp;Pages that start at a Division should be named:</li>
      </ol>
    </td>
  </tr><!-- END OF MAIN LIST -->
  <tr><!-- SUBLIST -->
    <td colspan="2">&emsp;&emsp;&emsp;&emsp;</td>
    <td>
      <ul>
        <li>&emsp;&emsp;<code>Cc.Ss.Dd Division title text.md</code></li>
      </ul>
    </td>
  </tr><!-- END OF SUBLIST -->
   
  <tr><!-- MAIN LIST (numbered) -->
    <td>&emsp;</td>
    <td colspan="2">
      <ol start="5"><!-- Main list (numbered) -->
        <li>&emsp;&emsp;<code>Cc</code>,<code>Ss</code> and <code>Dd</code> must always be two numerical digits</li>
        <li>&emsp;&emsp;leading spaces must be used where necessary</li>
        <li>&emsp;&emsp;<code>Ss</code> and <code>Dd</code> must be preceded by a full stop character <code>.</code>, i.e. <code>.Ss</code> and <code>.Dd</code></li>
        <li>&emsp;&emsp;The title text must be separated from the last numerical digit with a space character</li>
        <li>&emsp;&emsp;The title text (the <code>.md</code> filename) must be correctly capitalised</li>
      </ol>
    </td>
  </tr><!-- END OF MAIN LIST -->
    
  <tr><!-- TABLE CAPTION START -->
    <th> </th><!-- SINGLE SPACE -->
    <th> </th><!-- SINGLE SPACE -->
    <th align="left"><sup>Table 3.3 &mdash; The rules for naming Wiki pages &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;</sup></th>
  </tr><!-- TABLE CAPTION END -->
</table><!-- LIST TABLE END -->


The rules for how Chapters, Sections and Divisions are split into Wiki pages is fairly arbitrary and generally depends on the resultant length of the Wiki page.

To give some idea of the (very) rough rules of thumb employed on PS Wiki pages, the following conditions are applied:

**The rules for Wiki page length and divisions are:**
<table align="center"><!-- LIST TABLE START -->

  <tr><!-- MAIN LIST (numbered) -->
    <td>&emsp;</td>
    <td colspan="2">
      <ol start="1">
        <li>&emsp;&emsp;Limit the number of lines on a page (ignoring images, tables &c.) to a maximum of 500</li>
        <li>&emsp;&emsp;Limit the number of words on a (ignoring images, tables &c.) to a maximum of 4000</li>
        <li>&emsp;&emsp;A new Chapter must always start on a its own Wiki page</li>
        <li>&emsp;&emsp;If splitting a chapter do so at a new Section (rather than at a new Division)</li>
        <li>&emsp;&emsp;A new page can start with a new Division, but only when absolutely necessary</li>
        <li>&emsp;&emsp;Never start a new Wiki page with an inline (unnumbered) heading</li>
        <li>&emsp;&emsp;Never start a new Wiki page in the middle of body text (it must be at a Chapter, Section or Division)</li>
      </ol>
    </td>
  </tr><!-- END OF MAIN LIST -->
    
  <tr><!-- TABLE CAPTION START -->
    <th> </th><!-- SINGLE SPACE -->
    <th> </th><!-- SINGLE SPACE -->
    <th align="left"><sup>Table 3.4 &mdash; Guidliens for Wiki page lengths &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;</sup></th>
  </tr><!-- TABLE CAPTION END -->
</table><!-- LIST TABLE END -->


All PracticalSeries Wikis use the Chapter, Section, Division numbering (`Cc.Ss.Dd`), In practice, the vast majority of PracticalSeries Wiki pages start at a the Chapter level (each page is *“mostly”* a new Chapter). For very long Chapters, the pages break at the Section level. There are no breaks at the division level.

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br><!-- No blank line below -->                               <!-- LINK TO TOP END -->
### 3.3.3&emsp;&emsp;&emsp;&emsp;<!-- H3 -->Subfolder names for Wiki pages

Each PS Wiki page is stored in its own subfolder. The subfolder is simply a number in the format:
	`Cc-SsDd`

Where `Cc` is the Chapter number, `Ss` is the Section number and `Dd` is the Division number (all with leading zeros where required).

Thus, a Wiki page subfolder is made up of the Chapter, Section and Division number of the first heading on the page. If it is a new chapter, then Ss and Dd will be zero, i.e.:

&emsp;&emsp;&emsp;<!--- INDENTED TEXT -->`Cc-0000`

Thus, this page of this Wiki, is Chapter 3, and is in subfolder:

&emsp;&emsp;&emsp;<!--- INDENTED TEXT -->`03-0000`

If a page were to start at Chapter 4, Section 2 it would be in subfolder:

&emsp;&emsp;&emsp;<!--- INDENTED TEXT -->`04-0200`

If a page were to start at a Division, say Chapter 11, Section 12, Division 15; it would be stored in subfolder

&emsp;&emsp;&emsp;<!--- INDENTED TEXT -->`11-1215`

The folder structure also accommodates Appendices. Appendices are numbered with a letter (A-Z) in place of a Chapter number, the Sections and Divisions within an appendix are numbed in exactly the same was as normal chapters.

A folder name for Appendix B, would thus be:

&emsp;&emsp;&emsp;<!--- INDENTED TEXT -->`B-0000`

There is no need to put a leading zero before the appendix letter (these will automatically fall into the correct alphabetical order). This arrangement accommodates up to 26 appendices (A to Z), if more than this are required, it is better to us a numerical structure for appendices.

The folder structure for *this* Wiki is shown below:

<br name="f-03-06"><!-- Leave blank line above -->        <!-- IMAGE TABLE -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/03-0000/02-images/fig-03-06.png?bxno=0937" alt="A typical example of the Wiki folder structure"></td></tr>
<tr><th align="center"><sup>Figure 3.6 &mdash; A typical example of the Wiki folder structure</sup></th></tr>
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br><!-- No blank line below -->                               <!-- LINK TO TOP END -->
### 3.3.4&emsp;&emsp;&emsp;&emsp;<!-- H3 -->Page names for Wiki pages

There are two things of importance when naming pages, the first is that GitHub always displays the page filename name at the top of the Wiki page:

<br name="f-03-07"><!-- Leave blank line above -->        <!-- IMAGE TABLE -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/03-0000/02-images/fig-03-07.png?bxno=0937" alt="Page name displayed at top of a Wiki page"></td></tr>
<tr><th align="center"><sup>Figure 3.7 &mdash; Page name displayed at top of a Wiki page</sup></th></tr>
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

The second point is that the page filename is also listed in the GitHub generated Pages section (effectively a contents list).

The first point isn’t particularly serious, but the name should match the first heading on the page (in this example: Execution of Controller software).

The second point is slightly more problematic, the order of the pages in the Pages area is determined by GitHub and it lists the pages in alphanumeric order (based on the ASCII table https://www.ascii-code.com/ order of characters). This was covered briefly in <a href="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/01-Introducing-the-GitHub-Wiki#152contents-area">section&nbsp;1.5.2</a>, but is explained more fully here:

If pages were numbered directly with Chapter, Section and Division then the following pages:

This means that if pages were numbered directly with Chapter, Section and Division then the following pages:

&emsp;&emsp;&emsp;<!--- INDENTED TEXT -->`5.5 The fifth section in chapter five`

And

&emsp;&emsp;&emsp;<!--- INDENTED TEXT -->`5.10 The tenth section in chapter five`

Would appear in the Pages area as:

<br name="f-03-08"><!-- Leave blank line above -->        <!-- IMAGE TABLE -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/03-0000/02-images/fig-03-08.png?bxno=0937" alt="Pages listed in the wrong order"></td></tr>
<tr><th align="center"><sup>Figure 3.8 &mdash; Pages listed in the wrong order</sup></th></tr>
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

I.e. the 5.10 Section appears before the 5.5 Section. GitHub puts them in the wrong order.

It’s even worse if there are no section numbers and the pages are just given a title, under these circumstances the pages will appear in alphabetical order and this is probably not the order that is required.

To get round this problem Chapter, Section and Division number must always be two digits and leading zeros must be used where necessary. This can be seen in the following example

<br name="f-03-09"><!-- Leave blank line above -->        <!-- IMAGE TABLE -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/03-0000/02-images/fig-03-09.png?bxno=0937" alt="Pages listed in the right order"></td></tr>
<tr><th align="center"><sup>Figure 3.9 &mdash; Pages listed in the right order</sup></th></tr>
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

For the example shown in <a href="#f-03-09">Figure&nbsp;3.9</a>, the repository would have the following files:

<br name="f-03-10"><!-- Leave blank line above -->        <!-- IMAGE TABLE -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/03-0000/02-images/fig-03-10.png?bxno=0937" alt="Page naming conventions in a folder structure"></td></tr>
<tr><th align="center"><sup>Figure 3.10 &mdash; Page naming conventions in a folder structure</sup></th></tr>
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

The page files are shown in orange, the individual subfolders in white and the root folder (on the local drive) is highlighted in blue.

The same structures and files for this Wiki are shown below *(as of the time of writing)*:

<br name="f-03-11"><!-- Leave blank line above -->        <!-- IMAGE TABLE -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/03-0000/02-images/fig-03-11.png?bxno=0937" alt="This Wiki folder structure"></td></tr>
<tr><th align="center"><sup>Figure 3.11 &mdash; This Wiki folder structure</sup></th></tr>
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

Again the page files are shown in orange, the individual subfolders in white and the root folder (on the local drive) is highlighted in blue. The individual sidebar files are in purple and the individual footer files in dark blue.

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br><!-- No blank line below -->                               <!-- LINK TO TOP END -->
### 3.3.5&emsp;&emsp;&emsp;&emsp;<!-- H3 -->Storing images and other data

Images and data for a particular page are stored in two separate folders within the subfolder for a particular page, this can be seen here:

<br name="f-03-12"><!-- Leave blank line above -->        <!-- IMAGE TABLE -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/03-0000/02-images/fig-03-12.png?bxno=0937" alt="Storing images and data"></td></tr>
<tr><th align="center"><sup>Figure 3.12 &mdash; Storing images and data</sup></th></tr>
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->


Figures are stored in a subfolder called 

&emsp;&emsp;&emsp;<!--- INDENTED TEXT -->`02-images`

And any data files (there are none yet) are stored in 

&emsp;&emsp;&emsp;<!--- INDENTED TEXT -->`04-data`

It can be seen in Figure 3.12 that there are three `.png` images stored for the page:
`02.02 Execution of Controller software.md`

The `04-data` folder is to store any other type of file that may be linked to a particular page (say a pdf file that is not stored anywhere else).

<br><br><!--END OF PAGE PADDING -->
<hr><!-- BOTTOM LINE (END OF PAGE) -->
<a name="idend"></a><!-- END OF PAGE IDENTIFIER -->