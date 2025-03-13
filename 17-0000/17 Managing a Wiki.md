<a name="idtop"></a><!-- 🟢TOP OF PAGE - MARKER  (BLANK LINE BELOW)   -->

<img width="896px" src="./ps-github-wiki-logo.svg" alt="PAL Logo showing Wiki Documentation heading"><!-- 🟢TOP OF PAGE - LOGO IMAGE -->
<p align="right"><img height="18" src="https://img.shields.io/badge/Web_ID-1700--ecm-blue"></p>      <!-- 🟢TOP OF PAGE - WEB ID     --> 

# 17<!--        🟥H1🟥--><img width="088" height="1" src="https://psop.uk/wi-s" alt="Spacer">Managing a Wiki

This section covers various points about managing and maintaining a Wiki. This is from the point of view of using a text editor on local machine to modify the Wiki. 

In particular, using Visual Studio Code (<a href="https://code.visualstudio.com/">VS Code</a>) as the text editor for the Wiki and then using the facilities of VS Code to push any modifications to GitHub.

This section covers the following:

<table name="l-17-01" align="center">   <!-- LIST START🔽🔽(BLANK LINE ABOVE) -->
<!-- LIST ROW 01  --><tr><td valign="top">&#x2776;<!-- 1  --></td>
    <td><!-- TEXT -->Revision control and managing commits (what to worry about and what not to worry about)</td></tr>
<!-- LIST ROW 02  --><tr><td valign="top">&#x2777;<!-- 2  --></td>
    <td><!-- TEXT -->Using the Wiki history to find the first commit point (needed for point 3 below)</td></tr>
<!-- LIST ROW 03  --><tr><td valign="top">&#x2778;<!-- 3  --></td>
    <td><!-- TEXT -->Rebasing a Wiki to remove all the intermediate commit points</td></tr>
<!-- LIST ROW 04  --><tr><td valign="top">&#x2779;<!-- 4  --></td>
    <td><!-- TEXT -->Search engine response to Wiki contents</td></tr>
<!-- CAPTION -->          <tr><th width="52"></th><!-- SPACER -->
<!-- LIST WIDTH -->         <th align="left" width="798"><sup>
<!-- CAPTION TEXT --><!-- TEXT -->List 17.1 &mdash; Managing a Wiki contents
                           </sup></th></tr>
</table>                              <!-- LIST END    🔼🔼(BLANK LINE BELOW) -->

This section is largely based on what I have come to understand by developing Wikis for the PracticalSeries of publications. None of it is essential, but some of it may be useful to you.

**[:arrow_up: Top](#idtop)**<!-- END OF SECTION - LINK TO TOP🔽🔽(BLANK LINE ABOVE) -->
<HR>                        <!-- END OF SECTION - SEPARATING LINE                    -->
<br>                        <!-- END OF SECTION - PADDING    🔼🔼(BLANK LINE BELOW) -->


## 17.1<!--     🟥H2🟥--><img width="081" height="1" src="https://psop.uk/wi-s" alt="Spacer">Revision control

*Here we go then.*

A Wiki is a *(restricted)* repository in its own right (see <a href="01-introducing-the-github-wiki#14the-wiki-is-its-own-repository">section&nbsp;1.4</a>). It is restricted because GitHub doesn’t give all the facilities available to a normal repository to a Wiki, you cannot, for example, have branches within a Wiki repository (GitHub just ignores them and only works with the Master branch).

Now, when you clone a repository to a local machine (see <a href="02-cloning-a-wiki">section&nbsp;2</a>) and open it in some Git friendly text editor (<a href="https://code.visualstudio.com/">VS Code</a> for example) you get the full facilities available for managing any repository and you can apply them all to the Wiki &mdash; you can, for example,  create branches within the Wiki and push them back to GitHub, only to have GitHub ignore them completely.

So, while you have all the facilities to manage the Wiki as a full-blown repository, it is best to scale down your ambitions and just use those facilities that GitHub wants you to 

*So here’s my guide:*

Don’t think of the Wiki as a development environment where you can create branches, assign them to different development teams and merge everything back together at some later date.

<p align="center"> ${\huge \color{#C00000}\text{Think\ of\ a\ Wiki\ as\ a\ document\ that\ only\ one\ person\ can\ work\ on\ at\ a\ time.}}$ </p>

**Each time the document is changed and reposted to GitHub, the document revision is updated.**

Obviously, more than one person can clone the Wiki and each person can modify bits of it as they like, but there is no structure (like branches) that allows for different development paths or group working. Essentially, you would have to incorporate everybody else’s changes into your cloned copy before pushing your own changes back to GitHub. *It’s a bit of a nightmare.*

The best mechanism for managing a Wiki that I’ve come up with, is to have a single person controlling the Wiki, let’s call them the *“Lead”* (in my case, it is me). 

That person sets up the underlying folder structure and pushes the result to GitHub.

If someone else wants to work on the Wiki, the Lead sets up a new folder in the structure and assigns it to that person, that person can work in that folder (add, delete, change files &c.), but only in that folder (no other part of the Wiki). 

This process is repeated for each person working on the Wiki, the each get their own folder.

When an individual changes a file in their folder and wants to push it to GitHub to test it, they must first pull any other changes made to the Wiki to their local machine. Since all these changes will have been made in other folders (allocated to other people), their will be no impact on the local modified files. The whole lot can then be pushed back to GitHub.

Where common files or files in directories outside an individual’s development folder, these must be managed by the Lead.

**[:arrow_up: Top](#idtop)**<!-- END OF SECTION - LINK TO TOP🔽🔽(BLANK LINE ABOVE) -->
<HR>                        <!-- END OF SECTION - SEPARATING LINE                    -->
<br>                        <!-- END OF SECTION - PADDING    🔼🔼(BLANK LINE BELOW) -->

### 17.1.1<!--  🟥H3🟥--><img width="074" height="1" src="https://psop.uk/wi-s" alt="Spacer">Managing commits

When I first started writing a Wiki, I was meticulous about commit messages *(as I am with a proper repository)*, it rapidly dawned on me that this was a pointless exercise.

This is a screen shot of part of my modification history for this Wiki:

<table name="f-17-01" align="center"><!-- FIGURE START🔽🔽(BLANK LINE ABOVE) -->
<!-- Figure row --> <tr><td>
<!-- LINK -->         <a href="./17-0000/02-images/figm-17-01.png" title="Use ctrl+click to open image in new tab">
<!-- FIGURE -->         <img width="850" src="./17-0000/02-images/figm-17-01.png" alt="Wiki development revisions">
                    </a></td></tr>
<!-- CAPTION -->    <tr><th align="center"><sup>
<!-- CAPTION TEXT -->   Figure 17.1 &mdash; Wiki development revisions
                    </sup></th></tr>
</table>                             <!-- FIGURE END  🔼🔼(BLANK LINE BELOW) -->
























<br><br>            <!-- END OF PAGE - 🟥🟥🟥🟥🟥 PADDING🔽🔽(NO BLANK LINE ABOVE) -->
<hr>                <!-- END OF PAGE - 🟥🟥🟥🟥🟥 SEPARATING LINE                   -->
<a name="idend"></a><!-- END OF PAGE – 🟥🟥🟥🟥🟥 MARKER 🔼🔼                      -->