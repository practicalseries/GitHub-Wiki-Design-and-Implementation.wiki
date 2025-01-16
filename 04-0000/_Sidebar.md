### Wiki contents&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&ensp;&thinsp;&hairsp;&puncsp;<img height="15px" src="https://img.shields.io/badge/loc-0400-808080.svg"></p>

<table align="center"><tr><!-- NAVIGATION BAR -->
        <td align="center"><!-- PREVIOUS PAGE -->
                <a class="hlink" href="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/03-Imposing-a-folder-structure-on-a-Wiki">
                <img height="30px" src="https://psop.uk/wi-l" alt="Previous page" title="Previous page"></a></td>
        <td align="center"><!-- PREVIOUS CHAPTER -->
                <a class="hlink" href="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/03-Imposing-a-folder-structure-on-a-Wiki">
                <img height="30px" src="https://psop.uk/wi-u" alt="Previous chapter" title="Previous chapter"></a></td>
        <td align="center"><!-- HOME -->
                <a class="hlink" href="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki">
                <img height="30px" src="https://psop.uk/wi-h" alt="Home" title="Home"></a></td>
        <td align="center"><!-- NEXT CHAPTER -->
                <a class="hlink" href="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/05-Markdown,-GitHub-Markdown-and-HTML">
                <img height="30px" src="https://psop.uk/wi-d" alt="Next chapter" title="Next chapter"></a></td>
        <td align="center"><!-- NEXT PAGE -->
                <a class="hlink" href="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/05-Markdown,-GitHub-Markdown-and-HTML">
                <img height="30px" src="https://psop.uk/wi-r" alt="Next page" title="Next page"></a></td>
</tr></table>

<!-- PAGE REFERENCES FOR LINKS
https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/
Home
CaseNotes
Licence
01-Introducing-the-GitHub-Wiki
02-Cloning-a-Wiki
03-Imposing-a-folder-structure-on-a-Wiki
04-Different-sidebars-and-footers-for-Wiki-pages
05-Markdown,-GitHub-Markdown-and-HTML
06-Basic-Markdown-and-text-formatting
06.09-Markdown-lists
99-Template
App-A-HTML-escape-characters
App-B-Emoji-list
App-B.03-Emoji-by-Unicode
App-C-Segoe-Character-Set
App-C.02-Segoe-Character-Set
App-C.03-Segoe-Character-Set
App-C.03-Segoe-Character-Set
-->

<!-- HOME -->
&emsp;&emsp;&ensp;&thinsp;&hairsp;<a href="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/">Home</a>

<!-- CASENOTES -->
&emsp;&emsp;&ensp;&thinsp;&hairsp;<a href="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/CaseNotes">Casenotes</a>


<details><!-- LICENCE -->
<summary>&emsp;&ensp;&nbsp;<a href="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/licence">The licences and other details</a>
</summary><!-- BLANK LINE BELOW -->

