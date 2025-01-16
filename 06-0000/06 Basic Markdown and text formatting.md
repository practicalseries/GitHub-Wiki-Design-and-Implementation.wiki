F<a name="idtop"></a><!-- TOP OF PAGE IDENTIFIER -->

<!-- PAL LOGO AND WEB ID START-->
<img width="896px" src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/ps-github-wiki-logo.svg?bxno=1436" alt="PAL Logo showing Wiki Documentation heading">
<p align="right"><img height="18px" src="https://img.shields.io/badge/Web_ID-0600--djE-blue.svg"></p>
<!-- PAL LOGO AND WEB ID END-->

# 6.&emsp;&emsp;&emsp;<!-- H1 -->Basic Markdown and text formatting

This section lists all the Basic Markdown syntax for formatting text. This stuff is supported by (virtually) every Markdown processor.

It lists the Markdown syntax, the equivalent HTML *(where possible)* and shows the resultant output as rendered on GitHub. 

In some cases there are alternative syntax options. I list these alternatives where they exist, but the main syntax (not the alternative options) is generally the preferred option.


**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<hr>
<br>

## 6.1.&ensp;&emsp;&emsp;&ensp;&puncsp;&thinsp;&thinsp;<!-- H2 -->Body text and fonts

Body text in Markdown is whatever text is on a line that is not formatted by some other instruction. This paragraph is body text and is rendered in the main GitHub Wiki window as shown below:

<br name="f-01-01"><!-- Leave blank line above -->        <!-- IMAGE TABLE START -->
<table align="center">
<tr><td>Lorem ipsum dolor sit amet, consectetur adipiscing elit. In consectetur tortor a tortor ornare, non pretium diam faucibus. Morbi ut mollis dolor, nec pretium tellus. Suspendisse ornare neque placerat orci aliquam, eu sodales dui blandit. Maecenas nec risus vel magna blandit euismod. Suspendisse id finibus purus. Nam ultricies non sapien ac rutrum.</td></tr>
<tr><th align="center"><sup>Figure 6.1 &mdash; Body text on a GitHub Wiki page</sup></th></tr><!-- CAPTION -->
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

The GitHub site is responsive in terms of screen width and sidebar (the sidebar drops to the bottom of the page at lower resolutions), the text narrows and line-wraps as the screen narrows. It does not however, change point size.

> [!NOTE]
> GitHub body text is always 16px high and is in the Segoe UI font (on a Windows machine). The line spacing is fixed at 24px (giving a line spacing of 150% which is a bit big; most body text has line spacing in the range 120-145%).

