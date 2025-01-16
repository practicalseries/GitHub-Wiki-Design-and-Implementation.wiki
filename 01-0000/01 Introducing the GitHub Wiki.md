<a name="idtop"></a><!-- TOP OF PAGE IDENTIFIER -->

<!-- PAL LOGO AND WEB ID START-->
<img width="896px" src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/ps-github-wiki-logo.svg?bxno=1436" alt="PAL Logo showing Wiki Documentation heading">
<p align="right"><img height="18px" src="https://img.shields.io/badge/Web_ID-0100--dju-blue.svg"></p>
<!-- PAL LOGO AND WEB ID END-->

# 1.&emsp;&emsp;&ensp;&puncsp;&thinsp;&thinsp;<!-- H1 -->Introducing the GitHub Wiki

## 1.1<img width="094" height="1" src="00-0000/02-images/wi-spacer.png" alt="Indent">Heading name

GitHub introduced Wikis in 2008 and they are available to every repository on GitHub (both public and private) and are accessed by clicking the <a href="#0" title="Wiki button, figure 1.1"><code>Wiki</code></a>button in the main navigation bar of the repository:

<br name="f-01-01"><!-- Leave blank line above -->        <!-- IMAGE TABLE -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/01-0000/02-images/fig-01-01.png?bxno=0936" alt="Accessing a Wiki"></td></tr>
<tr><th align="center"><sup>Figure 1.1 &mdash; Accessing a Wiki</sup></th></tr>
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

GitHub Wikis are individual to each repository and are designed to host the detailed documentation for that repository. The idea being that the documentation that lives in the repository (usually the `README.md file`) is generally used as a short introduction to the repository, explaining the purpose of the repository and providing a quick guide to how it should be used, what its requirements are and other basic information.

Or, as GitHub put it:

> A <u>README</u> should contain only the necessary information for developers to get started using and contributing to your project. Longer documentation is best suited for Wikis.

It would certainly be possible to fully document a repository by adding further document files into the repository itself (there is nothing to stop you doing so), a repository will accommodate as many Markdown files (`.md` files) as you like. **It is not, however, good practice to do this**.

By keeping the full documentation files within the repository, it means that every change to the documentation becomes a change to the repository itself (with all the required commits and comments). If the documentation is extensive (it may for example be an instruction manual or complete tutorial for the software within the project), and was contained within the main repository, there could be as many commits and branches for the documentation as there are for the software project itself.

**It is better to keep the project documentation separate from the repository software**. By doing so, changes to the software within the main repository and the maintenance of the documentation associated with the repository do not interfere with each other.

This is the purpose of the GitHub Wiki. The Wiki is attached to a particular repository, but changes to the Wiki do not add commits or changes to the repository itself. 

**Think of the Wiki as a document package (a set of pages) that accompany a particular repository**.

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
#### <!-- H4 -

You might be wondering why it is necessary for me to explain GitHub Wikis, after all, GitHub have a huge collection of documentation that contains all things GitHub — it even has a section dedicated to Wikis:

&emsp;&emsp;&emsp;<!--- Enter URL -->https://docs.github.com/en/communities/documenting-your-project-with-wikis/about-wikis
<br><br>
<br>
**So why am I bothering to do this, and what’s in it for you?**