&emsp;&emsp;&emsp;&emsp;&emsp;&ensp; [The Licence](licence#the-licence)<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&ensp; [Why did I choose the MIT Licence?](licence#why-did-i-choose-the-mit-licence)<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&ensp; [Permissive licences](licence#permissive-licences)<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&ensp; [Copyleft licence](licence#copyleft-licence)<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&ensp; [Limiting liabilities](licence#limiting-liabilities)<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&ensp; [Which licence to use?](licence#which-licence-to-use)<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&ensp; [A note on spelling](licence#a-note-on-spelling-licence-or-license)<br>
</details>

<details><!-- SECTION 01 -->
<summary><a href="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/01-Introducing-the-GitHub-Wiki">1.&emsp;Introducing the GitHub Wiki</a>
</summary><!-- BLANK LINE BELOW -->

&emsp;&emsp;&emsp;&emsp;&emsp; &hairsp;&thinsp;&thinsp;[A note by the Author](01-Introducing-the-GitHub-Wiki#a-note-by-the-author)<br>
&emsp;&emsp;&thinsp;[1.1. &emsp;&hairsp; &hairsp; What are GitHub Wiki pages?](01-Introducing-the-GitHub-Wiki#11what-are-github-wiki-pages)<br>
&emsp;&emsp;&thinsp;[1.2. &emsp;&hairsp; &hairsp; Understanding the Wiki pages](01-Introducing-the-GitHub-Wiki#12understanding-the-wiki-pages)<br>
&emsp;&emsp;&thinsp;[1.3. &emsp;&hairsp; &hairsp; Creating a Wiki for a repository](01-Introducing-the-GitHub-Wiki#13creating-a-wiki-for-a-repository)<br>
&emsp;&emsp;&thinsp;[1.3.1 &ensp;&nbsp;&nbsp;&puncsp;Creating the first Wiki page](01-Introducing-the-GitHub-Wiki#131creating-the-first-wiki-page)<br>
&emsp;&emsp;&thinsp;[1.3.2 &ensp;&nbsp;&nbsp;&puncsp;Creating additional pages](01-Introducing-the-GitHub-Wiki#132creating-additional-pages)<br>
&emsp;&emsp;&thinsp;[1.3.3 &ensp;&nbsp;&nbsp;&puncsp;Editing a Wiki page](01-Introducing-the-GitHub-Wiki#133editing-a-wiki-page)<br>
&emsp;&emsp;&thinsp;[1.4. &emsp;&hairsp; &hairsp; The Wiki is its own repository](01-Introducing-the-GitHub-Wiki#14the-wiki-is-its-own-repository)<br>
&emsp;&emsp;&thinsp;[1.4.1 &ensp;&nbsp;&nbsp;&puncsp;Viewing a Wiki page history](01-Introducing-the-GitHub-Wiki#141viewing-a-wiki-page-history)<br>
&emsp;&emsp;&thinsp;[1.4.2 &ensp;&nbsp;&nbsp;&puncsp;How GitHub handles Wiki branches](01-Introducing-the-GitHub-Wiki#142how-github-handles-wiki-branches)<br>
&emsp;&emsp;&thinsp;[1.4.3 &ensp;&nbsp;&nbsp;&puncsp;The Wiki link to the main repository](01-Introducing-the-GitHub-Wiki#143the-wiki-and-its-link-to-the-main-repository)<br>
&emsp;&emsp;&thinsp;[1.5. &emsp;&hairsp; &hairsp; Basic components of a Wiki](01-Introducing-the-GitHub-Wiki#15basic-components-of-a-wiki)<br>
&emsp;&emsp;&thinsp;[1.5.1 &ensp;&nbsp;&nbsp;&puncsp;Title bar and revision](01-Introducing-the-GitHub-Wiki#151title-bar-and-revision)<br>
&emsp;&emsp;&thinsp;[1.5.2 &ensp;&nbsp;&nbsp;&puncsp;Contents area](01-Introducing-the-GitHub-Wiki#152contents-area)<br>
&emsp;&emsp;&thinsp;[1.5.3 &ensp;&nbsp;&nbsp;&puncsp;Listing pages in the order you want](01-Introducing-the-GitHub-Wiki#153listing-pages-in-the-order-you-want)<br>
&emsp;&emsp;&thinsp;[1.6. &emsp;&hairsp; &hairsp; Sidebars and footers](01-Introducing-the-GitHub-Wiki#16sidebars-and-footers)<br>
&emsp;&emsp;&thinsp;[1.6.1 &ensp;&nbsp;&nbsp;&puncsp;What are sidebars and footers?](01-Introducing-the-GitHub-Wiki#161what-are-sidebars-and-footers)<br>
&emsp;&emsp;&thinsp;[1.6.2 &ensp;&nbsp;&nbsp;&puncsp;Create a sidebar or footer in GitHub](01-Introducing-the-GitHub-Wiki#162create-a-sidebar-or-footer-in-github)<br>
</details>


<details><!-- SECTION 02 -->
<summary><a href="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/02-Cloning-a-Wiki">2.&emsp;Cloning a Wiki</a>
</summary><!-- BLANK LINE BELOW -->

&emsp;&emsp;&thinsp;[2.1. &emsp;&hairsp; &hairsp; Why clone a Wiki?](02-Cloning-a-Wiki#21why-clone-a-wiki-to-a-local-machine)<br>
&emsp;&emsp;&thinsp;[2.2. &emsp;&hairsp; &hairsp; How to clone a Wiki](02-Cloning-a-Wiki#22how-to-clone-a-wiki-to-a-local-machine)<br>
&emsp;&emsp;&thinsp;[2.3. &emsp;&hairsp; &hairsp; Pushing changes to GitHub](02-Cloning-a-Wiki#23pushing-wiki-changes-back-to-github)<br>
&emsp;&emsp;&thinsp;[2.3.1 &ensp;&nbsp;&nbsp;&puncsp;Configuring the Git credentials](02-Cloning-a-Wiki#231configuring-the-git-username-and-email-address)<br>
&emsp;&emsp;&thinsp;[2.3.2 &ensp;&nbsp;&nbsp;&puncsp;Commit and synchronise to GitHub](02-Cloning-a-Wiki#232committing-the-changes-and-synchronising-with-github)<br>
</details>



<details><!-- SECTION 03 -->
<summary><a href="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/03-Imposing-a-folder-structure-on-a-Wiki">3.&emsp;Imposing a folder structure on a Wiki</a>
</summary><!-- BLANK LINE BELOW -->

&emsp;&emsp;&thinsp;[3.1. &emsp;&hairsp; &hairsp; The default arrangement](03-Imposing-a-folder-structure-on-a-Wiki#31the-default-arrangement)<br>
&emsp;&emsp;&thinsp;[3.2. &emsp;&hairsp; &hairsp; Create a sidebar or footer locally](03-Imposing-a-folder-structure-on-a-Wiki#32create-a-sidebar-or-footer-locally)<br>
&emsp;&emsp;&thinsp;[3.3. &emsp;&hairsp; &hairsp; A practical Wiki folder structure](03-Imposing-a-folder-structure-on-a-Wiki#33a-practical-wiki-folder-structure)<br>
&emsp;&emsp;&thinsp;[3.3.1 &ensp;&nbsp;&nbsp;&puncsp;Page Numbering in the structure](03-Imposing-a-folder-structure-on-a-Wiki#331page-numbering-in-the-wiki-structure)<br>
&emsp;&emsp;&thinsp;[3.3.2 &ensp;&nbsp;&nbsp;&puncsp;Rules for page numbering](03-Imposing-a-folder-structure-on-a-Wiki#322rules-for-page-numbering)<br>
&emsp;&emsp;&thinsp;[3.3.3 &ensp;&nbsp;&nbsp;&puncsp;Subfolder names for Wiki pages](03-Imposing-a-folder-structure-on-a-Wiki#333subfolder-names-for-wiki-pages)<br>
&emsp;&emsp;&thinsp;[3.3.4 &ensp;&nbsp;&nbsp;&puncsp;Page names for Wiki pages](03-Imposing-a-folder-structure-on-a-Wiki#334page-names-for-wiki-pages)<br>
&emsp;&emsp;&thinsp;[3.3.5 &ensp;&nbsp;&nbsp;&puncsp;Storing images and other data](03-Imposing-a-folder-structure-on-a-Wiki#335storing-images-and-other-data)<br>
</details>


<details><!-- SECTION 04 -->
<summary><a href="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/04-Different-sidebars-and-footers-for-Wiki-pages">4.&emsp;Different sidebars and footers for pages</a>
</summary><!-- BLANK LINE BELOW -->

&emsp;&emsp;&thinsp;[4.1. &emsp;&hairsp; &hairsp; How to use sidebars](04-Different-sidebars-and-footers-for-Wiki-pages#41how-to-use-sidebars)<br>
&emsp;&emsp;&thinsp;[4.1.1 &ensp;&nbsp;&nbsp;&puncsp;The PracticalSeries sidebar](04-Different-sidebars-and-footers-for-Wiki-pages#411the-practicalseries-sidebar)<br>
&emsp;&emsp;&thinsp;[4.2. &emsp;&hairsp; &hairsp; How to use footers](04-Different-sidebars-and-footers-for-Wiki-pages#42how-to-use-footers)<br>
&emsp;&emsp;&thinsp;[4.2.1 &ensp;&nbsp;&nbsp;&puncsp;The PracticalSeries footer](04-Different-sidebars-and-footers-for-Wiki-pages#421the-practicalseries-footer)<br>
</details>


<details><!-- SECTION 05 -->
<summary><a href="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/05-Markdown,-GitHub-Markdown-and-HTML">5.&emsp;Basic Markdown and text formatting</a>
</summary><!-- BLANK LINE BELOW -->

&emsp;&emsp;&emsp;&emsp;&emsp;&ensp; [A note by the Author](05-Markdown,-GitHub-Markdown-and-HTML#a-note-by-the-author)<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&ensp; [Some useful Markdown sites](05-Markdown,-GitHub-Markdown-and-HTML#some-useful-markdown-sites)<br>
&emsp;&emsp;&thinsp;[5.1. &emsp;&hairsp; &hairsp; An overview of Markdown](05-Markdown,-GitHub-Markdown-and-HTML#51an-overview-of-markdown)<br>
&emsp;&emsp;&thinsp;[5.2. &emsp;&hairsp; &hairsp; How Markdown works ](05-Markdown,-GitHub-Markdown-and-HTML#52how-markdown-works)<br>
&emsp;&emsp;&thinsp;[5.3. &emsp;&hairsp; &hairsp; Markdown flavours ](05-Markdown,-GitHub-Markdown-and-HTML#53markdown-flavours)<br>
&emsp;&emsp;&thinsp;[5.3.1 &ensp;&nbsp;&nbsp;&puncsp;GitHub Flavoured Markdown (GFM)](05-Markdown,-GitHub-Markdown-and-HTML#531github-flavoured-markdown-gfm)<br>
&emsp;&emsp;&thinsp;[5.4. &emsp;&hairsp; &hairsp; HTML and Markdown ](05-Markdown,-GitHub-Markdown-and-HTML#54html-and-markdown)<br>
&emsp;&emsp;&thinsp;[5.4.1 &ensp;&nbsp;&nbsp;&puncsp;HTML with GitHub Markdown](05-Markdown,-GitHub-Markdown-and-HTML#541html-with-github-markdown)<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&ensp; [GFM Blacklisted HTML tags](05-Markdown,-GitHub-Markdown-and-HTML#gfm-blacklisted-html-tags)<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&ensp; [GFM Whitelisted HTML tags](05-Markdown,-GitHub-Markdown-and-HTML#gfm-whitelisted-html-tags)<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&ensp; [GFM  HTML tags — the grey area](05-Markdown,-GitHub-Markdown-and-HTML#gfm--html-tags--the-grey-area)<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&ensp; [GFM whitelisted HTML attributes](05-Markdown,-GitHub-Markdown-and-HTML#gfm-whitelisted-html-attributes)<br>
&emsp;&emsp;&thinsp;[5.5. &emsp;&hairsp; &hairsp; PracticalSeries and Markdown ](05-Markdown,-GitHub-Markdown-and-HTML#55practicalseries-and-markdown)<br>
</details>

<details><!-- SECTION 06 -->
<summary><a href="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/06-Basic-Markdown-and-text-formatting">6.&emsp;Basic Markdown and text formatting</a>
</summary><!-- BLANK LINE BELOW -->

&emsp;&emsp;&thinsp;[6.1. &emsp;&hairsp; &hairsp; Body text and fonts](06-Basic-Markdown-and-text-formatting#61body-text-and-fonts)<br>
&emsp;&emsp;&thinsp;[6.1.1 &ensp;&nbsp;&nbsp;&puncsp;Body text responsive design](06-Basic-Markdown-and-text-formatting#611body-text-responsive-design)<br>
&emsp;&emsp;&thinsp;[6.1.2 &ensp;&nbsp;&nbsp;&puncsp;Body text in sidebars and footers](06-Basic-Markdown-and-text-formatting#612body-text-in-sidebars-and-footers)<br>
&emsp;&emsp;&thinsp;[6.1.3 &ensp;&nbsp;&nbsp;&puncsp;Body text Markdown rules](06-Basic-Markdown-and-text-formatting#613body-text-markdown-rules)<br>
&emsp;&emsp;&thinsp;[6.1.4 &ensp;&nbsp;&nbsp;&puncsp;Body text examples](06-Basic-Markdown-and-text-formatting#614body-text-examples)<br>
&emsp;&emsp;&thinsp;[6.1.5 &ensp;&nbsp;&nbsp;&puncsp;Alignment of Body text](06-Basic-Markdown-and-text-formatting#615alignment-of-body-text)<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&ensp; [Left aligned text (default)](06-Basic-Markdown-and-text-formatting#left-aligned-text-default)<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&ensp; [Right aligned text](06-Basic-Markdown-and-text-formatting#right-aligned-text)<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&ensp; [Centred text](06-Basic-Markdown-and-text-formatting#centred-text)<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&ensp; [Justified text](06-Basic-Markdown-and-text-formatting#justified-text)<br>
&emsp;&emsp;&thinsp;[6.1.6 &ensp;&nbsp;&nbsp;&puncsp;Body text properties](06-Basic-Markdown-and-text-formatting#616body-text-properties)<br>
&emsp;&emsp;&thinsp;[6.2. &emsp;&hairsp; &hairsp; Paragraphs and line breaks](06-Basic-Markdown-and-text-formatting#62paragraphs-and-line-breaks)<br>
&emsp;&emsp;&thinsp;[6.2.1 &ensp;&nbsp;&nbsp;&puncsp;Paragraphs](06-Basic-Markdown-and-text-formatting#62paragraphs-and-line-breaks)<br>
&emsp;&emsp;&thinsp;[6.2.2 &ensp;&nbsp;&nbsp;&puncsp;Forced line break](06-Basic-Markdown-and-text-formatting#622forced-line-break)<br>
&emsp;&emsp;&thinsp;[6.2.3 &ensp;&nbsp;&nbsp;&puncsp;Trailing space line break](06-Basic-Markdown-and-text-formatting#623trailing-space-line-break)<br>
&emsp;&emsp;&thinsp;[6.2.4 &ensp;&nbsp;&nbsp;&puncsp;Paragraph and line break rules](06-Basic-Markdown-and-text-formatting#624paragraph-and-line-break-markdown-rules)<br>
&emsp;&emsp;&thinsp;[6.2.5 &ensp;&nbsp;&nbsp;&puncsp;Paragraph and line break examples](06-Basic-Markdown-and-text-formatting#625paragraph-and-line-break-examples)<br>
&emsp;&emsp;&thinsp;[6.3. &emsp;&hairsp; &hairsp; Emphasis with bold](06-Basic-Markdown-and-text-formatting#63emphasis-with-bold)<br>
&emsp;&emsp;&thinsp;[6.3.1 &ensp;&nbsp;&nbsp;&puncsp;Markdown rules for bold](06-Basic-Markdown-and-text-formatting#631markdown-rules-for-bold)<br>
&emsp;&emsp;&thinsp;[6.3.2 &ensp;&nbsp;&nbsp;&puncsp;Bold text examples](06-Basic-Markdown-and-text-formatting#632bold-text-examples)<br>
&emsp;&emsp;&thinsp;[6.4. &emsp;&hairsp; &hairsp; Emphasis with italics](06-Basic-Markdown-and-text-formatting#64emphasis-with-italics)<br>
&emsp;&emsp;&thinsp;[6.4.1 &ensp;&nbsp;&nbsp;&puncsp;Markdown rules for italics](06-Basic-Markdown-and-text-formatting#641markdown-rules-for-italics)<br>
&emsp;&emsp;&thinsp;[6.4.2 &ensp;&nbsp;&nbsp;&puncsp;Italic text examples](06-Basic-Markdown-and-text-formatting#642italic-text-examples)<br>
&emsp;&emsp;&thinsp;[6.5. &emsp;&hairsp; &hairsp; Emphasis with bold and italics](06-Basic-Markdown-and-text-formatting#65emphasis-with-bold-and-italics)<br>
&emsp;&emsp;&thinsp;[6.5.1 &ensp;&nbsp;&nbsp;&puncsp;Markdown rules for bold with italics](06-Basic-Markdown-and-text-formatting#651markdown-rules-for-bold-with-italics)<br>
&emsp;&emsp;&thinsp;[6.5.2 &ensp;&nbsp;&nbsp;&puncsp;Bold with italic text examples](06-Basic-Markdown-and-text-formatting#652bold-with-italic-text-examples)<br>
&emsp;&emsp;&thinsp;[6.6. &emsp;&hairsp; &hairsp; Emphasis with underlining](06-Basic-Markdown-and-text-formatting#66emphasis-with-underlining)<br>
&emsp;&emsp;&thinsp;[6.6.1 &ensp;&nbsp;&nbsp;&puncsp;Markdown rules for underlining](06-Basic-Markdown-and-text-formatting#661markdown-rules-for-underlining)<br>
&emsp;&emsp;&thinsp;[6.6.2 &ensp;&nbsp;&nbsp;&puncsp;Underlined text examples](06-Basic-Markdown-and-text-formatting#662underlined-text-examples)<br>
&emsp;&emsp;&thinsp;[6.7. &emsp;&hairsp; &hairsp; Strikethrough text](06-Basic-Markdown-and-text-formatting#67strikethrough-text)<br>
&emsp;&emsp;&thinsp;[6.7.1 &ensp;&nbsp;&nbsp;&puncsp;Markdown rules for strikethrough](06-Basic-Markdown-and-text-formatting#671markdown-rules-for-strikethrough)<br>
&emsp;&emsp;&thinsp;[6.7.2 &ensp;&nbsp;&nbsp;&puncsp;Strikethrough text examples](06-Basic-Markdown-and-text-formatting#672strikethrough-text-examples)<br>
&emsp;&emsp;&thinsp;[6.8. &emsp;&hairsp; &hairsp; Horizontal rules](06-Basic-Markdown-and-text-formatting#68horizontal-rules)<br>
&emsp;&emsp;&thinsp;[6.8.1 &ensp;&nbsp;&nbsp;&puncsp;Markdown rules for horizontal lines](06-Basic-Markdown-and-text-formatting#681markdown-rules-for-horizontal-lines)<br>
&emsp;&emsp;&thinsp;[6.8.2 &ensp;&nbsp;&nbsp;&puncsp;Horizontal Rule examples](06-Basic-Markdown-and-text-formatting#682horizontal-rule-examples)<br>
</details>



<details><!-- SECTION 99 -->
<summary><a href="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/99-Template">99.&nbsp;&thinsp;Template</a>
</summary>
</details>



<!-- APPENDICES -->
<hr>
<details><!-- APPENDICES TOP LEVEL COLLAPSE -->
<summary><a href="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/App-A-HTML-escape-characters">Appendices</a>
</summary><!-- BLANK LINE BELOW -->
<br>

<!-- APPENDIX A -->
&emsp13;&emsp14;&emsp13;&hairsp;<a href="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/App-A-HTML-escape-characters">A.&emsp;HTML escape characters</a>

<details><!-- APPENDIX B -->
<summary><a href="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/App-B-Emoji-list">B.&emsp;Full emoji lists for GitHub and Unicode</a>
</summary><!-- BLANK LINE BELOW -->

&emsp;&emsp;&thinsp;[B.1. &emsp;&hairsp; &hairsp; Emojis, a brief explanation](App-B-Emoji-list#b1emojis-a-brief-explanation)<br>
&emsp;&emsp;&thinsp;[B.1.1 &ensp;&nbsp;&nbsp;&puncsp;Emoji short names](App-B-Emoji-list#b11emoji-short-names)<br>
&emsp;&emsp;&thinsp;[B.1.2 &ensp;&nbsp;&nbsp;&puncsp;Emoji escape codes](App-B-Emoji-list#b12emoji-escape-codes)<br>
&emsp;&emsp;&thinsp;[B.1.3 &ensp;&nbsp;&nbsp;&puncsp;Emoji variations](App-B-Emoji-list#b13emoji-variations)<br>
&emsp;&emsp;&thinsp;[B.1.4 &ensp;&nbsp;&nbsp;&puncsp;Emoji numbers](App-B-Emoji-list#b14emoji-numbers)<br>
&emsp;&emsp;&thinsp;[B.2. &emsp;&hairsp; &hairsp; Full list of emojis by category](App-B-Emoji-list#b2full-list-of-emojis-by-category)<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&ensp; [Smileys and emotion](App-B-Emoji-list#face-smiling)<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&ensp; [People and body](App-B-Emoji-list#people-and-body)<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&ensp; [Component](App-B-Emoji-list#component)<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&ensp; [Animals and nature](App-B-Emoji-list#animals-and-nature)<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&ensp; [Food and drink](App-B-Emoji-list#food-and-drink)<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&ensp; [Travel and places](App-B-Emoji-list#travel-and-places)<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&ensp; [Activities](App-B-Emoji-list#activities)<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&ensp; [Objects](App-B-Emoji-list#Objects)<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&ensp; [Symbols](App-B-Emoji-list#Symbols)<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&ensp; [Flags](App-B-Emoji-list#flags)<br>
&emsp;&emsp;&thinsp;[B.3. &emsp;&hairsp; &hairsp; Full list emojis by Unicode](App-B.03-Emoji-by-Unicode#b3full-list-of-all-emoji-characters-by-unicode-value)<br>
</details>



<details><!-- APPENDIX C -->
<summary><a href="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/App-C-Segoe-Character-Set">C.&emsp;Segoe UI &mdash; Full Unicode character set</a>
</summary><!-- BLANK LINE BELOW -->

&emsp;&emsp;&emsp;&emsp;&emsp;&ensp; [Inserting Unicode characters](App-C-Segoe-Character-Set#inserting-unicode-characters-in-a-markdown-file)<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&ensp; [A note by the Author](App-C-Segoe-Character-Set#a-note-by-the-author)<br>
&emsp;&emsp;&thinsp;[C.1. &emsp;&hairsp; &hairsp; Characters U+0000 to U+26FF](App-C-Segoe-Character-Set#c1characters-u0000-to-u26ff)<br>
&emsp;&emsp;&thinsp;[C.2. &emsp;&hairsp; &hairsp; Characters U+2700 to U+FFFF](App-C.02-Segoe-Character-Set#c2characters-u2700-to-uffff)<br>
&emsp;&emsp;&thinsp;[C.3. &emsp;&hairsp; &hairsp; Characters U+10000 to U+1EFFF](App-C.03-Segoe-Character-Set#c3characters-u10000-to-u1Efff)<br>
&emsp;&emsp;&thinsp;[C.4. &emsp;&hairsp; &hairsp; Characters U+1F000 to U+3FFFF](App-C.04-Segoe-Character-Set#c4characters-u1f000-to-u3ffff)<br>
</details>

</details><!-- APPENDICES TOP LEVEL COLLAPSE -->



<table align="center"><tr><!-- END OF PAGE -->
        <td><a href="#idend"><strong>⬇️ End of page</strong></a></td>
</tr></table>