The font colour is a dark grey colour (not black), it is in fact the RGB colour (31, 35, 40) or hex colour (#1F2328). It looks like this:

<br name="f-06-01"><!-- Leave blank line above -->        <!-- IMAGE TABLE START -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/06-0000/02-images/fig-06-02.png?bxno=1202" alt="Body text font colour"></td></tr>
<tr><th align="center"><sup>Figure 6.2 &mdash; Body text font colour</sup></th></tr><!-- CAPTION -->
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

**[:arrow_up: Top](#idtop)**<!-- LINK TO TOP OF PAGE   (Leave blank line above) -->
<br><br>                    <!-- LINK TO TOP OF PAGE   (NO BLANK LINE BELOW) -->
### 6.1.1&emsp;&emsp;&emsp;&ensp;&nbsp;&nbsp;&puncsp;<!-- H3 -->Body text responsive design

GitHub displays the body text in a responsive manner, at browser screen widths of 1280px or more, the main area of the screen is shown at a full width that never exceeds 896px (this is as wide as it gets). At this width, the body text displays an average of 21.2 words per line (this is based on the following extract):

<hr><!-- HORIZONTAL LINE - BLANK LINE ABOVE AND BELOW -->

**Body text extract for metrics**

In principle, liquid rocket engines are simple, far simpler than the internal combustion engine. Liquid fuel is pumped into a combustion chamber in the presence of liquid oxygen and a flame. It burns. That’s all there is to it. There are no crankshafts to turn, no pistons to drive. The burning fuel produces energy in the form of gases that exit through the rocket’s nozzle. The force the gases produce against the top of the engine is called thrust. The thrust is transmitted through the rocket’s structure and, if it is greater than the weight of the rocket, the rocket lifts off. Put in its most basic terms, for any rocket to work there are two things that must be done extremely well: The propellants must be brought together, and then they must burn smoothly. In the F-l, just pumping the propellants to the combustion chamber raised unprecedented demands. The F-l used liquid oxygen (LOX) and R.P.-1, a form of kerosene. The pumps, one for the fuel and one for the LOX, had to deliver the kerosene from the tankage to the combustion chamber at the rate of 15,741 gallons per minute, and the LOX at the rate of 24,811 gallons per minute. Driven by a 55,000-horsepower turbine, the pumps had to operate at drastically different temperatures: 60 degrees Fahrenheit for the fuel, –300 degrees for the LOX, while the turbine itself ran at 1,200 degrees. To complicate matters, the whole assembly had to be light and compact enough to fit on board the rocket and nonetheless sturdy enough to resist the pressures, vibrations, and other stresses of launch and flight. Developing the pumps was still not as hard as solving the second basic problem of rocket engines: making the propellants burn smoothly once they had reached the combustion chamber. The pumps brought the kerosene and the LOX to a circular metal slab three feet in diameter and about four inches thick, weighing 1,000 pounds, called the injector plate. The injector plate was pocked with 6,300 holes less than a quarter of an inch in diameter through which the kerosene and LOX entered the combustion chamber. Most of the propellant streams were arranged in groups of five. Two of the five, both kerosene, impinged on each other at a carefully defined distance below the top of the plate, forming a fan-shaped spray. The other three in each five-hole group were of LOX. These also impinged on one another, forming another fan. The two fans intersected. There, given the presence of a flame, they would combust. In the F-l, the combustion chamber was a barrel about thirty-six inches wide and thirty inches long, closed at one end by the injection plate and opening into a nozzle at the other end. A few seconds before ignition, four small pre-burners in the combustion chamber — pilot lights, in effect — were lit, providing a flame at the point of impingement. As the pumps screamed up to speed, valves snapped open and more than a ton of kerosene and two tons of liquid oxygen burst into the combustion chamber. Per second. The gases produced by their ignition roared out through the throat, the open bottom of the barrel, into the cone of the nozzle below. In the course of the few seconds from ignition to full power (mainstage), the interior of the combustion chamber went from ambient temperature to 5,000 degrees Fahrenheit. At the face of the injector plate, pressure went from zero to 1,150 pounds per square inch. Given that combination of propellants, pressures, and nozzle design, the force generated totalled 1.5 million pounds. In the first stage of a Saturn V, five F-l s were to ignite simultaneously and sustain mainstage combustion for 150 seconds.<br>

> This is an extract  from “Race to the Moon”: Cox, Catherine Bly & Charles Murray (1989). Published by Simon and Schuster. There is a Kindle version by the same authors, but just called [*Apollo*](https://www.amazon.co.uk/Apollo-Catherine-Bly-Cox-ebook/dp/B003KN3Z4M/).

Below is a series of lowercase alphabets, also used for page metrics:

<hr><!-- HORIZONTAL LINE - BLANK LINE ABOVE AND BELOW -->
<u>a</u>bcdefghijklmnopqrstuvwxyz<u>a</u>bcdefghijklmnopqrstuvwxyz<u>a</u>bcdefghijklmnopqrstuvwxyz<u>a</u>bcdefghijklmnopqrstuvwxyz<u>a</u>bcdefghijklmnopqrstuvwxyz<u>a</u>bcdefghijklmnopqrstuvwxyz<u>a</u>bcdefghijklmnopqrstuvwxyz<u>a</u>bcdefghijklmnopqrstuvwxyz<u>a</u>bcdefghijklmnopqrstuvwxyz<u>a</u>bcdefghijklmnopqrstuvwxyz

<hr><!-- HORIZONTAL LINE - BLANK LINE ABOVE AND BELOW -->

Taking the first 29 lines of the above extract (these are complete lines and end with the phrase *"to ignite simultaneously and sustain"*), the metrics are:

<br name="t-06-01"><!-- Leave blank line above -->        <!-- TABLE -->
<table align="center">
    <tr>
        <td align="left">Average number of words per line:</td>
        <td align="left">21.2</td>
    </tr><tr>
        <td align="left">Average number of characters per line:</td>
        <td align="left">123 (including spaces)&emsp;&emsp;</td>
    </tr><tr>
        <td align="left">Lowercase alphabets: </td>
        <td align="left">5.4 (without spaces)</td>
    </tr>
    <tr><!-- TABLE CAPTION START -->
        <th colspan="2" align="center"><sup>Table 6.1 &mdash; GitHub body text metrics</sup></th>
    </tr><!-- TABLE CAPTION END -->
</table><!-- Leave blank line below -->        <!-- TABLE END-->

By most publishing standards, these figures are way too high, the lines are too long for comfortable reading.

**Some good rules of thumb for line lengthe are:**
<table align="center">
  <tr><!-- MAIN LIST POINTS -->
    <td>
                    &emsp; &emsp;&#x25cf;<!-- Bullet -->&emsp;&emsp;to have between 9.5 to 15 words per line,<br>
                    &emsp; &emsp;&#x25cf;<!-- Bullet -->&emsp;&emsp;this equates to 45-90 characters per line (including spaces)<br>
                    &emsp; &emsp;&#x25cf;<!-- Bullet -->&emsp;&emsp;or between 2-3 lowercase alphabets (without spaces)<br>
    </td>
  </tr><!-- END OF MAIN LIST -->

  <tr><!-- TABLE CAPTION START -->
    <th align="center"><sup>Table 6.2 &mdash; Rules for line length</sup></th>
  </tr><!-- TABLE CAPTION END -->
</table>
<br><!-- Leave blank line below -->        <!-- SIMPLE LIST TABLE END-->

While it may be too high, we are however, stuck with it. GitHub determines these things.

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
### 6.1.2&emsp;&emsp;&emsp;&ensp;&nbsp;&nbsp;&puncsp;<!-- H3 -->Body text in sidebars and footers

Both sidebars and footers can have body text within them. Body text in sidebars and footers is smaller than that in the main window. 

> [!NOTE]
> GitHub sidebar and footer body text is always 12px high (as opposed to 16px in the main body text) and has a line spacing of 18px (main body text line spacing 24px) or 150% (this is the same ratio as main body text).

There is no difference between body text in sidebars and in footers it is exactly the same.

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
### 6.1.3&emsp;&emsp;&emsp;&ensp;&nbsp;&nbsp;&puncsp;<!-- H3 -->Body text Markdown rules</u>

<br name="t-06-02"><!-- Leave blank line above -->        <!-- SIMPLE LIST TABLE START -->
<table align="center">
  <tr><!-- MAIN LIST POINTS -->
    <td>
                    &emsp; &emsp;&#x2776;<!-- 1 -->&emsp;&emsp;GitHub will ignore multiple consecutive spaces (it will treat them as a single space)<br>
                    &emsp; &emsp;&#x2777;<!-- 2 -->&emsp;&emsp;Always leave a blank line between paragraphs (see section&nbsp;xxx)<br>
                    &emsp; &emsp;&#x2778;<!-- 3 -->&emsp;&emsp;Multiple blank lines will be ignored (treated as a single blank line)<br>
                    &emsp; &emsp;&#x2779;<!-- 4 -->&emsp;&emsp;Never use the tab character<br>
    </td>
  </tr><!-- END OF MAIN LIST -->
  <tr><!-- TABLE CAPTION START -->
    <th align="center"><sup>Table 6.2 &mdash; Body text Markdown rules</sup></th>
  </tr><!-- TABLE CAPTION END -->
</table>
<br><!-- Leave blank line below -->        <!-- SIMPLE LIST TABLE END-->

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
### 6.1.4&emsp;&emsp;&emsp;&ensp;&nbsp;&nbsp;&puncsp;<!-- H3 -->Body text examples

<br name="t-06-03"><!-- Leave blank line above -->        <!-- GITHUB TABLE -->
<table align="center"><tr>       
        <th>MARKDOWN</th>
        <th>HTML</th>
        <th>GITHUB OUTPUT</th>
    </tr><tr>
        <td align="left">In principle, liquid rocket engines are simple, far simpler than the internal combustion engine.</td>
        <td align="left"><code>&lt;p&gt;In principle, liquid rocket engines are simple, far simpler than the internal combustion engine.&lt;/p&gt;</code></td>
        <td align="left">In principle, liquid rocket engines are simple, far simpler than the internal combustion engine.</td>
    </tr>
    <tr><th colspan="3" align="center"><sup>Table 6.3 &mdash; Body text example</sup></th></tr><!-- CAPTION -->
</table>
<br><!-- Leave blank line below -->        <!-- GITHUB TABLE END-->

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
### 6.1.5&emsp;&emsp;&emsp;&ensp;&nbsp;&nbsp;&puncsp;<!-- H3 -->Alignment of Body text

Markup does not allow for the alignment of body text (it is always left justified), it does however support HTML alignments:

#### <!-- H4 -->Left aligned text (default)

``` HTML
<p align="left">Align text to the left</p>
```

This is the default arrangement, text is at the left-hand side of the body text area, like this:

<p align="left">Lorem ipsum dolor sit amet, consectetur adipiscing elit. In consectetur tortor a tortor ornare, non pretium diam faucibus. Morbi ut mollis dolor, nec pretium tellus. Suspendisse ornare neque placerat orci aliquam, eu sodales dui blandit. Maecenas nec risus vel magna blandit euismod. Suspendisse id finibus purus. Nam ultricies non sapien ac rutrum.</p>

#### <!-- H4 -->Right aligned text

``` HTML
<p align="right">Align text to the right</p>
```

Will force text to the right-hand side of the body text area, like this:

<p align="right">Lorem ipsum dolor sit amet, consectetur adipiscing elit. In consectetur tortor a tortor ornare, non pretium diam faucibus. Morbi ut mollis dolor, nec pretium tellus. Suspendisse ornare neque placerat orci aliquam, eu sodales dui blandit. Maecenas nec risus vel magna blandit euismod. Suspendisse id finibus purus. Nam ultricies non sapien ac rutrum.</p>

#### <!-- H4 -->Centred text

``` HTML
<p align="center">Center the text</p>
```

Will centre the text in the area, like this:

<p align="center">Lorem ipsum dolor sit amet, consectetur adipiscing elit. In consectetur tortor a tortor ornare, non pretium diam faucibus. Morbi ut mollis dolor, nec pretium tellus. Suspendisse ornare neque placerat orci aliquam, eu sodales dui blandit. Maecenas nec risus vel magna blandit euismod. Suspendisse id finibus purus. Nam ultricies non sapien ac rutrum.</p>

> Note the Americanised spelling of "Center".

#### <!-- H4 -->Justified text

``` HTML
<p align="justify">Justify the text</p>
```

Will justify the text in the area, like this:

<p align="justify">Lorem ipsum dolor sit amet, consectetur adipiscing elit. In consectetur tortor a tortor ornare, non pretium diam faucibus. Morbi ut mollis dolor, nec pretium tellus. Suspendisse ornare neque placerat orci aliquam, eu sodales dui blandit. Maecenas nec risus vel magna blandit euismod. Suspendisse id finibus purus. Nam ultricies non sapien ac rutrum.</p>

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
### 6.1.6&emsp;&emsp;&emsp;&ensp;&nbsp;&nbsp;&puncsp;<!-- H3 -->Body text properties

<br name="t-06-04"><!-- Leave blank line above -->        <!-- TABLE -->
<table align="center"><tr>
        <th> </th>
        <th>MAIN WINDOW PROPERTIES</th>
        <th>SIDEBAR AND FOOTER VARIATIONS</th>
    </tr><tr>
        <td align="left">Body text<br><br><br><br><br></td>
        <td align="left">Font: Segoe UI<br>Colour: <code>rgb(31, 35, 40) #1F2328</code><br>Font size: 16px<br>Line spacing: 24px (150%)<br>Underlined: No</td>
        <td align="left">Font: Segoe UI<br>Colour: <code>rgb(31, 35, 40) #1F2328</code><br><strong>Font size: 12px<br>Line spacing: 18px</strong> (150%)<br>Underlined: No</td>
    </tr>
    <tr><!-- TABLE CAPTION START -->
    <th colspan="3" align="center"><sup>Table 6.4 &mdash; Body text properties</sup></th>
    </tr><!-- TABLE CAPTION END -->
</table><!-- TABLE END-->     
<sup><strong>These figures are for a Windows PC using a 2560 &times; 1560 monitor at native resolution, the browser is Edge set to a zoom of 100% (default setting).<br> Where there are differences between the columns, these are highlighted in bold.</strong></sup>
<br><br>

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->

<hr>

## 6.2.&ensp;&emsp;&emsp;&ensp;&nbsp;&thinsp;<!-- H2 -->Paragraphs and line breaks

Paragraphs and line breaks can be a bit hit and miss in Markdown; the following explains both:

### 6.2.1&emsp;&emsp;&emsp;&ensp;&nbsp;&puncsp;&hairsp;<!-- H3 -->Paragraphs

Within Markdown, paragraphs have to be separated by a blank line, the following (on the left) will form two separate paragraphs (shown on the right):

<br name="f-06-03"><!-- Leave blank line above -->        <!-- DOUBLE FIGURE TABLE -->
<table align="center">
    <tr><th>MARKDOWN (with line numbers)&emsp;&emsp;</th>
        <th>GITHUB OUTPUT&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;</th>
    </tr><tr>
        <td align="left">1&nbsp;&nbsp;&nbsp;Paragraph 1<br>2<br>3&nbsp;&nbsp;&nbsp;Paragraph 2</td>
        <td align="left"><p>Paragraph 1</p><p>Paragraph 2</p></td>
    </tr>
    <tr><th colspan="2" align="center"><sup>Figure 6.3 &mdash; Separate paragraphs</sup></th></tr><!-- CAPTION -->
</table><!-- Leave blank line below -->        <!-- DOUBLE FIGURE TABLE END-->

Leaving out the blank line between paragraphs, causes the paragraphs to merge together:

<br name="f-06-04"><!-- Leave blank line above -->        <!-- DOUBLE FIGURE TABLE -->
<table align="center">
    <tr><th>MARKDOWN (with line numbers)&emsp;&emsp;</th>
        <th>GITHUB OUTPUT&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;</th>
    </tr><tr>
        <td align="left">1&nbsp;&nbsp;&nbsp;Paragraph 1<br>2&nbsp;&nbsp;&nbsp;Paragraph 2</td>
        <td align="left"><p>Paragraph 1Paragraph 2</p></td>
    </tr>
    <tr><th colspan="2" align="center"><sup>Figure 6.4 &mdash; Not separate paragraphs</sup></th></tr><!-- CAPTION -->
</table><!-- Leave blank line below -->        <!-- DOUBLE FIGURE TABLE END-->

In the second example, GitHub effectively ignores the physical line break after Paragraph 1 (the actual line break cause by hitting the enter key). 

> [!NOTE]<!-- NOTE ALERT, BLANK LINE ABOVE -->
> GitHub will ignore multiple blank lines; it will consider multiple blank lines to be the same as a single blank line between paragraphs.

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
### 6.2.2&emsp;&emsp;&emsp;&emsp;<!-- H3 -->Forced line break

This is the correct mechanism for forcing a line break in Markdown.

To force a line break, use `<br>` at the end of the line where the break is to occur, the `<br>` can also be used within lines:  

<br name="f-06-05"><!-- Leave blank line above -->        <!-- DOUBLE FIGURE TABLE -->
<table align="center">
    <tr><th>MARKDOWN (with line numbers)&emsp;&emsp;</th>
        <th>GITHUB OUTPUT&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;</th>
    </tr><tr>
        <td align="left" valign="top">1&nbsp;&nbsp;&nbsp;Paragraph 1&lt;br&gt;<br>2&nbsp;&nbsp;&nbsp;Paragraph 2<br>3<br>4&nbsp;&nbsp;&nbsp;Paragraph 3&lt;br&gt;Paragraph 4</td>
        <td align="left"><p>Paragraph 1<br>Paragraph 2<br><br>Paragraph 3<br>Paragraph 4</p></td>
    </tr>
    <tr><th colspan="2" align="center"><sup>Figure 6.5 &mdash; Forced line break</sup></th></tr><!-- CAPTION -->
</table><!-- Leave blank line below -->        <!-- DOUBLE FIGURE TABLE END-->

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
### 6.2.3&emsp;&emsp;&emsp;&emsp;<!-- H3 -->Trailing space line break

> [!CAUTION]<!-- CAUTION ALERT, BLANK LINE ABOVE -->
> **DO NOT USE THIS METHOD.**

It is a feature of Markdown that two trailing spaces at the end of a line will force a line break. 

It is hard to see two spaces at the end of a line (they don’t show up in most editors), The following shows how it works

<br name="f-06-06"><!-- Leave blank line above -->        <!-- DOUBLE FIGURE TABLE -->
<table align="center">
    <tr><th>MARKDOWN (with line numbers)&emsp;&emsp;</th>
        <th>GITHUB OUTPUT&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;</th>
    </tr><tr>
        <td align="left" valign="top">1&nbsp;&nbsp;&nbsp;Paragraph 1∘∘<br>2&nbsp;&nbsp;&nbsp;Paragraph 2</td>
        <td align="left"><p>Paragraph 1<br>Paragraph 2</p></td>
    </tr>
    <tr><th colspan="2" align="center"><sup>Figure 6.5 &mdash; Forced line break&emsp;&emsp;&emsp;(∘&emsp;indicates a space)</sup></th></tr><!-- CAPTION -->
</table><!-- Leave blank line below -->        <!-- DOUBLE FIGURE TABLE END-->

<strong>Again, do not use this &mdash; use the `<br>` shown above (<a href="#622forced-line-break">section&nbsp;6.2.2</a>):</strong>

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
### 6.2.4&emsp;&emsp;&emsp;&emsp;<!-- H3 -->Paragraph and line break Markdown rules

<br name="t-06-05"><!-- Leave blank line above -->        <!-- SIMPLE LIST TABLE START -->
<table align="center">
  <tr><!-- MAIN LIST POINTS -->
    <td>
                    &emsp; &emsp;&#x2776;<!-- 1 -->&emsp;&emsp;Always leave a single blank line between paragraphs (multiple blank lines have no effect)<br>
                    &emsp; &emsp;&#x2777;<!-- 2 -->&emsp;&emsp;Do not indent paragraphs at all (tabs will be ignored, multiple spaces will be treated as single space)<br>
                    &emsp; &emsp;&#x2778;<!-- 3 -->&emsp;&emsp;Always use <code>&lt;br&gt;</code> to force a line break<br>
                    &emsp; &emsp;&#x2779;<!-- 4 -->&emsp;&emsp;Do not use trailing spaces to force a line break<br>
    </td>
  </tr><!-- END OF MAIN LIST -->
  <tr><!-- TABLE CAPTION START -->
    <th align="center"><sup>Table 6.5 &mdash; Paragraph and line break Markdown rules</sup></th>
  </tr><!-- TABLE CAPTION END -->
</table>
<br><!-- Leave blank line below -->        <!-- SIMPLE LIST TABLE END-->

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
### 6.2.5&emsp;&emsp;&emsp;&emsp;<!-- H3 -->Paragraph and line break examples

<br name="t-06-06"><!-- Leave blank line above -->        <!-- GITHUB TABLE -->
<table align="center"><tr>       
        <th>&ensp;&emsp;&emsp;&emsp;&emsp;&emsp;MARKDOWN&emsp;&emsp;&emsp;&emsp;&emsp;&ensp;</th>
        <th>HTML</th>
        <th>GITHUB OUTPUT</th>
    </tr><tr>
        <td align="left">Lorem ipsum.<br><br>Consectetur elit.</td>
        <td align="left">&lt;p&gt;Lorem.&lt;/p&gt;&lt;p&gt;Consectetur elit.&lt;/p&gt;</td>
        <td align="left">Lorem ipsum.<br><br>Consectetur elit.</td>
    </tr>
    <tr><th colspan="3" align="center"><sup>Table 6.6 &mdash; Paragraph examples</sup></th></tr>
</table>
<br name="t-06-07"><!-- Leave blank line above -->        <!-- GITHUB TABLE -->
<table align="center"><tr>       
        <th>MARKDOWN</th>
        <th>HTML</th>
        <th>GITHUB OUTPUT</th>
    </tr><tr>
        <td align="left">Lorem ipsum.&lt;br&gt;Consectetur elit.</td>
        <td align="left">&lt;p&gt;Lorem ipsum.&lt;br&gt;Consectetur elit.&lt;/p&gt;</td>
        <td align="left">Lorem ipsum.<br>Consectetur elit.</td>
    </tr>
    <tr><th colspan="3" align="center"><sup>Table 6.7 &mdash; Line break examples</sup></th></tr><!-- CAPTION -->
</table><!-- Leave blank line below -->        <!-- TABLE END-->

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->

<hr>

## 6.3.&ensp;&emsp;&emsp;&ensp;&nbsp;&thinsp;<!-- H2 -->Emphasis with bold

Any text can be made bold by surrounding it with two asterisks (\*\*) i.e.

<br name="f-06-07"><!-- Leave blank line above -->        <!-- GITHUB TABLE -->
<table align="center"><tr>       
        <th>MARKDOWN &emsp;&emsp;</th>
        <th>GITHUB OUTPUT</th>
</tr><tr>
        <td align="left">The next word is in **bold**</td>
        <td align="left"><p>The next word is in <strong>bold</strong></p></td>
    </tr>
    <tr><th colspan="2" align="center"><sup>Figure 6.7 &mdash; Bold text</sup></th></tr><!-- CAPTION -->
</table><!-- Leave blank line below -->        <!-- DOUBLE FIGURE TABLE END-->
<br>

Bold can carry over between lines:

<br name="f-06-08"><!-- Leave blank line above -->        <!-- GITHUB TABLE -->
<table align="center"><tr>       
        <th>MARKDOWN &emsp;&emsp;</th>
        <th>GITHUB OUTPUT</th>
</tr><tr>
        <td align="left">This is not in bold **the rest of the line is in bold<br><br>And so is this.**</td>
        <td align="left"><p>This is not in bold <strong>the rest of the line is in bold<br><br>And so is this.</strong></p></td>
    </tr>
    <tr><th colspan="2" align="center"><sup>Figure 6.8 &mdash; Bold text across lines</sup></th></tr><!-- CAPTION -->
</table><!-- Leave blank line below -->        <!-- DOUBLE FIGURE TABLE END-->
<br>

A double underscore can be used in exactly the same way

<br name="f-06-09"><!-- Leave blank line above -->        <!-- GITHUB TABLE -->
<table align="center"><tr>       
        <th>MARKDOWN &emsp;&emsp;</th>
        <th>GITHUB OUTPUT</th>
</tr><tr>
        <td align="left">The next word is in __bold__</td>
        <td align="left"><p>The next word is in <strong>bold</strong></p></td>
    </tr>
    <tr><th colspan="2" align="center"><sup>Figure 6.9 &mdash; Bold text using underscores</sup></th></tr><!-- CAPTION -->
</table><!-- Leave blank line below -->        <!-- DOUBLE FIGURE TABLE END-->

> [!CAUTION]<!-- CAUTION ALERT, BLANK LINE ABOVE -->
> **DO NOT USE UNDERSCORES FOR BOLD.**

The use of two underscore characters for bold in the middle of a word is misinterpreted by some Markdown applications, don’t use underscores, always use asterisks.

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
### 6.3.1&emsp;&emsp;&emsp;&ensp;&nbsp;&puncsp;&hairsp;<!-- H3 -->Markdown rules for bold

<br name="t-06-08"><!-- Leave blank line above -->        <!-- SIMPLE LIST TABLE START -->
<table align="center">
  <tr><!-- MAIN LIST POINTS -->
    <td>
                    &emsp; &emsp;&#x2776;<!-- 1 -->&emsp;&emsp;Surround the text that is to be in bold with two asterisks (\*\*) before and after<br>
                    &emsp; &emsp;&#x2777;<!-- 2 -->&emsp;&emsp;Do not use double underscores (always use asterisks)<br>
                    &emsp; &emsp;&#x2778;<!-- 3 -->&emsp;&emsp;Bold text can span lines <br>
    </td>
  </tr><!-- END OF MAIN LIST -->
  <tr><th align="center"><sup>Table 6.8 &mdash; Markdown rules for bold</sup></th></tr><!-- CAPTION -->
</table>
<br><!-- Leave blank line below -->        <!-- SIMPLE LIST TABLE END-->

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
### 6.3.2&emsp;&emsp;&emsp;&emsp;<!-- H3 -->Bold text examples


<br name="t-06-09"><!-- Leave blank line above -->        <!-- GITHUB TABLE -->
<table align="center"><tr>       
        <th>MARKDOWN</th>
        <th>HTML</th>
        <th>GITHUB OUTPUT</th>
</tr><tr>
        <td align="left">Lorem **ipsum** dolor sit</td>
        <td align="left">&lt;p&gt;Lorem.&lt;strong&gt;ipsum&lt;/strong&gt; dolor sit&lt;/p&gt;</td>
        <td align="left">Lorem <strong>ipsum</strong> dolor sit</td>
</tr><tr>
        <td align="left"><p>Lorem **ipsum dolor sit </p><p> Consectetur** elit.</p></td>
        <td align="left">&lt;p&gt;Lorem.&lt;strong&gt;ipsum dolor sit&lt;/strong&gt;&lt;/p&gt;&lt;p&gt;<br>&lt;strong&gt;Consectetur&lt;/strong&gt; elit.&lt;/p&gt;</td>
        <td align="left"><p>Lorem <strong>ipsum dolor sit </strong></p><p><strong> Consectetur</strong> elit.</p></td>
    </tr>
    <tr><th colspan="3" align="center"><sup>Table 6.9 &mdash; Bold text examples</sup></th></tr><!-- CAPTION -->
</table>
<br><!-- Leave blank line below -->        <!-- GITHUB TABLE END-->

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->

<hr>

## 6.4.&ensp;&emsp;&emsp;&ensp;&nbsp;&thinsp;<!-- H2 -->Emphasis with italics

Any text can be made italic by surrounding it with a single asterisk (\*) i.e.

<br name="f-06-10"><!-- Leave blank line above -->        <!-- GITHUB TABLE -->
<table align="center"><tr>       
        <th>MARKDOWN &emsp;&emsp;</th>
        <th>GITHUB OUTPUT</th>
    </tr><tr>
        <td align="left">The next word is in *italics*</td>
        <td align="left"><p>The next word is in <em>italics</em></p></td>
    </tr>
    <tr><th colspan="2" align="center"><sup>Figure 6.10 &mdash; Italic text</sup></th></tr><!-- CAPTION -->
</table><!-- Leave blank line below -->        <!-- DOUBLE FIGURE TABLE END-->
<br>

Italics can carry over between lines:

<br name="f-06-11"><!-- Leave blank line above -->        <!-- GITHUB TABLE -->
<table align="center"><tr>       
        <th>MARKDOWN &emsp;&emsp;</th>
        <th>GITHUB OUTPUT</th>
    </tr><tr>
        <td align="left">This is not in italics *the rest of the line is in italics<br><br>And so is this.*</td>
        <td align="left"><p>This is not in italics <em>the rest of the line is in italics<br><br>And so is this.</em></p></td>
    </tr>
    <tr><th colspan="2" align="center"><sup>Figure 6.11 &mdash; Italic text across lines</sup></th></tr><!-- CAPTION -->
</table><!-- Leave blank line below -->        <!-- DOUBLE FIGURE TABLE END-->
<br>

A single underscore can be used in exactly the same way

<br name="f-06-12"><!-- Leave blank line above -->        <!-- GITHUB TABLE -->
<table align="center"><tr>       
        <th>MARKDOWN &emsp;&emsp;</th>
        <th>GITHUB OUTPUT</th>
    </tr><tr>
        <td align="left">The next word is in _italics_</td>
        <td align="left"><p>The next word is in <em>italics</em></p></td>
    </tr>
    <tr><th colspan="2" align="center"><sup>Figure 6.12 &mdash; Italic text using underscores</sup></th></tr><!-- CAPTION -->
</table><!-- Leave blank line below -->        <!-- DOUBLE FIGURE TABLE END-->

> [!CAUTION]<!-- CAUTION ALERT, BLANK LINE ABOVE -->
> **DO NOT USE UNDERSCORES FOR ITALICS.**

The use of underscore characters for italics in the middle of a word is misinterpreted by some Markdown applications, don’t use underscores, always use asterisks.

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
### 6.4.1&emsp;&emsp;&emsp;&ensp;&puncsp;&puncsp;&hairsp;<!-- H3 -->Markdown rules for italics

<br name="t-06-10"><!-- Leave blank line above -->        <!-- SIMPLE LIST TABLE START -->
<table align="center">
  <tr><!-- MAIN LIST POINTS -->
    <td>
                    &emsp; &emsp;&#x2776;<!-- 1 -->&emsp;&emsp;Surround the text that is to be in italics with an asterisk (\*) before and after<br>
                    &emsp; &emsp;&#x2777;<!-- 2 -->&emsp;&emsp;Do not use double underscores (always use asterisks)<br>
                    &emsp; &emsp;&#x2778;<!-- 3 -->&emsp;&emsp;Italic text can span lines <br>
    </td>
  </tr><!-- END OF MAIN LIST -->
  <tr><th align="center"><sup>Table 6.10 &mdash; Markdown rules for italics</sup></th></tr><!-- CAPTION -->
</table>
<br><!-- Leave blank line below -->        <!-- SIMPLE LIST TABLE END-->

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
### 6.4.2&emsp;&emsp;&emsp;&emsp;<!-- H3 -->Italic text examples

<br name="t-06-11"><!-- Leave blank line above -->        <!-- GITHUB TABLE -->
<table align="center"><tr>       
        <th>MARKDOWN</th>
        <th>HTML</th>
        <th>GITHUB OUTPUT</th>
    </tr><tr>
        <td align="left">Lorem *ipsum* dolor sit</td>
        <td align="left">&lt;p&gt;Lorem.&lt;em&gt;ipsum&lt;/em&gt; dolor sit&lt;/p&gt;</td>
        <td align="left">Lorem <em>ipsum</em> dolor sit</td>
    </tr><tr>
        <td align="left"><p>Lorem *ipsum dolor sit </p><p> Consectetur* elit.</p></td>
        <td align="left">&lt;p&gt;Lorem.&lt;em&gt;ipsum dolor sit&lt;/em&gt;&lt;/p&gt;&lt;p&gt;<br>&lt;em&gt;Consectetur&lt;/em&gt; elit.&lt;/p&gt;</td>
        <td align="left"><p>Lorem <em>ipsum dolor sit </em></p><p><em> Consectetur</em> elit.</p></td>
    </tr>
    <tr><th colspan="3" align="center"><sup>Table 6.11 &mdash; Italic text examples</sup></th></tr><!-- CAPTION -->
</table>
<br><!-- Leave blank line below -->        <!-- GITHUB TABLE END-->

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->

<hr>

## 6.5.&ensp;&emsp;&emsp;&ensp;&nbsp;&thinsp;<!-- H2 -->Emphasis with bold and italics

Any text can be made both bold and italic by surrounding it with three asterisks (\*\*\*) i.e.

<br name="f-06-13"><!-- Leave blank line above -->        <!-- GITHUB TABLE -->
<table align="center"><tr>       
        <th>MARKDOWN &emsp;&emsp;</th>
        <th>GITHUB OUTPUT</th>
    </tr><tr>
        <td align="left">This is both ***bold and italic***</td>
        <td align="left"><p>This is both <strong><em>bold and italic</em></strong></p></td>
    </tr>
    <tr><th colspan="2" align="center"><sup>Figure 6.13 &mdash; Bold and italic text</sup></th></tr><!-- CAPTION -->
</table><!-- Leave blank line below -->        <!-- DOUBLE FIGURE TABLE END-->
<br>
Bold and Italic text can carry over between lines:

<br name="f-06-14"><!-- Leave blank line above -->        <!-- GITHUB TABLE -->
<table align="center"><tr>       
        <th>MARKDOWN &emsp;&emsp;</th>
        <th>GITHUB OUTPUT</th>
    </tr><tr>
        <td align="left">This is normal ***the rest of the line is in bold and italics<br><br>And so is this.***</td>
        <td align="left"><p>This is normal <strong><em>the rest of the line is in bold and italics</em><br><br>And so is this.</strong></p></td>
    </tr>
    <tr><th colspan="2" align="center"><sup>Figure 6.14 &mdash; Bold and italic text across lines</sup></th></tr><!-- CAPTION -->
</table><!-- Leave blank line below -->        <!-- DOUBLE FIGURE TABLE END-->
<br>

It’s possible to split where bold and italic occur:

<br name="f-06-15"><!-- Leave blank line above -->        <!-- GITHUB TABLE -->
<table align="center"><tr>       
        <th>MARKDOWN &emsp;&emsp;</th>
        <th>GITHUB OUTPUT</th>
    </tr><tr>
        <td align="left">This is **bold *bold and italics* just bold**<br><br>This is *italics **bold and italics** just italics*</td>
        <td align="left"><p>This is <strong>bold <em>this is bold and italic</em> just bold</strong><br><br>This is <em>italics <strong>this is bold and italics</strong> just italics</em></p></td>
    </tr>
    <tr><th colspan="2" align="center"><sup>Figure 6.15 &mdash; Variations of bold and italic </sup></th></tr><!-- CAPTION -->
</table><!-- Leave blank line below -->        <!-- DOUBLE FIGURE TABLE END-->
<br>

Three underscores can be used in exactly the same way as three asterisks:

<br name="f-06-16"><!-- Leave blank line above -->        <!-- GITHUB TABLE -->
<table align="center"><tr>       
        <th>MARKDOWN &emsp;&emsp;</th>
        <th>GITHUB OUTPUT</th>
    </tr><tr>
        <td align="left">This is both ___bold and italic__</td>
        <td align="left"><p>This is both <strong>bold and italic</strong></p></td>
    </tr>
    <tr><th colspan="2" align="center"><sup>Figure 6.16 &mdash; Bold and italic text using underscores</sup></th></tr><!-- CAPTION -->
</table><!-- Leave blank line below -->        <!-- DOUBLE FIGURE TABLE END-->

> [!CAUTION]<!-- CAUTION ALERT, BLANK LINE ABOVE -->
> **DO NOT USE UNDERSCORES FOR BOLD AND ITALIC.**

The use of underscore characters in the middle of a word is misinterpreted by some Markdown applications, don’t use underscores, always use asterisks.

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
### 6.5.1&emsp;&emsp;&emsp;&ensp;&nbsp;&puncsp;&hairsp;<!-- H3 -->Markdown rules for bold with italics

<br name="t-06-12"><!-- Leave blank line above -->        <!-- SIMPLE LIST TABLE START -->
<table align="center">
  <tr><!-- MAIN LIST POINTS -->
    <td>
                    &emsp; &emsp;&#x2776;<!-- 1 -->&emsp;&emsp;Surround the text that is to be in bold and italics with three asterisks (\*\*\*) before and after<br>
                    &emsp; &emsp;&#x2777;<!-- 2 -->&emsp;&emsp;Do not use underscores (always use asterisks)<br>
                    &emsp; &emsp;&#x2778;<!-- 3 -->&emsp;&emsp;Bold and italics text can span lines <br>
                    &emsp; &emsp;&#x2779;<!-- 4 -->&emsp;&emsp;Bold and italics can be nested <br>
    </td>
  </tr><!-- END OF MAIN LIST -->
  <tr><th align="center"><sup>Table 6.12 &mdash; Markdown rules for bold and italics</sup></th></tr><!-- CAPTION -->
</table>
<br><!-- Leave blank line below -->        <!-- SIMPLE LIST TABLE END-->

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
### 6.5.2&emsp;&emsp;&emsp;&emsp;<!-- H3 -->Bold with italic text examples


<br name="t-06-13"><!-- Leave blank line above -->        <!-- GITHUB TABLE -->
<table align="center"><tr>       
        <th>MARKDOWN</th>
        <th>HTML</th>
        <th>GITHUB OUTPUT</th>
    </tr><tr>
        <td align="left">Lorem ***ipsum*** dolor</td>
        <td align="left">&lt;p&gt;Lorem.&lt;strong&gt;&lt;em&gt;ipsum&lt;/em&gt;&lt;/strong&gt; dolor&lt;/p&gt;</td>
        <td align="left">Lorem <strong><em>ipsum</em></strong> dolor</td>
    </tr><tr>
        <td align="left"><p>Lorem ***ipsum dolor </p><p> Consectetur*** elit.</p></td>
        <td align="left">&lt;p&gt;Lorem.&lt;strong&gt;&lt;em&gt;ipsum dolor&lt;/em&gt;&lt;/strong&gt;&lt;/p&gt;&lt;p&gt;<br>&lt;strong&gt;&lt;em&gt;Consectetur&lt;/em&gt;&lt;/strong&gt; elit.&lt;/p&gt;</td>
        <td align="left"><p>Lorem <strong><em>ipsum dolor</em></strong></p><p><strong><em> Consectetur</em></strong> elit.</p></td>
    </tr>
    <tr><th colspan="3" align="center"><sup>Table 6.13 &mdash; Bold and italic text examples</sup></th></tr><!-- CAPTION -->
</table>
<br><!-- Leave blank line below -->        <!-- GITHUB TABLE END-->

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->

<hr>

## 6.6.&ensp;&emsp;&emsp;&ensp;&nbsp;&thinsp;<!-- H2 -->Emphasis with underlining

There is no direct support for underlining text in Markdown (nothing with asterisks or underscores), but it can be achieved with the use of the HTML inset tag: `<ins>`&hellip;`</ins>` or the or the underline tag: `<u>`&hellip;`</u>`<a name="rn-01" href="#fn-01"><sup>💠1</sup></a>tag.

<br name="f-06-17"><!-- Leave blank line above -->        <!-- DOUBLE FIGURE TABLE -->
<table align="center"><tr>       
        <th>MARKDOWN &emsp;&emsp;</th>
        <th>GITHUB OUTPUT</th>
    </tr><tr>
        <td align="left">The next word is &lt;ins&gt;underlined&lt;/ins&gt;<br><strong>&emsp;&emsp;&emsp;&emsp;or</strong><br>&lt;p&gt;Lorem.&lt;u&gt;ipsum&lt;/u&gt; dolor sit&lt;/p&gt;</td>
        <td align="left"><p>The next word is <u>underlined</u></p></td>
    </tr>
    <tr><th colspan="2" align="center"><sup>Figure 6.17 &mdash; Underlined text</sup></th></tr><!-- CAPTION -->
</table><!-- Leave blank line below -->        <!-- DOUBLE FIGURE TABLE END-->

Unlike bold and italics, underlining cannot carry over between lines. Each line must be underlined individually

<br name="f-06-18"><!-- Leave blank line above -->        <!-- DOUBLE FIGURE TABLE -->
<table align="center"><tr>       
        <th>MARKDOWN &emsp;&emsp;</th>
        <th>GITHUB OUTPUT</th>
    </tr><tr>
        <td align="left">This is not underlined &lt;u&gt;the rest of the line is&lt;/u&gt;<br><br>&lt;u&gt;And so is this.&lt;/u&gt;</td>
        <td align="left"><p>This is not underlined <u>the rest of the line is</u><br><br><u>And so is this.</u></p></td>
    </tr>
    <tr><th colspan="2" align="center"><sup>Figure 6.18 &mdash; Underlined text across lines</sup></th></tr><!-- CAPTION -->
</table><!-- Leave blank line below -->        <!-- DOUBLE FIGURE TABLE END-->

> [!CAUTION]
> **Although both `<u>` and `<ins>` work in Wiki `.md` files, they do not work in repository Markdown files (for example the `README.md` file). Consequently, for compatibility, I recommend using the `<ins>` in place of `<u>`.** 

<br><br>  

> [!NOTE]
> <a name="fn-01" href="#rn-01"><sup>💠1</sup></a>&emsp;Both <code>&lt;u&gt;</code> and <code>&lt;ins&gt;</code> tags underline the text. The difference between the tags is purely semantic, <code>&lt;ins&gt;</code> tells the browser that the content has been inserted after the site was first published (it has textual significance), <code>&lt;u&gt;</code> simply means that the text is underlined (for visual emphasis) and has no specific meaning in terms of textual content.<a name="fn-01" href="#rn-01">↩</a>

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
### 6.6.1&emsp;&emsp;&emsp;&ensp;&nbsp;&puncsp;&hairsp;<!-- H3 -->Markdown rules for underlining

<br name="t-06-14"><!-- Leave blank line above -->        <!-- SIMPLE LIST TABLE START -->
<table align="center">
  <tr><!-- MAIN LIST POINTS -->
    <td>
                    &emsp; &emsp;&#x2776;<!-- 1 -->&emsp;&emsp;The first rule is don’t underline things. <ins>Ever!</ins> Underlined text can be confused as a link, plus it just looks bad<br>
                    &emsp; &emsp;&#x2777;<!-- 2 -->&emsp;&emsp;Use a <code>&lt;ins&gt;</code> before the text that is to be underlined and a <code>&lt;/ins&gt;</code> at the end<br>
                    &emsp; &emsp;&#x2778;<!-- 3 -->&emsp;&emsp;<code>&lt;u&gt;</code> does not work in main repository Markdown files<br>
                    &emsp; &emsp;&#x2779;<!-- 4 -->&emsp;&emsp;Underlining does not span blank lines<br>
    </td>
  </tr><!-- END OF MAIN LIST -->
  <tr><th align="center"><sup>Table 6.14 &mdash; Markdown rules for underlining</sup></th></tr><!-- CAPTION -->
</table>
<br><!-- Leave blank line below -->        <!-- SIMPLE LIST TABLE END-->

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
### 6.6.2&emsp;&emsp;&emsp;&emsp;<!-- H3 -->Underlined text examples

<br name="t-06-02"><!-- Leave blank line above -->        <!-- GITHUB TABLE -->
<table align="center"><tr>       
        <th>MARKDOWN</th>
        <th>HTML</th>
        <th>GITHUB OUTPUT</th>
    </tr><tr>
        <td align="left">Not available</td>
        <td align="left">&lt;p&gt;Lorem.&lt;ins&gt;ipsum&lt;/ins&gt; dolor sit&lt;/p&gt;</td>
        <td align="left">Lorem <ins>ipsum</ins> dolor sit</td>
    </tr>
    </tr><tr>
        <td align="left">Not available</td>
        <td align="left">&lt;p&gt;Lorem.&lt;u&gt;ipsum&lt;/u&gt; dolor sit&lt;/p&gt;</td>
        <td align="left">Lorem <u>ipsum</u> dolor sit</td>
    </tr>
    <tr><th colspan="3" align="center"><sup>Table 6.15 &mdash; Underlined text examples</sup></th></tr><!-- CAPTION -->
</table>
<br><!-- Leave blank line below -->        <!-- GITHUB TABLE END-->

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->

<hr>

## 6.7.&ensp;&emsp;&emsp;&ensp;&nbsp;&thinsp;<!-- H2 -->Strikethrough text

Any text can be struck through by surrounding it with a double tilde (\~\~) i.e.

<br name="f-06-19"><!-- Leave blank line above -->        <!-- DOUBLE FIGURE TABLE -->
<table align="center"><tr>       
        <th>MARKDOWN &emsp;&emsp;</th>
        <th>GITHUB OUTPUT</th>
    </tr><tr>
        <td align="left">The next word has been ~~struck through~~</td>
        <td align="left"><p>The next word is <s>struck through</s></p></td>
    </tr>
    <tr><th colspan="2" align="center"><sup>Figure 6.19 &mdash;  Strikethrough text</sup></th></tr><!-- CAPTION -->
</table><!-- Leave blank line below -->        <!-- DOUBLE FIGURE TABLE END-->

Unlike bold and italics, strikethrough cannot carry over between lines. Each line must be struck through individually

<br name="f-06-20"><!-- Leave blank line above -->        <!-- DOUBLE FIGURE TABLE -->
<table align="center"><tr>       
        <th>MARKDOWN &emsp;&emsp;</th>
        <th>GITHUB OUTPUT</th>
    </tr><tr>
        <td align="left">This is not struck through ~~the rest of the line is~~;<br><br>~~And so is this.~~</td>
        <td align="left"><p>This is not struck through <s>the rest of the line is</s><br><br><s>And so is this.</s></p></td>
    </tr>
    <tr><th colspan="2" align="center"><sup>Figure 6.20 &mdash; Strikethrough text across lines</sup></th></tr><!-- CAPTION -->
</table><!-- Leave blank line below -->        <!-- DOUBLE FIGURE TABLE END-->

Strikethrough can also be achieved with the use of the HTML tags: `<del>`&hellip;`</del>` or `<s>`&hellip;`</s>`<a name="rn-02" href="#fn-02"><sup>💠2</sup></a>.

> [!NOTE]
> <a name="fn-02" href="#rn-02"><sup>💠2</sup></a>&emsp;Both <code>&lt;s&gt;</code> and <code>&lt;del&gt;</code> tags strikethrough the text. The difference between the tags is purely semantic, <code>&lt;del&gt;</code> tells the browser that the content has been removed after the site was first published (it has textual significance), <code>&lt;s&gt;</code> simply means that the text has been struckthrough and has no specific meaning in terms of textual content.<a name="fn-02" href="#rn-02">↩</a>

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
### 6.7.1&emsp;&emsp;&emsp;&ensp;&nbsp;&puncsp;&hairsp;<!-- H3 -->Markdown rules for strikethrough

<br name="t-06-14"><!-- Leave blank line above -->        <!-- SIMPLE LIST TABLE START -->
<table align="center">
  <tr><!-- MAIN LIST POINTS -->
    <td>
                    &emsp; &emsp;&#x2776;<!-- 1 -->&emsp;&emsp;Surround the text that is to be in struck through with two tildes (~~) before and after<br>
                    &emsp; &emsp;&#x2777;<!-- 2 -->&emsp;&emsp;Strikethrough text cannot span lines <br>
    </td>
  </tr><!-- END OF MAIN LIST -->
  <tr><th align="center"><sup>Table 6.16 &mdash; Markdown rules for strikethrough</sup></th></tr><!-- CAPTION -->
</table>
<br><!-- Leave blank line below -->        <!-- SIMPLE LIST TABLE END-->

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
### 6.7.2&emsp;&emsp;&emsp;&emsp;<!-- H3 -->Strikethrough text examples

<br name="t-06-17"><!-- Leave blank line above -->        <!-- GITHUB TABLE -->
<table align="center"><tr>       
        <th>MARKDOWN</th>
        <th>HTML</th>
        <th>GITHUB OUTPUT</th>
    </tr><tr>
        <td align="left">Lorem ~~ipsum~~ dolor sit</td>
        <td align="left">&lt;p&gt;Lorem.&lt;s&gt;ipsum&lt;/s&gt; dolor sit&lt;/p&gt;<br><strong>&emsp;&emsp;&emsp;&emsp;or</strong><br>&lt;p&gt;Lorem.&lt;del&gt;ipsum&lt;/del&gt; dolor sit&lt;/p&gt;</td>
        <td align="left">Lorem <s>ipsum</s> dolor sit</td>
    </tr>
    <tr><th colspan="3" align="center"><sup>Table 6.17 &mdash; Strikethrough text examples</sup></th></tr><!-- CAPTION -->
</table>
<br><!-- Leave blank line below -->        <!-- GITHUB TABLE END-->


**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->

<hr>

## 6.8.&ensp;&emsp;&emsp;&ensp;&nbsp;&thinsp;<!-- H2 -->Horizontal rules

Horizontal rules are thick, grey lines that span a Markdown page indicating some form of break.

Horizontal rules are created using three or more asterisks (***), dashes (---) or underscores (___). That said, the best way to create a horizontal rule is to use the `<hr>` tag, this has become the standard.

> [!CAUTION]
> If using three dashes, make sure it is surrounded by blank lines, if there is any text on the line immediately above, it will be turned into a heading (see section xxx)

The following are all horizontal rules

<br name="f-06-21"><!-- Leave blank line above -->        <!-- DOUBLE FIGURE TABLE -->
<table align="center"><tr>       
        <th>MARKDOWN &emsp;&emsp;</th>
        <th>GITHUB OUTPUT</th>
    </tr><tr>
        <td align="center">
***<br><br>---<br>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<br>___<br><br>&lt;hr&gt;</td>
        <td align="center" valign="top"><hr><br>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;</td>
    </tr>
    <tr><th colspan="2" align="center"><sup>Figure 6.21 &mdash; Horizontal rule</sup></th></tr><!-- CAPTION -->
</table><!-- Leave blank line below -->        <!-- DOUBLE FIGURE TABLE END-->

This is what it looks like on a Wiki page (below):

<hr>

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
### 6.8.1&emsp;&emsp;&emsp;&ensp;&nbsp;&puncsp;&hairsp;<!-- H3 -->Markdown rules for horizontal lines

<br name="t-06-18"><!-- Leave blank line above -->        <!-- SIMPLE LIST TABLE START -->
<table align="center">
  <tr><!-- MAIN LIST POINTS -->
    <td>
                    &emsp; &emsp;&#x2776;<!-- 1 -->&emsp;&emsp;Use the <code>&lt;hr&gt;</code> tag for horizontal rules<br>
                    &emsp; &emsp;&#x2777;<!-- 2 -->&emsp;&emsp;Always put a blank line before and after the <code>&lt;hr&gt;</code><br>
    </td>
  </tr><!-- END OF MAIN LIST -->
  <tr><th align="center"><sup>Table 6.18 &mdash; Markdown rules for horizontal lines</sup></th></tr><!-- CAPTION -->
</table>
<br><!-- Leave blank line below -->        <!-- SIMPLE LIST TABLE END-->

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
### 6.8.2&emsp;&emsp;&emsp;&emsp;<!-- H3 -->Horizontal Rule examples

<br name="t-06-02"><!-- Leave blank line above -->        <!-- GITHUB TABLE -->
<table align="center"><tr>       
        <th>MARKDOWN</th>
        <th>HTML</th>
        <th>GITHUB OUTPUT</th>
    </tr><tr>
        <td align="center">***<br>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<br>---<br><br>___<br><br>&lt;hr&gt;</td>
        <td align="center" valign="top">&lt;hr&gt;<br>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;</td>
        <td align="center" valign="top"><hr><br>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;</td>
    </tr>
    <tr><th colspan="3" align="center"><sup>Table 6.3 &mdash; Horizontal rule example</sup></th></tr><!-- CAPTION -->
</table>
<br><!-- Leave blank line below -->        <!-- GITHUB TABLE END-->

<br><br>      <!--END OF PAGE PADDING -->
<hr><!-- BOTTOM LINE (END OF PAGE) -->
<a name="idend"></a><!-- END OF PAGE IDENTIFIER -->