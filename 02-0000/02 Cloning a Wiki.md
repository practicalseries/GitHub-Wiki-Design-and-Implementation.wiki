<a name="idtop"></a><!-- TOP OF PAGE IDENTIFIER -->

<!-- PAL LOGO AND WEB ID START-->
<img width="896" src="./ps-github-wiki-logo.svg?bxno=1437" alt="PAL Logo showing Wiki Documentation heading">
<p align="right"><img height="18px" src="https://img.shields.io/badge/Web_ID-0200--djy-blue.svg"></p>
<!-- PAL LOGO AND WEB ID END-->

# 2.&emsp;&emsp;&emsp;<!-- H1 -->Cloning a Wiki

Cloning a Wiki simply means copying the Wiki to a local machine where it can be edited in a text editor ([Visual Studio Code](https://code.visualstudio.com/) for example) that usually offers more facilities than the basic GitHub web-based editor. Changes made on the local machine can be *“pushed”* back to GitHub where they will appear within the Wiki.

**[:arrow_up: Top](#idtop)**<!-- END OF SECTION - LINK TO TOP       (LEAVE BLANK LINE ABOVE) -->
<HR>                        <!-- END OF SECTION - SEPARATING LINE                            -->
<br>                        <!-- END OF SECTION - PADDING           (LEAVE BLANK LINE BELOW) -->

## 2.1.&ensp;&emsp;&emsp;&ensp;&puncsp;&thinsp;&thinsp;<!-- H2 -->Why clone a Wiki to a local machine?

Unless your Wiki is very short and simple, you will almost certainly want to clone it to your local machine.

The GitHub Wiki editor is rudimentary, it has only basic editing facilities, it cannot search and replace in multiple files, it does not have syntax highlighting<a name="rn-01" href="#fn-01"><sup>💠1</sup></a> and it does not allow folder structures to be created. A fully fledged text editor such as VS Code has all these things: text editors generally have flexible preview facilities, proper search and replace (within and across multiple files), file and folder management, they also (usually) have some form of extensions that can be added to give additional facilities (version control interfaces, image file previews &c.).

Life is much easier using a proper text editor rather than the GitHub editor.

That said, it is not the main reason for cloning a Wiki. **The main reason for cloning a Wiki to a local machine is it allows a folder structure to be applied to the Wiki** and this is essential for what we will do later on (it allows different sidebars and footers for each Wiki page). 

> [!NOTE]
> <a name="fn-01" href="#rn-01"><sup>💠1</sup></a>&emsp;Syntax highlighting visually colours elements of the text making it easier to navigate and identify errors.<a name="fn-01" href="#rn-01">↩</a>

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
## 2.2.&ensp;&emsp;&emsp;&ensp;&nbsp;&thinsp;<!-- H2 -->How to clone a Wiki to a local machine

The Wiki repository can be cloned locally to a PC using the <a href="#0" title="clone this wiki locally link, figure 2.1"><code>clone this wiki locally</code></a> link on any Wiki page: 

<br name="f-02-01"><!-- Leave blank line above -->        <!-- IMAGE TABLE START -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/02-0000/02-images/fig-02-01.png?bxno=0937" alt="Clone a local copy of a Wiki"></td></tr>
<tr><th align="center"><sup>Figure 2.1 &mdash; Clone a local copy of a Wiki</sup></th></tr><!-- CAPTION -->
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

Clicking the link copies the wiki link to the clipboard, in this case it is:

&emsp;&emsp;&emsp;https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation.wiki.git

To make a local copy of this repository using VS Code do the following:

<br name="t-02-01">
<table align="center"><!-- SIMPLE LIST TABLE START -->
  <tr><!-- MAIN LIST POINTS -->
    <td>
                    &emsp; &emsp;1&emsp;&emsp;Open a new VS Code window and do the following:<br><br>
                    &emsp; &emsp;2&emsp;&emsp;Select Source Control (in the left bar), <code>Ctrl+Shift+G</code><br><br>
                    &emsp; &emsp;3&emsp;&emsp;Select Clone Repository <br><br>
                    &emsp; &emsp;4&emsp;&emsp;Paste the link above into the editor as shown below:<br>
    </td>
  </tr><!-- END OF MAIN LIST -->
    <tr><td align="center"><img name="f-02-02" width="780" src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/02-0000/02-images/fig-02-02.png?bxno=0937" alt="Clone a local copy of a Wiki"><br><strong><sup>Figure 2.2 &mdash; Clone a local copy of a Wiki</sup></strong></td></tr><!-- CAPTION -->

  <tr><!-- MAIN LIST POINTS -->
    <td>
                    <br>&emsp; &emsp;5&emsp;&emsp;Hit enter and when prompted select a repository location on the local machine &mdash; this was mine:<br>
                    <sup>(Only select the parent directory, VS Code will make the subdirectory that contains the Wiki, it will have the same name as the repository with which the Wiki is associated with <code>.WIKI</code> at the end, spaces in the name will be replaced by dashes, in this case it is the folder: <code> GITHUB-WIKI-DESIGN-AND-IMPLEMENTATION.WIKI</code>).</sup><br>
    </td>
  </tr><!-- END OF MAIN LIST -->
    <tr><td align="center"><img name="f-02-03" src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/02-0000/02-images/fig-02-03.png?bxno=0937" alt="A local copy of the Wiki"><br><strong><sup>Figure 2.3 &mdash; A local copy of the Wiki</sup></strong></td></tr><!-- CAPTION -->
  </tr><!-- END OF MAIN LIST -->

   <tr><!-- MAIN LIST POINTS -->
    <td>
                    <br>&emsp; &emsp;6&emsp;&emsp;At the next prompt, open the repository, it looks like this:
    </td>
  </tr><!-- END OF MAIN LIST -->
    <tr><td align="center"><img name="f-02-04" width="780" src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/02-0000/02-images/fig-02-04.png?bxno=0937" alt="A local copy of the Wiki in VS Code"><br><strong><sup>Figure 2.4 &mdash; A local copy of the Wiki in VS Code</sup></strong></td></tr><!-- CAPTION -->
  </tr><!-- END OF MAIN LIST -->
</table>
<br><!-- Leave blank line below -->        <!-- SIMPLE LIST TABLE END-->


This is now a cloned copy of the Wiki on a local machine.

It looks like this:

<br><!-- Leave blank line above -->        <!-- IMAGE TABLE START -->
<table align="center">
<tr><td align="center"><img name="f-02-05" src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/02-0000/02-images/fig-02-05.png?bxno=0937" alt="A local copy of the Wiki file explorer"></td></tr>
<tr><th align="center"><sup>Figure 2.5 &mdash; A local copy of the Wiki file explorer</sup></th></tr><!-- CAPTION -->
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

In the image above it is possible to see the `.git` folder, this is the standard folder for a git repository, it was created by GitHub when we created the first Wiki page &mdash; *the Wiki is indeed its own repository.*

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
## 2.3.&ensp;&emsp;&emsp;&ensp;&nbsp;&thinsp;<!-- H2 -->Pushing local Wiki changes back to GitHub

Cloning a Wiki onto a local machine, provides a copy of the Wiki on that machine. This can now be edited and modified as required locally.

At some point, those modified (or new) files must be sent back to GitHub so that it can be displayed when the Wiki button is pressed. So how is this done?

The first thing is you must have a GitHub account that has access to the parent repository. In this instance, I’m assuming you have a GitHub account *(you wouldn’t be able to create a repository without one)* and I’m also assuming that the Wiki in question is one you have created in your own repository *(or in a repository to which you have full read/write permissions)*.

I will take you through this from the point of view of using VS Code as your text editor and that you are not signed into any accounts via VS Code (if it is a clean install of VS Code, you won’t be signed into anything). I’m also assuming that Git has been installed on your machine.

> [!TIP]
> Git is the local version of GitHub, it’s a bastard to use but must be installed to allow VS Code to interface with a GitHub repository. Git can be installed from this link: https://git-scm.com/, just click <a href="#0" title="Git Download button, in the monitor"><code>Download</code></a> in the monitor icon. I have a guide that takes you through the installation of Git on your PC, you can find it here: https://www.practicalseries.com/1002-vcs/03-00-install.html#js--000000 don’t worry about SSH keys, you won’t need them for this.

Having cloned the repository (see the previous section), there is a copy of it on the local machine. At this point I’m assuming it is just the Home page created in section&nbsp;1.3.1, it looks like this in VS Code:

<br name="f-02-06"><!-- Leave blank line above -->        <!-- IMAGE TABLE START -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/02-0000/02-images/fig-02-04.png?bxno=0937" alt="The cloned Home page in VS Code"></td></tr>
<tr><th align="center"><sup>Figure 2.6 &mdash; The cloned Home page in VS Code</sup></th></tr><!-- CAPTION -->
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

It just has one line in it.

Change the text in the line as follows (point 1):

<br name="f-02-07"><!-- Leave blank line above -->        <!-- IMAGE TABLE START -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/02-0000/02-images/fig-02-07.png?bxno=0937" alt="Modified Home page"></td></tr>
<tr><th align="center"><sup>Figure 2.7 &mdash; Modified Home page</sup></th></tr><!-- CAPTION -->
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

VS Code detects this change and indicates it as the number 1 over the Source Control icon (point 2).

Click the source control and it shows the status of the modified files in the repository:

<br name="f-02-08"><!-- Leave blank line above -->        <!-- IMAGE TABLE START -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/02-0000/02-images/fig-02-08.png?bxno=0937" alt="Changed files"></td></tr>
<tr><th align="center"><sup>Figure 2.8 &mdash; Changed files</sup></th></tr><!-- CAPTION -->
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

The Home page is showing as a changed file, before the changes can be added to the repository, it must be “staged” *(Git terminology for marking a file as ready to be added to the repository)*. To stage the file, click the plus sign in the changes area (highlighted above).

It now looks like this:

<br name="f-02-09"><!-- Leave blank line above -->        <!-- IMAGE TABLE START -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/02-0000/02-images/fig-02-09.png?bxno=0937" alt="Staged files"></td></tr>
<tr><th align="center"><sup>Figure 2.9 &mdash; Staged files</sup></th></tr><!-- CAPTION -->
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

The file is now staged and ready to be *“committed”* (this means stored in the repository, this is the same as saving the Wiki page in GitHub).

**At this point there is something irritating that must be done before we commit the changes and send them back to GitHub. We must first record our GitHub username and email address. See below:**

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
### 2.3.1&emsp;&emsp;&emsp;&ensp;&nbsp;&puncsp;&hairsp;<!-- H3 -->Configuring the Git username and email address

This is a bit convoluted and it is a requirement of the Git version control system (installed on your PC) and has nothing at all to do with GitHub. Git won’t allow changes to be committed to a repository *(and at this point it is the Git application on your local PC that is in control of the local repository, VS Code is just a wrapper that interfaces with Git)* without it having a username and email address for the user making the changes.

Now Git is horrible, it is a command line interface with absolutely no redeeming features. No one likes to use it, but in this instance, we have to give it some information and this can be done through the VS Code terminal.

In VS code, select <a href="#0" title="Terminal button, figure 2.10"><code>Terminal</code></a> in the menu bar, select <a href="#0" title="New terminal button, figure 2.10"><code>New terminal</code></a> and the terminal window will open at the bottom-right:

<br name="f-02-10"><!-- Leave blank line above -->        <!-- IMAGE TABLE START -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/02-0000/02-images/fig-02-10.png?bxno=0937" alt="VS Code terminal"></td></tr>
<tr><th align="center"><sup>Figure 2.10 &mdash; VS Code terminal</sup></th></tr><!-- CAPTION -->
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

Next, we have to issue two commands to Git using the peculiar terminology common to it. 

First, we must give it a user name *(this should be the same as the username for your GitHub account)*, the command is

&emsp;&emsp;&emsp;`git config --global user.name "[UserName]"`

In my case my username is `mgledhill` so I enter:

&emsp;&emsp;&emsp;`git config --global user.name "mgledhill"`

Next, it needs an email address *(any will do)*, the command is

&emsp;&emsp;&emsp;`git config --global email "[EmailAddress]"`

In my case my email is `git@practicalseries.com` so I enter:

&emsp;&emsp;&emsp;`git config --global email "git@practicalseries.com"`

In both cases, you will get no response from Git *(no news is good news with Git)*.

In my case it looks like this

<br name="f-02-11"><!-- Leave blank line above -->        <!-- IMAGE TABLE START -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/02-0000/02-images/fig-02-11.png?bxno=0937" alt="Git username and email"></td></tr>
<tr><th align="center"><sup>Figure 2.11 &mdash; Git username and email</sup></th></tr><!-- CAPTION -->
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

**NOTE: You only have to do this once.**

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
### 2.3.2&emsp;&emsp;&emsp;&emsp;<!-- H3 -->Committing the changes and synchronising with GitHub

With the username and email address configured, the modified files can now be committed to the local repository.

To do this, enter a message in the box above the blue "Commit" button (it can be anything you like) and then press <a href="#0" title="Commit button, figure 2.12"><code>Commit</code></a>:

<br name="f-02-12"><!-- Leave blank line above -->        <!-- IMAGE TABLE START -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/02-0000/02-images/fig-02-12.png?bxno=0937" alt="Commit the change"></td></tr>
<tr><th align="center"><sup>Figure 2.12 &mdash; Commit the change</sup></th></tr><!-- CAPTION -->
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

VS Code will now ask you to synchronise the files with GitHub *(this is called a “push or pushing” in GitHub terminology)*:

<br name="f-02-13"><!-- Leave blank line above -->        <!-- IMAGE TABLE START -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/02-0000/02-images/fig-02-13.png?bxno=0937" alt="Synchronise changes"></td></tr>
<tr><th align="center"><sup>Figure 2.13 &mdash; Synchronise changes</sup></th></tr><!-- CAPTION -->
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

When you try to do this for the first time, you will be prompted to login to GitHub to verify your status (again you will only have to do this once).

Click the <a href="#0" title="Sync changes button, figure 2.13"><code>Sync changes</code></a> button

This will open a window asking you to sign in to GitHub:

<br name="f-02-14"><!-- Leave blank line above -->        <!-- IMAGE TABLE START -->
<table align="center">
<tr><td align="center"><img width="422" src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/02-0000/02-images/fig-02-14.png?bxno=0937" alt="GitHub prompt to sign in"></td></tr>
<tr><th align="center"><sup>Figure 2.14 &mdash; GitHub prompt to sign in</sup></th></tr><!-- CAPTION -->
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

Click <a href="#0" title="Sign in with your browser button, figure 2.14"><code>Sign in with your browser</code></a> (unless you have a code). This opens the GitHub sign in screen, enter your credentials:

<br name="f-02-15"><!-- Leave blank line above -->        <!-- IMAGE TABLE START -->
<table align="center">
<tr><td align="center"><img width="422" src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/02-0000/02-images/fig-02-15.png?bxno=0937" alt="GitHub sign in"></td></tr>
<tr><th align="center"><sup>Figure 2.15 &mdash; GitHub sign in</sup></th></tr><!-- CAPTION -->
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

You can use a passkey if you have one set up, otherwise it will text a code to your mobile phone. Enter your details and click <a href="#0" title="Sign in button, figure 2.13"><code>Sign in</code></a> and enter the **authorisation code** that has been sent to you:

<br name="f-02-16"><!-- Leave blank line above -->        <!-- IMAGE TABLE START -->
<table align="center">
<tr><td align="center"><img width="422" src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/02-0000/02-images/fig-02-16.png?bxno=0937" alt="Authorisation code"></td></tr>
<tr><th align="center"><sup>Figure 2.16 &mdash; Authorisation code</sup></th></tr><!-- CAPTION -->
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

That’s it, you can now close the browser and VS Code will sync the changes.

If you now open the Wiki in a browser, you will see the changes. It looks like this:

<br name="f-02-17"><!-- Leave blank line above -->        <!-- IMAGE TABLE START -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/02-0000/02-images/fig-02-17.png?bxno=0938" alt="The modified page on GitHub"></td></tr>
<tr><th align="center"><sup>Figure 2.17 &mdash; The modified page on GitHub</sup></th></tr><!-- CAPTION -->
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

<br><br><!--END OF PAGE PADDING -->
<hr><!-- BOTTOM LINE (END OF PAGE) -->
<a name="idend"></a><!-- END OF PAGE IDENTIFIER -->