Well, it turns out that while GitHub do indeed document Wiki pages, *they don’t document everything*. I found this out as I started developing GitHub Wikis for my own projects (you can see one here, https://github.com/practicalseries/PS2001-pal-software/wiki, *it’s still a work in progress*). 

In developing these Wikis, I realised that there are various techniques *(some might call them hacks)* to get around the limitations of GitHub Wikis. 

GitHub do provide extensive documentation for Wikis; you can find it all here: 

&emsp;&emsp;&emsp;<!--- Enter URL -->https://docs.github.com/en/enterprise-cloud@latest

Select <a href="#0" title="Get started, GitHub documentation"><code>Get started</code></a> and then <a href="#0" title="Writing on GitHub, GitHub documentation"><code>Writing on GitHub</code></a>.

There is also a style guide for GitHub documents (this is GitHub’s own style guide for its own documentation), and it has some useful tips and conventions:

&emsp;&emsp;&emsp;<!--- Enter URL -->https://docs.github.com/en/contributing

The problem with the GitHub documentation is that it doesn’t cover everything you need to know *(it doesn’t for example, explain how to have different sidebars or footers on each page, I can guarantee that this is something you will want to do)*, you will spend a great deal of time Googling things and trying to find work-arounds to get the pages looking good and working the way you want them to.

In producing my own GitHub Wikis, I found ways to overcome many of these problems, I originally had them in a template file that contained examples of the various tips and tricks that I could copy and reuse. Having done this, it occurred to me that this information might be useful to others. 

The upshot of all this is that what started as a simple template page has become a tutorial for producing GitHub Wiki files. 

In this Wiki I take you through all the basic boiler plate stuff *(the stuff covered in the GitHub documentation)*, but I also cover the things you won’t find on those pages: using folder structures within GitHub Wikis, different sidebars and footers for different pages, where to store images and data files &c. 

I’ve included everything I’ve discovered and the various work arounds, I’ve also listed some of the more useful sites that I’ve found *(clearly, I’m not the only one who found the lack of documentation frustrating)*.

I hope you find it useful.

**Michael Gledhill**<br>
Chester &mdash; October 2024

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
## 1.1.&ensp;&

GitHub Wikis *(as they are called)* are simply a set of pages where the documentation for a repository can be stored.

GitHub Wiki pages are constructed using the same markdown language used in `readme.md` files *(more or less, there are some minor differences*<a name="rn-01" href="#fn-01"><sup>💠1</sup></a>).

Every repository in GitHub can have Wiki pages, it’s a built-in function of GitHub. The Wiki option appears in the top bar of the repository, point 1 in the figure below:

<br name="f-01-02"><!-- Leave blank line above -->        <!-- IMAGE TABLE -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/01-0000/02-images/fig-01-02.png?bxno=0936" alt="Accessing a Wiki and its settings"></td></tr>
<tr><th align="center"><sup>Figure 1.2 &mdash; Accessing a Wiki and its settings</sup></th></tr>
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

Wiki pages are enabled for a new repository by default, but can be disabled if required.

To disable the Wiki option for a repository, click <a href="#0" title="Settings button, figure 1.2"><code>Settings</code></a> (point 2 in the figure above), select <a href="#0" title="General button, figure 1.3"><code>General</code></a> in the left-hand menu bar and then in the <a href="#0" title="Features button, figure 1.3"><code>Features</code></a> area (main section) untick the <a href="#0" title="Wikis tickbox, figure 1.3"><code>Wikis</code></a> box:

<br name="f-01-03><!-- Leave blank line above -->        <!-- IMAGE TABLE -->
<table align="center">
<tr><td align="center"><img" src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/01-0000/02-images/fig-01-03.png?bxno=0936" alt="Disabling a Wiki"></td></tr>
<tr><th align="center"><sup>Figure 1.3 &mdash; Disabling a Wiki</sup></th></tr>
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

> [!TIP]
> Disabling a Wiki does not delete it, it simply stops it being accessed. Re-enabling a disabled Wiki will put it back just as it was (it is even possible to push changes to a disabled Wiki from a local repository).

The second option here determines who can modify the Wiki. By default this is restricted to those users that are able to push changes to the main repository. **Unticking this box is not recommended and allows anyone to edit and change the Wiki**.

> [!NOTE]
> <a name="fn-01" href="#rn-01"><sup>💠1</sup></a>&emsp;I’m not sure why there are differences, it seems a bit arbitrary. The main difference is that the `[^1]:` footnote format available in `readme.md` files is not supported in Wikis. I will document the differences as I find them in the template section of this Wiki.<a name="fn-01" href="#rn-01">↩</a>

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
## 1.2.&ensp;&e

The way the Wiki pages work and the way they link to a repository takes a bit of getting used to. 

In its simplest form a GitHub Wiki document is just a markdown file (just like `README.md`) that lives in a separate area of a GitHub repository. In practice *(and this can be slightly hard to grasp)* it doesn’t actually get stored in the main repository (although it has the same start to its URL). For example, the `README.md` file in the PS2001-PAL Software repository has the following URL:

&emsp;&emsp;&emsp;<!--- Enter URL -->https://github.com/practicalseries/PS2001-pal-software/blob/master/README.md

The home (landing) page for the Wiki documents for the same repository is:

&emsp;&emsp;&emsp;<!--- Enter URL -->https://github.com/practicalseries/PS2001-pal-software/wiki

They both start with `https://github.com/practicalseries/PS2001-pal-software/` but the main repository is in the folder `/blob/`, the Wiki files are under a different folder `/wiki/`. This `wiki` folder is completely separate to the main folder.

If you were to clone *("fork" in GitHub terminology)* the **PS2001 PAL software** repository to a local machine, **the Wiki files would not be present within the local repository**.

The Wiki pages are in fact a repository in their own right, they are associated with the main repository (PS2001-pal-software in this case) but are not part of it.

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
## 1.3.&ensp;&emsp;

This bit is easy. To create a Wiki for a repository, all that is necessary is to create the first page (I actually think the structure for the Wiki is created when the main repository is created, it just doesn’t have any pages in it).

To create the Wiki, just create the first page (below):

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
### 1.3.1&emsp;&ems

in the main repository, click the <a href="#0" title="Wiki button, figure 1.4"><code>Wiki</code></a> link at the top.

<br name="f-01-04"><!-- Leave blank line above -->        <!-- IMAGE TABLE -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/01-0000/02-images/fig-01-04.png?bxno=0936" alt="Creating the first Wiki page"></td></tr>
<tr><th align="center"><sup>Figure 1.4 &mdash; Creating the first Wiki page</sup></th></tr>
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

This opens the create first page screen:

<br name="f-01-05"><!-- Leave blank line above -->        <!-- IMAGE TABLE -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/01-0000/02-images/fig-01-05.png?bxno=0936" alt="Create the first page"></td></tr>
<tr><th align="center"><sup>Figure 1.5 &mdash; Create the first page</sup></th></tr>
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

Click <a href="#0" title="Create the first page button, figure 1.5"><code>Create the first page</code></a> button:

This creates the main page of the Wiki; this page is always called `Home` (it’s actually called `Home.md`):

<br name="f-01-06"><!-- Leave blank line above -->        <!-- IMAGE TABLE -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/01-0000/02-images/fig-01-06.png?bxno=0936" alt=" Home page"></td></tr>
<tr><th align="center"><sup>Figure 1.6 &mdash; A new Home page</sup></th></tr>
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

The important thing to note here is the Edit mode: this is automatically set to Markdown which is usually the best options. The other choices are:
<br name="t-01-01"><!-- Leave blank line above -->        <!-- SIMPLE LIST TABLE -->
<table align="center"><!-- LIST TABLE START -->
  <tr><!-- MAIN LIST (numbered) -->
    <td>
                    &emsp; &emsp;&#x25cf;<!-- Bullet -->&emsp;&emsp;AcsiiDoc<br>
                    &emsp; &emsp;&#x25cf;<!-- Bullet -->&emsp;&emsp;Creole<br>
                    &emsp; &emsp;&#x25cf;<!-- Bullet -->&emsp;&emsp;MediaWiki<br>
                    &emsp; &emsp;&#x25cf;<!-- Bullet -->&emsp;&emsp;Org-mode<br>
                    &emsp; &emsp;&#x25cf;<!-- Bullet -->&emsp;&emsp;Pod<br>
                    &emsp; &emsp;&#x25cf;<!-- Bullet -->&emsp;&emsp;RDoc<br>
                    &emsp; &emsp;&#x25cf;<!-- Bullet -->&emsp;&emsp;Textile<br>
                    &emsp; &emsp;&#x25cf;<!-- Bullet -->&emsp;&emsp;reStructuredText<br>
    </td>
  </tr><!-- END OF MAIN LIST -->
  <tr><!-- TABLE CAPTION START -->
    <th align="center"><sup>&emsp;&emsp;&emsp;Table 1.1 &mdash; Edit modes for a Wiki page&emsp;&emsp;&emsp;</sup></th>
  </tr><!-- TABLE CAPTION END -->
</table>
<br><!-- Leave blank line below -->        <!-- SIMPLE LIST TABLE END-->

> I’m not sure if any of these are better than Markdown (they all seem to do the same things in different ways. The following site provides a fairly good summary of the differences: https://hyperpolyglot.org/lightweight-markup). From the little I have read, it seems `AsciiDoc` is the best alternative, its syntax is similar to Markdown, but it offers more features and flexibility.

> For the purpose of everything in this document, I’m using Markdown. The reason for this is that everyone who has created a repository will have used Markdown (it’s the same language used for all those `README.md` files) and will have some familiarity with it. It also means that sections of the Wiki can be directly cut and pasted into repository `.md` files without modification.

To create the page, click <a href="#0" title="Save page button, figure 1.6"><code>Save page</code></a> and that’s it, clicking the Wiki link on the top line of the repository will show the new Home page:

<br name="f-01-07" ><!-- Leave blank line above -->        <!-- IMAGE TABLE -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/01-0000/02-images/fig-01-07.png?bxno=0936" alt="The newly created Wiki Home page"></td></tr>
<tr><th align="center"><sup>Figure 1.7 &mdash; The newly created Wiki Home page</sup></th></tr>
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
### 1.3.2&emsp;&

Once a Wiki has been created (the `Home` page exists), a new page can be created by clicking the <a href="#0" title="New page button, figure 1.7"><code>New page</code></a> button (top left in <a href="#f-01-07">Figure 1.7</a> above). It opens the following editor:

<br name="f-01-08"><!-- Leave blank line above -->        <!-- IMAGE TABLE -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/01-0000/02-images/fig-01-08.png?bxno=0976" alt="Create a new Wiki Page"></td></tr>
<tr><th align="center"><sup>Figure 1.8 &mdash; Create a new Wiki Page</sup></th></tr>
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

The first thing to enter is a name for the page (this can be anything), enter it where it says <a href="#0" title="Title area, figure 1.8"><code>Title</code></a> &mdash; Point 1. In this example the page will be called “01 Introduction”.

The two tabs <a href="#0" title="Write tab, figure 1.8"><code>Write</code></a> and <a href="#0" title="Preview tab, figure 1.8"><code>Preview</code></a> (points 2 and 3) allow content to be entered and previewed (the <a href="#0" title="Preview tab, figure 1.8"><code>Preview</code></a> shows how the page will appear to anyone reading the Wiki). By default it is set to <a href="#0" title="Write tab, figure 1.8"><code>Write</code></a> and this allows the Markdown text (page content) to be entered in the Markdown box (Point 4).

When the content has been entered and previewed, the page can be saved by pressing the green <a href="#0" title="Save button, figure 1.8"><code>Save</code></a> button (point 6). The <a href="#0" title="Edit message area, figure 1.8"><code>Edit message</code></a> area (point 5) can be used to enter a message explaining the new page process (this message will be visible when looking at the page history). It is not compulsory to enter an edit message, if you don’t GitHub will create one for you (in this case “Created 01 Introduction”).

The final thing looks like this:

<br name="f-01-09"><!-- Leave blank line above -->        <!-- IMAGE TABLE -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/01-0000/02-images/fig-01-09.png?bxno=0976" alt="A new Wiki Page editor"></td></tr>
<tr><th align="center"><sup>Figure 1.9 &mdash; A new Wiki Page editor</sup></th></tr>
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

It renders like this:

<br name="f-01-10"><!-- Leave blank line above -->        <!-- IMAGE TABLE -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/01-0000/02-images/fig-01-10.png?bxno=0976" alt="The new Wiki Page"></td></tr>
<tr><th align="center"><sup>Figure 1.10 &mdash; The new Wiki Page</sup></th></tr>
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
### 1.3.3&emsp;

Editing a Wiki page is exactly the same process, just click the <a href="#0" title="Edit button, figure 1.10"><code>Edit</code></a> button. This leads to an edit page that is very similar to the create new page screen:

<br name="f-01-11"><!-- Leave blank line above -->        <!-- IMAGE TABLE -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/01-0000/02-images/fig-01-11.png?bxno=0976" alt="Edit a Wiki Page"></td></tr>
<tr><th align="center"><sup>Figure 1.11 &mdash; Edit a Wiki Page</sup></th></tr>
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

The only differences being the options to <a href="#0" title="Delete the page button, figure 1.11"><code>Delete the page</code></a> and to see the <a href="#0" title="Page history button, figure 1.11"><code>Page history page</code></a>. The page history is covered in the next section (section&nbsp;1.4.1).

Again, if changes are made, the changes are made permanent by clicking the <a href="#0" title="Save button, figure 1.11"><code>Save</code></a> button.

As before the <a href="#0" title="Edit message area, figure 1.11"><code>Edit message</code></a> area can be used to enter a message explaining the changes (this message will be visible when looking at the page history). It is not compulsory to enter an edit message, if you don’t GitHub will create one for you (in this case “Updated 01 Introduction”).

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
## 1.4.&ensp;&e

*It’s as well to get this out of the way — it’s confusing.*

Although nothing suggests this, the Wiki pages are in fact a repository in their own right. It does not form part of the main project repository and it does not use the same terminology (it says *“Save”* instead of *“Commit”*), but it is, nonetheless, a fully-fledged repository.

If the Wiki pages were cloned to a local machine (see section&nbsp;xxx), it would have a `.git` folder that stores all the commit information and respective versions. This is just like any other GitHub repository.

Every time a Wiki page is modified and *“saved”*, it is just the same as modifying a file in a standard repository and *“committing”* the changes.

This is the reason that we can view the history of a particular page in the repository.

Despite the fact that the Wiki is a repository, GitHub does not exactly treat it as such. It is not possible within GitHub to create branches (as you could with a standard repositories) and it does not have the same ability to tag commits or even view the full commit history.

GitHub will allow the history of a particular page to be viewed though:

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
### 1.4.1&emsp;&em

To view the history of a particular page, select the page in the Wiki and click <a href="#0" title="Edit button, figure 1.10"><code>Edit</code></a>, this will open the editor for the page (see <a href="#f-01-11">Figure 1.11</a>) and select <a href="#0" title="Page history button, figure 1.11"><code>Page history</code></a>. This is the history for one of the PAL Software Wiki pages:

<br name="f-01-12"><!-- Leave blank line above -->        <!-- IMAGE TABLE -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/01-0000/02-images/fig-01-12.png?bxno=0926" alt="Wiki Page history"></td></tr>
<tr><th align="center"><sup>Figure 1.12 &mdash; Wiki Page history</sup></th></tr>
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

The number on the right is the 7-digit SHA commit number (just like a normal repository).

Ticking any two of the tick boxes and selecting  <a href="#0" title="Compare revisions button, figure 1.12"><code>Compare revisions</code></a> will show the difference between the two versions of the file:

<br name="f-01-13"><!-- Leave blank line above -->        <!-- IMAGE TABLE -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/01-0000/02-images/fig-01-13.png?bxno=0926" alt="Version differences"></td></tr>
<tr><th align="center"><sup>Figure 1.13 &mdash; Version differences</sup></th></tr>
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

> [!Note]
> Unlike a standard repository, it is not possible (from within GitHub) to see all the commits for all pages in one place. For a standard repository, clicking where it says <a href="#0" title="Commits button, repository home page, top-right of file list area"><code>Commits</code></a> above the file list shows the full history of the repository and all files in it.

Once a Wiki is cloned to a local machine (see section&nbsp;2) and opened in a text editor *(VS Code is the editor of choice)* it can be viewed like any other repository and all commits can be viewed.

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
### 1.4.2&emsp;&emsp;

This is easy. It doesn’t.

**GitHub will only ever display Wiki content that is on the Master branch. All other branches are ignored and cannot be accessed.**

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
### 1.4.3&emsp;&ems

The confusion continues.

Let’s say that I logon to GitHub using the username: `practicalseries` and let’s say I now create a repository called `TestRepo`, like this:

<br name="f-01-14"><!-- Leave blank line above -->        <!-- IMAGE TABLE -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/01-0000/02-images/fig-01-14.png?bxno=0926" alt="A test repository"></td></tr>
<tr><th align="center"><sup>Figure 1.13 &mdash; A test repository</sup></th></tr>
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

It looks like this:

<br name="f-01-15"><!-- Leave blank line above -->        <!-- IMAGE TABLE -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/01-0000/02-images/fig-01-15.png?bxno=0926" alt="The new test repository"></td></tr>
<tr><th align="center"><sup>Figure 1.15 &mdash; The new test repository</sup></th></tr>
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

Now let’s add a new Wiki (Home) page, this is exactly the same as section&nbsp;1.3.1. Click <a href="#0" title="Wiki button, figure 1.4"><code>Wiki</code></a> in the main navigation bar and then click <a href="#0" title="Create the first page button, figure 1.5"><code>Create the first page</code></a> button, just go with the default (we don’t care what is on the page). Now click <a href="#0" title="Save page button, figure 1.6"><code>Save page</code></a> and the Wiki will be present.

The next thing is to access a page in the main repository and also a page in the Wiki.

Firstly, lets access the `README.md` file (by clicking on it in the file list, highlighted above), it will open in the browser window (this time I.ve shown the whole browser window):

<br name="f-01-16"><!-- Leave blank line above -->        <!-- IMAGE TABLE -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/01-0000/02-images/fig-01-16.png?bxno=0926" alt="The new test repository"></td></tr>
<tr><th align="center"><sup>Figure 1.16 &mdash; URL for a standard REPOSITORY page</sup></th></tr>
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

The URL the browser is looking at is:

&emsp;&emsp;&emsp;<!--- Enter URL -->`https://github.com/practicalseries/TestRepo/blob/master/README.md`

This is a standard format for every repository, it is made up as follows:

&emsp;&emsp;&emsp;<!--- Enter URL --> $\color{black}\large{\textsf{https:&zwj;//github.com}}$  / $\color{red}\large{\textsf{[UserName]}}$ / $\color{red}\large{\textsf{[RepositoryName]}}$ / **blob** / $\color{red}\large{\textsf{[BranchName]}}$ / $\color{red}\large{\textsf{[FolderPath]}}$ / $\color{red}\large{\textsf{[FileName]}}$ 

The important thing here is *(the surprisingly named)* **/blob** folder *(I think GitHub could have come up with a better name than “blob”)*.

If we do the same with the Wiki Home page (by clicking the <a href="#0" title="Wiki button, figure 1.16"><code>Wiki</code></a> link in the navigation bar), we get this (again I’ve shown the whole browser window):

<br name="f-01-17"><!-- Leave blank line above -->        <!-- IMAGE TABLE -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/01-0000/02-images/fig-01-17.png?bxno=0926" alt="URL for a WIKI page"></td></tr>
<tr><th align="center"><sup>Figure 1.17 &mdash; URL for a WIKI page</sup></th></tr>
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->


This time the URL the browser is looking at is:

&emsp;&emsp;&emsp;<!--- Enter URL -->`https://github.com/practicalseries/TestRepo/wiki`

This is a standard format for every GitHub Wiki, it is made up as follows:

&emsp;&emsp;&emsp;<!--- Enter URL --> $\color{black}\large{\textsf{https:&zwj;//github.com}}$  / $\color{red}\large{\textsf{[UserName]}}$ / $\color{red}\large{\textsf{[RepositoryName]}}$ / **wiki** 

The important thing here is the **/wiki** folder.

**Comparing these two URLs**, the first bit is the same for both, they both start 

&emsp;&emsp;&emsp;<!--- Enter URL --> $\color{black}\large{\textsf{https:&zwj;//github.com}}$  / $\color{red}\large{\textsf{[UserName]}}$ / $\color{red}\large{\textsf{[RepositoryName]}}$ 

It means that within the GitHub website the two are both stored under a particular username and are also stored in the same repository. **They are linked together**.

The difference is that the main repository is then stored under the directory **/blob** and the Wiki under the directory **/wiki**. 

If I clone the main repository to a local machine, the local repository contains everything inside the **/blob** folder (branches, files, all of it).

If I clone the Wiki to a local machine, the local repository contains everything inside the **/wiki** folder.

Thus the main repository and the Wiki are in the same project defined by:<br>

&emsp;&emsp;&emsp;<!--- Enter URL --> $\color{black}\large{\textsf{https:&zwj;//github.com}}$  / $\color{red}\large{\textsf{[UserName]}}$ / $\color{red}\large{\textsf{[RepositoryName]}}$ 

but they diverge into different **/blob** and **/wiki** folders after this and it is the contents of these folders that are separately cloned to a local machine.

Hence the main repository and the Wiki repository are independent of each other, but both are stored in the same parent GitHub project: <br>

&emsp;&emsp;&emsp;<!--- Enter URL --> $\color{black}\large{\textsf{https:&zwj;//github.com}}$  / $\color{red}\large{\textsf{[UserName]}}$ / $\color{red}\large{\textsf{[RepositoryName]}}$ .

In the case of this example project it is: `https://github.com/practicalseries/TestRepo`

I apologise for the convoluted explanation and I hope that it describes things sufficiently well for you to understand it. It is not the most obvious of arrangements.

> [!NOTE]
> If you're wondering how I did the coloured fonts, I explain it in section&nbsp;xxx.

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
## 1.5.&ensp;&emsp;&emsp;&ensp;&puncsp;&

GitHub Wiki pages have various standard *(and in some cases, optional)* components. These can be seen by examining the PAL Software Wiki home page as it currently appears (below):

<br name="f-01-18"><!-- Leave blank line above -->        <!-- IMAGE TABLE -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/01-0000/02-images/fig-01-18.png?bxno=0926" alt="The PAL Software Wiki home page"></td></tr>
<tr><th align="center"><sup>Figure 1.18 &mdash; The PAL Software Wiki home page</sup></th></tr>
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

The GitHub Wiki pages are all hosted and constructed by GitHub itself and GitHub applies a certain structure to the page: **Title**, **revision** information, **Contents (pages) list**, **sidebar** and **footer**.

Taking them in order:

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
### 1.5.1&emsp;&em

At the top left is the title of the particular page (point 1 in <a href="#f-01-18">Figure 1.18</a>, **Home** in this case). The title is always the name of the `.md` file containing the content of the page (in this case the file is called `Home.md` and the page title is thus “**Home**”).

Beneath the title is the revision information (point 2 in <a href="#f-01-18">Figure 1.18</a>), this again is generated by GitHub. It shows the username of the last person to edit the page, when the page was edited and how many revisions of the particular page exist.

Clicking the number of revisions (*2 revisions* in this case), will take you to the **History page** (<a href="#f-01-18">Figure 1.12</a>) and list all the changes that have been made to the particular Wiki page *(remember the Wiki is a repository in its own right)*.

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
### 1.5.2&emsp

The third point (point 3 in <a href="#f-01-18">Figure 1.18</a>) is the **Contents** or **Pages** area, this contains a list of all the pages present in the Wiki. Clicking the little arrow on the left will expand the page and list all the headings within it, for the PAL Software Wiki it looks like this:

<br name="f-01-19"><!-- Leave blank line above -->        <!-- IMAGE TABLE -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/01-0000/02-images/fig-01-19.png?bxno=0927" alt="The Wiki contents page"></td></tr>
<tr><th align="center"><sup>Figure 1.19 &mdash; The Wiki contents page</sup></th></tr>
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

When expanded, the headings within a page are shown in black *(it irritates me the way these headings break across lines)*.

I’ll say right from the start I’m not a fan of the default Contents area and I don’t use it. It would be nice if there was a way to turn it off.

I can see what GitHub is doing, it is making sure that all the pages in the Wiki are accessible, the problem I have is the way it does it:

The order of the pages in the Pages area is listed in alphanumeric order (based on the ASCII table https://www.ascii-code.com/). 

Let’s say that a Wiki numbers its pages by Chapter and Section and has multiple instances of each, then the following pages:

&emsp;&emsp;&emsp;`5.5 The fifth section in chapter five`

And

&emsp;&emsp;&emsp;`5.10 The tenth section in chapter five`

Would appear in the Pages area as:

<br name="f-01-20"><!-- Leave blank line above -->        <!-- IMAGE TABLE -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/01-0000/02-images/fig-01-20.png?bxno=0927" alt="Pages listed in the wrong order"></td></tr>
<tr><th align="center"><sup>Figure 1.20 &mdash; Pages listed in the wrong order</sup></th></tr>
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

I.e. the *5.10* Section appears before the *5.5* Section. GitHub puts them in the wrong order.

It’s even worse if there are no section numbers and the pages are just given a title. Under these circumstances the pages will appear in alphabetical order and this is probably not the order that is required.

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
### 1.5.3&emsp;&ems

The best way to get around the problem is to give pages a numbering structure, let’s say Chapter, Section and Division, each being a two-digit number with leading zeros. 

This can be seen in the following example:

<br name="f-01-21"><!-- Leave blank line above -->        <!-- IMAGE TABLE -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/01-0000/02-images/fig-01-21.png?bxno=0927" alt="Pages listed in the right order"></td></tr>
<tr><th align="center"><sup>Figure 1.21 &mdash; Pages listed in the right order</sup></th></tr>
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

The key is to always use leading zeros. This arrangement always works.

To summarise **the rules for naming Wiki pages** are:
<table align="center"><!-- LIST TABLE START -->

  <tr><!-- MAIN LIST (numbered) -->
    <td>&emsp;</td>
    <td colspan="2">
      <ol>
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
    
  <tr>
    <th> </th>
    <th> </th>
    <th align="left"><sup>Table 1.2 &mdash; The rules for naming Wiki pages</sup></th>
  </tr>
</table><!-- LIST TABLE END -->

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
## 1.6.&ensp;&

The sidebar and footer are optional components of the GitHub Wiki and are configurable by the user.

In <a href="#f-01-18">Figure 1.18</a>, the sidebar (point 4) is located in the top-right area below the GitHub generated Contents/pages section. The footer is at the bottom of the page (point 5).

By default there will be no sidebar or footer.

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
### 1.6.1&emsp;&emsp;&emsp;&ensp;&nbsp;&nbsp;&

In the simplest terms, a sidebar is a common area to top-right of all Wiki document pages. When you create a sidebar (see below), that sidebar will appear on every page in the Wiki. 

Similarly, a footer is a common area that will, once created, appear at the bottom of every page in the Wiki.

> [!note]
> Creating a sidebar or footer with GitHub gives the same sidebar and footer on every page (all pages have exactly the same sidebar and exactly the same footer) — section&nbsp;xxx explains how to create individual sidebars and footers for each Wiki page.

GitHub, I think, intends the sidebar to hold a custom navigation list that allows the user to specify the order in which pages appear &c. The footer is intended to hold common information such as a colophon, copyright and licence message.

GitHub intends the sidebar and footer to be simple elements that are common to all pages.

This approach may be fine for GitHub, but the PAL Software Wiki needs something a bit more advanced. The navigation tables shown in <a href="#f-01-18">Figure 1.18</a> above (with the arrows and home symbol) take the user to previous or next chapters and pages, consequently, these have to be adaptable from one page to the next and this requires each page to have unique *(ish)* sidebars and footers.

It is possible to have separate sidebars and footers on each page. GitHub, however, does not explain how to do it. This Wiki contains a full description of how to have different sidebars and footers for each Wiki page, it is explained fully in section&nbsp;xxx.

First of all let’s examine what GitHub intended with a sidebar and a footer:

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
### 1.6.2&emsp;&emsp

If no sidebar or footer exists, GitHub will prompt for them to be made on the Home page:

<br name="f-01-22"><!-- Leave blank line above -->        <!-- IMAGE TABLE -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/01-0000/02-images/fig-01-22.png?bxno=0927" alt="Creating a sidebar or footer"></td></tr>
<tr><th align="center"><sup>Figure 1.22 &mdash; Creating a sidebar or footer</sup></th></tr>
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

Clicking either option will open the correct editor and allow entries to be made.

Sidebars and footers that already exist can be edited from the home page by clicking the pencil symbols at the top right of each area (highlighted below for the sidebar):

<br name="f-01-23"><!-- Leave blank line above -->        <!-- IMAGE TABLE -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/01-0000/02-images/fig-01-23.png?bxno=0927" alt="Editing a sidebar or footer"></td></tr>
<tr><th align="center"><sup>Figure 1.23 &mdash; Editing a sidebar or footer</sup></th></tr>
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

Creating a sidebar or footer using this method creates common sidebars and footers that are visible on every page of the Wiki. Section&nbsp;xxx explains how to create individual sidebar and footer areas for each page.

<br><br><!--END OF PAGE PADDING -->
<hr><!-- BOTTOM LINE (END OF PAGE) -->
<a name="idend"></a><!-- END OF PAGE IDENTIFIER -->

