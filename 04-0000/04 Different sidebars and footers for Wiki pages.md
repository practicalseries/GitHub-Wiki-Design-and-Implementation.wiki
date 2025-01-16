<a name="idtop"></a><!-- TOP OF PAGE IDENTIFIER -->

<!-- PAL LOGO AND WEB ID START-->
<img width="896px" src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/ps-github-wiki-logo.svg?bxno=1436" alt="PAL Logo showing Wiki Documentation heading">
<p align="right"><img height="18px" src="https://img.shields.io/badge/Web_ID-0400--djC-blue.svg"></p>
<!-- PAL LOGO AND WEB ID END-->

# 4.&emsp;&emsp;&ensp;&nbsp;&thinsp;<!-- H1 -->Different sidebars and footers for Wiki pages

It was mentioned earlier (<a href="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/03-Imposing-a-folder-structure-on-a-Wiki#33a-practical-wiki-folder-structure">section&nbsp;3.3</a>) that the PS Wiki pages require the ability for each Wiki page to have its own sidebar and footer (rather than using the default sidebar and footer created using GitHub). It turns out that it is remarkably easy, the only problem being that it has to be done on a local machine and then pushed to GitHub. It can’t be done via the GitHub directly.


> [!IMPORTANT]
> **To make a sidebar and footer unique to a page, or to a group of pages, simply put the page in a subfolder and then create the files** `_Sidebar.md` **and** `_Footer.md` **within that same subfolder and the these will be used in place of the default sidebar and footer files in the root directory.**

It can be seen here for the PracticalSeries PAL Software Wiki:

<br name="f-04-01"><!-- Leave blank line above -->        <!-- IMAGE TABLE START -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/04-0000/02-images/fig-04-01.png?bxno=0936" alt="Individual sidebars and footers for different pages"></td></tr>
<tr><th align="center"><sup>Figure 4.1 &mdash; Individual sidebars and footers for different pages</sup></th></tr><!-- CAPTION -->
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

GitHub Wikis always use the `_Sidebar.md` and `_Footer.md` files in the subfolder containing the page being displayed in preference to those in the root folder. 

In the image above, both the `CaseNotes md` and `Licence.md` pages have the same sidebar and footer, this is because they are both in the same subfolder `00-0000`.

**It really is that simple.**

> [!NOTE]
> If there is no `_Sidebar.md` or `_Footer.md` files in the current subdirectory, GitHub will use the default `_Sidebar.md` or `_Footer.md` file in the root directory (containing the `Home.md file`) instead.

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
## 4.1.&ensp;&emsp;&emsp;&emsp;&hairsp;<!-- H2 -->How to use sidebars

Sidebars are just an area that appears at the top-right side of the page, the PAL Software side bar for the home page looks like this:

<br name="f-04-02"><!-- Leave blank line above -->        <!-- IMAGE TABLE START -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/04-0000/02-images/fig-04-02.png?bxno=1734" alt="A full width sidebar"></td></tr>
<tr><th align="center"><sup>Figure 4.2 &mdash; A full width sidebar</sup></th></tr><!-- CAPTION -->
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

By default, the sidebar is 296&nbsp;pixels wide (it won’t get any wider than this irrespective of the browser window size) and has a usable area that is 262&nbsp;pixels wide.

If the browser window width contracts to less than 996&nbsp;pixels wide, the sidebar is reduced in width to 256&nbsp;pixels with a usable area that is 233&nbsp;pixels wide (see below):

<br name="f-04-03"><!-- Leave blank line above -->        <!-- IMAGE TABLE START -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/04-0000/02-images/fig-04-03.png?bxno=0934" alt="Reduced with sidebar for smaller browser windows"></td></tr>
<tr><th align="center"><sup>Figure 4.3 &mdash; Reduced with sidebar for smaller browser windows</sup></th></tr><!-- CAPTION -->
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

The main content window also begins to narrow at this browser width.

If the browser window width drops below 752&nbsp;pixels, the sidebar is moved from the side to the bottom of the page (ironically, it appears after the footer).

Sidebars are generally used to provide a user configurable table of contents, and this is exactly what the PracticalSeries Wikis do:

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
### 4.1.1&emsp;&emsp;&emsp;&ensp;&nbsp;&nbsp;&nbsp;<!-- H3 -->The PracticalSeries sidebar

The PracticalSeries Wiki sidebar shows the contents of the Wiki with the section applicable to the current page expanded and all other sections collapsed to just the chapter number. 

The sidebar also provides a fairly simple navigation bar, both are highlighted below:

<br name="f-04-04"><!-- Leave blank line above -->        <!-- IMAGE TABLE START -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/04-0000/02-images/fig-04-04.png?bxno=0936" alt="Components of a sidebar"></td></tr>
<tr><th align="center"><sup>Figure 4.4 &mdash; Components of a sidebar</sup></th></tr><!-- CAPTION -->
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

Everything in the sidebar is user configurable *(by default, the sidebar is entirely empty)*. In the case of the PracticalSeries Wiki sidebar, the title (of every sidebar) is always “Wiki contents”. The identifier shows the associated subfolder number in abbreviated form (see section&nbsp;xxx for details of how to produce these images).

The navigation bar is a simple tool for navigating between previous and next pages, the home screen and previous and next chapters, the icons are as follows:

<br name="f-04-05"><!-- Leave blank line above -->        <!-- IMAGE TABLE START -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/04-0000/02-images/fig-04-05.png?bxno=0936" alt="Navigation bar"></td></tr>
<tr><th align="center"><sup>Figure 4.5 &mdash; Navigation bar</sup></th></tr><!-- CAPTION -->
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

Section&nbsp;xxx contains full detail of how this navigation bar is built and works.

Below the navigation bar is a list of contents, this shows the sections applicable to the current page expanded and all other sections collapsed to just the chapter number. Any section can be expanded or collapsed by clicking the little black arrow next to the chapter number. Section&nbsp;xxx explains how the table of contents is constructed and how the collapsing arrangement works.

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
## 4.2.&ensp;&emsp;&emsp;&ensp;&nbsp;&thinsp;<!-- H2 -->How to use footers

Footers are just an area that appears at the bottom of the page (same width as the main page content), the PAL Software footer like this:

<br name="f-04-06"><!-- Leave blank line above -->        <!-- IMAGE TABLE START -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/04-0000/02-images/fig-04-06.png?bxno=0929" alt="A full footer"></td></tr>
<tr><th align="center"><sup>Figure 4.6 &mdash; A full footer</sup></th></tr><!-- CAPTION -->
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

By default, the footer is 897&nbsp;pixels wide (it won’t get any wider than this irrespective of the browser window size) and has a usable width of 850&nbsp;pixels.

If the browser window width contracts to less than 996&nbsp;pixels wide, the footer is reduced in width in line with the main contents area.

Footers are generally used to provide a copyright information.

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
### 4.2.1&emsp;&emsp;&emsp;&ensp;&puncsp;&puncsp;&hairsp;<!-- H3 -->The PracticalSeries footer

The PracticalSeries Wiki footer (see <a href="#f-04-06">Figure&nbsp;4.6</a>) shows the same navigation bar that is used in the sidebar (see <a href="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/04-Different-sidebars-and-footers-for-Wiki-pages#411the-practicalseries-sidebar">section&nbsp;4.1.1</a>, full detail of how this navigation bar is constructed is given in section&nbsp;xxx).

The footer also contains copyright and contact details (these are common to all footers).

Finally, like the sidebar, there is an identifier that shows the associated subfolder number in abbreviated form (see section&nbsp;xxx for details of how to produce these images).

<br><br><!--END OF PAGE PADDING -->
<hr><!-- BOTTOM LINE (END OF PAGE) -->
<a name="idend"></a><!-- END OF PAGE IDENTIFIER -->