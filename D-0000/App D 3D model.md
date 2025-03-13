<a name="idtop"></a><!-- TOP OF PAGE IDENTIFIER -->

<!-- PAL LOGO AND WEB ID START-->
<img width="896px" src="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/ps-github-wiki-logo.svg?bxno=1436" alt="PAL Logo showing Wiki Documentation heading">
<p align="right"><img height="18px" src="https://img.shields.io/badge/Web_ID-A--00--djd-blue.svg"></p>
<!-- PAL LOGO AND WEB ID END-->

# D.&emsp;&emsp;&ensp;&nbsp;&hairsp;<!-- H1 -->3D Model of a Sierpinski cube

The following is the ASCII STL for a Sierpinski cube (a fractal regresion of a cube), best viewed in the wireframe mode.

It is a complicated model, the ASCII STL is 16898 lines long. 

The raw Markdown is available as a (readable ASCII STL) text file here: <a href="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/D-0000/04-data/sierpinski cube_sample.txt">ASCII STL Sierpinski cube</a>


It is also available as a binary STL file here: <a href="https://github.com/practicalseries/GitHub-Wiki-Design-and-Implementation/wiki/D-0000/04-data/sierpinski cube_sample.stl">binary Sierpinski cube</a>


```stl
solid AssimpScene
 facet normal -1 0 0
  outer loop
  vertex -1 -0.777778 -1
  vertex -1 -1 -1
  vertex -1 -1 -0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -1 -0.777778
  vertex -1 -0.777778 -0.777778
  vertex -1 -0.777778 -1
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -1 -1 -0.777778
  vertex -1 -1 -1
  vertex -0.777778 -1 -1
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.777778 -1 -1
  vertex -0.777778 -1 -0.777778
  vertex -1 -1 -0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.777778 -1 -1
  vertex -1 -1 -1
  vertex -1 -0.777778 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -1 -0.777778 -1
  vertex -0.777778 -0.777778 -1
  vertex -0.777778 -1 -1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -1 -0.555556
  vertex -1 -0.777778 -0.555556
  vertex -1 -0.777778 -0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.777778 -0.777778
  vertex -1 -1 -0.777778
  vertex -1 -1 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 -0.777778 -0.777778
  vertex -0.777778 -0.777778 -0.555556
  vertex -0.777778 -1 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 -1 -0.555556
  vertex -0.777778 -1 -0.777778
  vertex -0.777778 -0.777778 -0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.777778 -1 -0.777778
  vertex -0.777778 -1 -0.555556
  vertex -1 -1 -0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -1 -1 -0.555556
  vertex -1 -1 -0.777778
  vertex -0.777778 -1 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -1 -0.777778 -0.555556
  vertex -0.777778 -0.777778 -0.555556
  vertex -0.777778 -0.777778 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.777778 -0.777778 -0.777778
  vertex -1 -0.777778 -0.777778
  vertex -1 -0.777778 -0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -1 -0.333333
  vertex -1 -0.777778 -0.333333
  vertex -1 -0.777778 -0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.777778 -0.555556
  vertex -1 -1 -0.555556
  vertex -1 -1 -0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.777778 -1 -0.555556
  vertex -0.777778 -1 -0.333333
  vertex -1 -1 -0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -1 -1 -0.333333
  vertex -1 -1 -0.555556
  vertex -0.777778 -1 -0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.777778 -0.777778
  vertex -1 -0.555556 -0.777778
  vertex -1 -0.555556 -1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.555556 -1
  vertex -1 -0.777778 -1
  vertex -1 -0.777778 -0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 -0.555556 -1
  vertex -0.777778 -0.555556 -0.777778
  vertex -0.777778 -0.777778 -0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 -0.777778 -0.777778
  vertex -0.777778 -0.777778 -1
  vertex -0.777778 -0.555556 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -1 -0.555556 -1
  vertex -0.777778 -0.555556 -1
  vertex -0.777778 -0.777778 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.777778 -0.777778 -1
  vertex -1 -0.777778 -1
  vertex -1 -0.555556 -1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.777778 -0.777778 -0.777778
  vertex -0.777778 -0.555556 -0.777778
  vertex -1 -0.555556 -0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -1 -0.555556 -0.777778
  vertex -1 -0.777778 -0.777778
  vertex -0.777778 -0.777778 -0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.777778 -0.333333
  vertex -1 -0.555556 -0.333333
  vertex -1 -0.555556 -0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.555556 -0.555556
  vertex -1 -0.777778 -0.555556
  vertex -1 -0.777778 -0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 -0.555556 -0.555556
  vertex -0.777778 -0.555556 -0.333333
  vertex -0.777778 -0.777778 -0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 -0.777778 -0.333333
  vertex -0.777778 -0.777778 -0.555556
  vertex -0.777778 -0.555556 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -1 -0.555556 -0.555556
  vertex -0.777778 -0.555556 -0.555556
  vertex -0.777778 -0.777778 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.777778 -0.777778 -0.555556
  vertex -1 -0.777778 -0.555556
  vertex -1 -0.555556 -0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.555556 -0.777778
  vertex -1 -0.333333 -0.777778
  vertex -1 -0.333333 -1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.333333 -1
  vertex -1 -0.555556 -1
  vertex -1 -0.555556 -0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -1 -0.333333 -1
  vertex -0.777778 -0.333333 -1
  vertex -0.777778 -0.555556 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.777778 -0.555556 -1
  vertex -1 -0.555556 -1
  vertex -1 -0.333333 -1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.555556 -0.555556
  vertex -1 -0.333333 -0.555556
  vertex -1 -0.333333 -0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.333333 -0.777778
  vertex -1 -0.555556 -0.777778
  vertex -1 -0.555556 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 -0.333333 -0.777778
  vertex -0.777778 -0.333333 -0.555556
  vertex -0.777778 -0.555556 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 -0.555556 -0.555556
  vertex -0.777778 -0.555556 -0.777778
  vertex -0.777778 -0.333333 -0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.777778 -0.555556 -0.777778
  vertex -0.777778 -0.555556 -0.555556
  vertex -1 -0.555556 -0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -1 -0.555556 -0.555556
  vertex -1 -0.555556 -0.777778
  vertex -0.777778 -0.555556 -0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.555556 -0.333333
  vertex -1 -0.333333 -0.333333
  vertex -1 -0.333333 -0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.333333 -0.555556
  vertex -1 -0.555556 -0.555556
  vertex -1 -0.555556 -0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.555556 -1 -1
  vertex -0.555556 -1 -0.777778
  vertex -0.777778 -1 -0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.777778 -1 -0.777778
  vertex -0.777778 -1 -1
  vertex -0.555556 -1 -1
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.777778 -0.777778 -0.777778
  vertex -0.555556 -0.777778 -0.777778
  vertex -0.555556 -0.777778 -1
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.555556 -0.777778 -1
  vertex -0.777778 -0.777778 -1
  vertex -0.777778 -0.777778 -0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.777778 -0.777778 -1
  vertex -0.555556 -0.777778 -1
  vertex -0.555556 -1 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.555556 -1 -1
  vertex -0.777778 -1 -1
  vertex -0.777778 -0.777778 -1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.555556 -1 -0.777778
  vertex -0.555556 -0.777778 -0.777778
  vertex -0.777778 -0.777778 -0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.777778 -0.777778 -0.777778
  vertex -0.777778 -1 -0.777778
  vertex -0.555556 -1 -0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.555556 -1 -0.555556
  vertex -0.555556 -1 -0.333333
  vertex -0.777778 -1 -0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.777778 -1 -0.333333
  vertex -0.777778 -1 -0.555556
  vertex -0.555556 -1 -0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.777778 -0.777778 -0.333333
  vertex -0.555556 -0.777778 -0.333333
  vertex -0.555556 -0.777778 -0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.555556 -0.777778 -0.555556
  vertex -0.777778 -0.777778 -0.555556
  vertex -0.777778 -0.777778 -0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.777778 -0.777778 -0.555556
  vertex -0.555556 -0.777778 -0.555556
  vertex -0.555556 -1 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.555556 -1 -0.555556
  vertex -0.777778 -1 -0.555556
  vertex -0.777778 -0.777778 -0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.555556 -0.555556 -1
  vertex -0.555556 -0.555556 -0.777778
  vertex -0.777778 -0.555556 -0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.777778 -0.555556 -0.777778
  vertex -0.777778 -0.555556 -1
  vertex -0.555556 -0.555556 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.777778 -0.333333 -1
  vertex -0.555556 -0.333333 -1
  vertex -0.555556 -0.555556 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.555556 -0.555556 -1
  vertex -0.777778 -0.555556 -1
  vertex -0.777778 -0.333333 -1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.555556 -0.555556 -0.777778
  vertex -0.555556 -0.333333 -0.777778
  vertex -0.777778 -0.333333 -0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.777778 -0.333333 -0.777778
  vertex -0.777778 -0.555556 -0.777778
  vertex -0.555556 -0.555556 -0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.555556 -0.555556 -0.555556
  vertex -0.555556 -0.555556 -0.333333
  vertex -0.777778 -0.555556 -0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.777778 -0.555556 -0.333333
  vertex -0.777778 -0.555556 -0.555556
  vertex -0.555556 -0.555556 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.777778 -0.333333 -0.555556
  vertex -0.555556 -0.333333 -0.555556
  vertex -0.555556 -0.555556 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.555556 -0.555556 -0.555556
  vertex -0.777778 -0.555556 -0.555556
  vertex -0.777778 -0.333333 -0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.333333 -1 -1
  vertex -0.333333 -1 -0.777778
  vertex -0.555556 -1 -0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.555556 -1 -0.777778
  vertex -0.555556 -1 -1
  vertex -0.333333 -1 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.555556 -0.777778 -1
  vertex -0.333333 -0.777778 -1
  vertex -0.333333 -1 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.333333 -1 -1
  vertex -0.555556 -1 -1
  vertex -0.555556 -0.777778 -1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 -1 -0.555556
  vertex -0.555556 -0.777778 -0.555556
  vertex -0.555556 -0.777778 -0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 -0.777778 -0.777778
  vertex -0.555556 -1 -0.777778
  vertex -0.555556 -1 -0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.333333 -1 -0.777778
  vertex -0.333333 -1 -0.555556
  vertex -0.555556 -1 -0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.555556 -1 -0.555556
  vertex -0.555556 -1 -0.777778
  vertex -0.333333 -1 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.555556 -0.777778 -0.555556
  vertex -0.333333 -0.777778 -0.555556
  vertex -0.333333 -0.777778 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.333333 -0.777778 -0.777778
  vertex -0.555556 -0.777778 -0.777778
  vertex -0.555556 -0.777778 -0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.333333 -1 -0.555556
  vertex -0.333333 -1 -0.333333
  vertex -0.555556 -1 -0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.555556 -1 -0.333333
  vertex -0.555556 -1 -0.555556
  vertex -0.333333 -1 -0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 -0.777778 -0.777778
  vertex -0.555556 -0.555556 -0.777778
  vertex -0.555556 -0.555556 -1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 -0.555556 -1
  vertex -0.555556 -0.777778 -1
  vertex -0.555556 -0.777778 -0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.555556 -0.555556 -1
  vertex -0.333333 -0.555556 -1
  vertex -0.333333 -0.777778 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.333333 -0.777778 -1
  vertex -0.555556 -0.777778 -1
  vertex -0.555556 -0.555556 -1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.333333 -0.777778 -0.777778
  vertex -0.333333 -0.555556 -0.777778
  vertex -0.555556 -0.555556 -0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.555556 -0.555556 -0.777778
  vertex -0.555556 -0.777778 -0.777778
  vertex -0.333333 -0.777778 -0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 -0.777778 -0.333333
  vertex -0.555556 -0.555556 -0.333333
  vertex -0.555556 -0.555556 -0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 -0.555556 -0.555556
  vertex -0.555556 -0.777778 -0.555556
  vertex -0.555556 -0.777778 -0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.555556 -0.555556 -0.555556
  vertex -0.333333 -0.555556 -0.555556
  vertex -0.333333 -0.777778 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.333333 -0.777778 -0.555556
  vertex -0.555556 -0.777778 -0.555556
  vertex -0.555556 -0.555556 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.555556 -0.333333 -1
  vertex -0.333333 -0.333333 -1
  vertex -0.333333 -0.555556 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.333333 -0.555556 -1
  vertex -0.555556 -0.555556 -1
  vertex -0.555556 -0.333333 -1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 -0.555556 -0.555556
  vertex -0.555556 -0.333333 -0.555556
  vertex -0.555556 -0.333333 -0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 -0.333333 -0.777778
  vertex -0.555556 -0.555556 -0.777778
  vertex -0.555556 -0.555556 -0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.333333 -0.555556 -0.777778
  vertex -0.333333 -0.555556 -0.555556
  vertex -0.555556 -0.555556 -0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.555556 -0.555556 -0.555556
  vertex -0.555556 -0.555556 -0.777778
  vertex -0.333333 -0.555556 -0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -1 -0.111111
  vertex -1 -0.777778 -0.111111
  vertex -1 -0.777778 -0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.777778 -0.333333
  vertex -1 -1 -0.333333
  vertex -1 -1 -0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.777778 -1 -0.333333
  vertex -0.777778 -1 -0.111111
  vertex -1 -1 -0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -1 -1 -0.111111
  vertex -1 -1 -0.333333
  vertex -0.777778 -1 -0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -1 0.111111
  vertex -1 -0.777778 0.111111
  vertex -1 -0.777778 -0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.777778 -0.111111
  vertex -1 -1 -0.111111
  vertex -1 -1 0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 -0.777778 -0.111111
  vertex -0.777778 -0.777778 0.111111
  vertex -0.777778 -1 0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 -1 0.111111
  vertex -0.777778 -1 -0.111111
  vertex -0.777778 -0.777778 -0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.777778 -1 -0.111111
  vertex -0.777778 -1 0.111111
  vertex -1 -1 0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -1 -1 0.111111
  vertex -1 -1 -0.111111
  vertex -0.777778 -1 -0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -1 -0.777778 0.111111
  vertex -0.777778 -0.777778 0.111111
  vertex -0.777778 -0.777778 -0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.777778 -0.777778 -0.111111
  vertex -1 -0.777778 -0.111111
  vertex -1 -0.777778 0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -1 0.333333
  vertex -1 -0.777778 0.333333
  vertex -1 -0.777778 0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.777778 0.111111
  vertex -1 -1 0.111111
  vertex -1 -1 0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.777778 -1 0.111111
  vertex -0.777778 -1 0.333333
  vertex -1 -1 0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -1 -1 0.333333
  vertex -1 -1 0.111111
  vertex -0.777778 -1 0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.777778 -0.111111
  vertex -1 -0.555556 -0.111111
  vertex -1 -0.555556 -0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.555556 -0.333333
  vertex -1 -0.777778 -0.333333
  vertex -1 -0.777778 -0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 -0.555556 -0.333333
  vertex -0.777778 -0.555556 -0.111111
  vertex -0.777778 -0.777778 -0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 -0.777778 -0.111111
  vertex -0.777778 -0.777778 -0.333333
  vertex -0.777778 -0.555556 -0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.777778 -0.777778 -0.111111
  vertex -0.777778 -0.555556 -0.111111
  vertex -1 -0.555556 -0.111111
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -1 -0.555556 -0.111111
  vertex -1 -0.777778 -0.111111
  vertex -0.777778 -0.777778 -0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.777778 0.333333
  vertex -1 -0.555556 0.333333
  vertex -1 -0.555556 0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.555556 0.111111
  vertex -1 -0.777778 0.111111
  vertex -1 -0.777778 0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 -0.555556 0.111111
  vertex -0.777778 -0.555556 0.333333
  vertex -0.777778 -0.777778 0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 -0.777778 0.333333
  vertex -0.777778 -0.777778 0.111111
  vertex -0.777778 -0.555556 0.111111
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -1 -0.555556 0.111111
  vertex -0.777778 -0.555556 0.111111
  vertex -0.777778 -0.777778 0.111111
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.777778 -0.777778 0.111111
  vertex -1 -0.777778 0.111111
  vertex -1 -0.555556 0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.555556 -0.111111
  vertex -1 -0.333333 -0.111111
  vertex -1 -0.333333 -0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.333333 -0.333333
  vertex -1 -0.555556 -0.333333
  vertex -1 -0.555556 -0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -1 -0.333333 -0.111111
  vertex -0.777778 -0.333333 -0.111111
  vertex -0.777778 -0.333333 -0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.777778 -0.333333 -0.333333
  vertex -1 -0.333333 -0.333333
  vertex -1 -0.333333 -0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.555556 0.111111
  vertex -1 -0.333333 0.111111
  vertex -1 -0.333333 -0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.333333 -0.111111
  vertex -1 -0.555556 -0.111111
  vertex -1 -0.555556 0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 -0.333333 -0.111111
  vertex -0.777778 -0.333333 0.111111
  vertex -0.777778 -0.555556 0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 -0.555556 0.111111
  vertex -0.777778 -0.555556 -0.111111
  vertex -0.777778 -0.333333 -0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.777778 -0.555556 -0.111111
  vertex -0.777778 -0.555556 0.111111
  vertex -1 -0.555556 0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -1 -0.555556 0.111111
  vertex -1 -0.555556 -0.111111
  vertex -0.777778 -0.555556 -0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -1 -0.333333 0.111111
  vertex -0.777778 -0.333333 0.111111
  vertex -0.777778 -0.333333 -0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.777778 -0.333333 -0.111111
  vertex -1 -0.333333 -0.111111
  vertex -1 -0.333333 0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.555556 0.333333
  vertex -1 -0.333333 0.333333
  vertex -1 -0.333333 0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.333333 0.111111
  vertex -1 -0.555556 0.111111
  vertex -1 -0.555556 0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -1 -0.333333 0.333333
  vertex -0.777778 -0.333333 0.333333
  vertex -0.777778 -0.333333 0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.777778 -0.333333 0.111111
  vertex -1 -0.333333 0.111111
  vertex -1 -0.333333 0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.555556 -1 -0.333333
  vertex -0.555556 -1 -0.111111
  vertex -0.777778 -1 -0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.777778 -1 -0.111111
  vertex -0.777778 -1 -0.333333
  vertex -0.555556 -1 -0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.777778 -0.777778 -0.111111
  vertex -0.555556 -0.777778 -0.111111
  vertex -0.555556 -0.777778 -0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.555556 -0.777778 -0.333333
  vertex -0.777778 -0.777778 -0.333333
  vertex -0.777778 -0.777778 -0.111111
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.555556 -1 -0.111111
  vertex -0.555556 -0.777778 -0.111111
  vertex -0.777778 -0.777778 -0.111111
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.777778 -0.777778 -0.111111
  vertex -0.777778 -1 -0.111111
  vertex -0.555556 -1 -0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.555556 -1 0.111111
  vertex -0.555556 -1 0.333333
  vertex -0.777778 -1 0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.777778 -1 0.333333
  vertex -0.777778 -1 0.111111
  vertex -0.555556 -1 0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.777778 -0.777778 0.333333
  vertex -0.555556 -0.777778 0.333333
  vertex -0.555556 -0.777778 0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.555556 -0.777778 0.111111
  vertex -0.777778 -0.777778 0.111111
  vertex -0.777778 -0.777778 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.777778 -0.777778 0.111111
  vertex -0.555556 -0.777778 0.111111
  vertex -0.555556 -1 0.111111
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.555556 -1 0.111111
  vertex -0.777778 -1 0.111111
  vertex -0.777778 -0.777778 0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.555556 -0.555556 -0.333333
  vertex -0.555556 -0.555556 -0.111111
  vertex -0.777778 -0.555556 -0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.777778 -0.555556 -0.111111
  vertex -0.777778 -0.555556 -0.333333
  vertex -0.555556 -0.555556 -0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.777778 -0.333333 -0.111111
  vertex -0.555556 -0.333333 -0.111111
  vertex -0.555556 -0.333333 -0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.555556 -0.333333 -0.333333
  vertex -0.777778 -0.333333 -0.333333
  vertex -0.777778 -0.333333 -0.111111
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.555556 -0.555556 -0.111111
  vertex -0.555556 -0.333333 -0.111111
  vertex -0.777778 -0.333333 -0.111111
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.777778 -0.333333 -0.111111
  vertex -0.777778 -0.555556 -0.111111
  vertex -0.555556 -0.555556 -0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.555556 -0.555556 0.111111
  vertex -0.555556 -0.555556 0.333333
  vertex -0.777778 -0.555556 0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.777778 -0.555556 0.333333
  vertex -0.777778 -0.555556 0.111111
  vertex -0.555556 -0.555556 0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.777778 -0.333333 0.333333
  vertex -0.555556 -0.333333 0.333333
  vertex -0.555556 -0.333333 0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.555556 -0.333333 0.111111
  vertex -0.777778 -0.333333 0.111111
  vertex -0.777778 -0.333333 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.777778 -0.333333 0.111111
  vertex -0.555556 -0.333333 0.111111
  vertex -0.555556 -0.555556 0.111111
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.555556 -0.555556 0.111111
  vertex -0.777778 -0.555556 0.111111
  vertex -0.777778 -0.333333 0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 -0.777778 -0.333333
  vertex -0.333333 -0.777778 -0.111111
  vertex -0.333333 -1 -0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 -1 -0.111111
  vertex -0.333333 -1 -0.333333
  vertex -0.333333 -0.777778 -0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.333333 -1 -0.333333
  vertex -0.333333 -1 -0.111111
  vertex -0.555556 -1 -0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.555556 -1 -0.111111
  vertex -0.555556 -1 -0.333333
  vertex -0.333333 -1 -0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 -1 0.111111
  vertex -0.555556 -0.777778 0.111111
  vertex -0.555556 -0.777778 -0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 -0.777778 -0.111111
  vertex -0.555556 -1 -0.111111
  vertex -0.555556 -1 0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 -0.777778 -0.111111
  vertex -0.333333 -0.777778 0.111111
  vertex -0.333333 -1 0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 -1 0.111111
  vertex -0.333333 -1 -0.111111
  vertex -0.333333 -0.777778 -0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.333333 -1 -0.111111
  vertex -0.333333 -1 0.111111
  vertex -0.555556 -1 0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.555556 -1 0.111111
  vertex -0.555556 -1 -0.111111
  vertex -0.333333 -1 -0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.555556 -0.777778 0.111111
  vertex -0.333333 -0.777778 0.111111
  vertex -0.333333 -0.777778 -0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.333333 -0.777778 -0.111111
  vertex -0.555556 -0.777778 -0.111111
  vertex -0.555556 -0.777778 0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 -0.777778 0.111111
  vertex -0.333333 -0.777778 0.333333
  vertex -0.333333 -1 0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 -1 0.333333
  vertex -0.333333 -1 0.111111
  vertex -0.333333 -0.777778 0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.333333 -1 0.111111
  vertex -0.333333 -1 0.333333
  vertex -0.555556 -1 0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.555556 -1 0.333333
  vertex -0.555556 -1 0.111111
  vertex -0.333333 -1 0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 -0.777778 -0.111111
  vertex -0.555556 -0.555556 -0.111111
  vertex -0.555556 -0.555556 -0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 -0.555556 -0.333333
  vertex -0.555556 -0.777778 -0.333333
  vertex -0.555556 -0.777778 -0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 -0.555556 -0.333333
  vertex -0.333333 -0.555556 -0.111111
  vertex -0.333333 -0.777778 -0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 -0.777778 -0.111111
  vertex -0.333333 -0.777778 -0.333333
  vertex -0.333333 -0.555556 -0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.333333 -0.777778 -0.111111
  vertex -0.333333 -0.555556 -0.111111
  vertex -0.555556 -0.555556 -0.111111
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.555556 -0.555556 -0.111111
  vertex -0.555556 -0.777778 -0.111111
  vertex -0.333333 -0.777778 -0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 -0.777778 0.333333
  vertex -0.555556 -0.555556 0.333333
  vertex -0.555556 -0.555556 0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 -0.555556 0.111111
  vertex -0.555556 -0.777778 0.111111
  vertex -0.555556 -0.777778 0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 -0.555556 0.111111
  vertex -0.333333 -0.555556 0.333333
  vertex -0.333333 -0.777778 0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 -0.777778 0.333333
  vertex -0.333333 -0.777778 0.111111
  vertex -0.333333 -0.555556 0.111111
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.555556 -0.555556 0.111111
  vertex -0.333333 -0.555556 0.111111
  vertex -0.333333 -0.777778 0.111111
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.333333 -0.777778 0.111111
  vertex -0.555556 -0.777778 0.111111
  vertex -0.555556 -0.555556 0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 -0.333333 -0.333333
  vertex -0.333333 -0.333333 -0.111111
  vertex -0.333333 -0.555556 -0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 -0.555556 -0.111111
  vertex -0.333333 -0.555556 -0.333333
  vertex -0.333333 -0.333333 -0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.555556 -0.333333 -0.111111
  vertex -0.333333 -0.333333 -0.111111
  vertex -0.333333 -0.333333 -0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.333333 -0.333333 -0.333333
  vertex -0.555556 -0.333333 -0.333333
  vertex -0.555556 -0.333333 -0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 -0.555556 0.111111
  vertex -0.555556 -0.333333 0.111111
  vertex -0.555556 -0.333333 -0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 -0.333333 -0.111111
  vertex -0.555556 -0.555556 -0.111111
  vertex -0.555556 -0.555556 0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 -0.333333 -0.111111
  vertex -0.333333 -0.333333 0.111111
  vertex -0.333333 -0.555556 0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 -0.555556 0.111111
  vertex -0.333333 -0.555556 -0.111111
  vertex -0.333333 -0.333333 -0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.333333 -0.555556 -0.111111
  vertex -0.333333 -0.555556 0.111111
  vertex -0.555556 -0.555556 0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.555556 -0.555556 0.111111
  vertex -0.555556 -0.555556 -0.111111
  vertex -0.333333 -0.555556 -0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.555556 -0.333333 0.111111
  vertex -0.333333 -0.333333 0.111111
  vertex -0.333333 -0.333333 -0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.333333 -0.333333 -0.111111
  vertex -0.555556 -0.333333 -0.111111
  vertex -0.555556 -0.333333 0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 -0.333333 0.111111
  vertex -0.333333 -0.333333 0.333333
  vertex -0.333333 -0.555556 0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 -0.555556 0.333333
  vertex -0.333333 -0.555556 0.111111
  vertex -0.333333 -0.333333 0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.555556 -0.333333 0.333333
  vertex -0.333333 -0.333333 0.333333
  vertex -0.333333 -0.333333 0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.333333 -0.333333 0.111111
  vertex -0.555556 -0.333333 0.111111
  vertex -0.555556 -0.333333 0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -1 0.555556
  vertex -1 -0.777778 0.555556
  vertex -1 -0.777778 0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.777778 0.333333
  vertex -1 -1 0.333333
  vertex -1 -1 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.777778 -1 0.333333
  vertex -0.777778 -1 0.555556
  vertex -1 -1 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -1 -1 0.555556
  vertex -1 -1 0.333333
  vertex -0.777778 -1 0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -1 0.777778
  vertex -1 -0.777778 0.777778
  vertex -1 -0.777778 0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.777778 0.555556
  vertex -1 -1 0.555556
  vertex -1 -1 0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 -0.777778 0.555556
  vertex -0.777778 -0.777778 0.777778
  vertex -0.777778 -1 0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 -1 0.777778
  vertex -0.777778 -1 0.555556
  vertex -0.777778 -0.777778 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.777778 -1 0.555556
  vertex -0.777778 -1 0.777778
  vertex -1 -1 0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -1 -1 0.777778
  vertex -1 -1 0.555556
  vertex -0.777778 -1 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -1 -0.777778 0.777778
  vertex -0.777778 -0.777778 0.777778
  vertex -0.777778 -0.777778 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.777778 -0.777778 0.555556
  vertex -1 -0.777778 0.555556
  vertex -1 -0.777778 0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -1 1
  vertex -1 -0.777778 1
  vertex -1 -0.777778 0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.777778 0.777778
  vertex -1 -1 0.777778
  vertex -1 -1 1
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.777778 -1 0.777778
  vertex -0.777778 -1 1
  vertex -1 -1 1
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -1 -1 1
  vertex -1 -1 0.777778
  vertex -0.777778 -1 0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.777778 -1 1
  vertex -0.777778 -0.777778 1
  vertex -1 -0.777778 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -1 -0.777778 1
  vertex -1 -1 1
  vertex -0.777778 -1 1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.777778 0.555556
  vertex -1 -0.555556 0.555556
  vertex -1 -0.555556 0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.555556 0.333333
  vertex -1 -0.777778 0.333333
  vertex -1 -0.777778 0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 -0.555556 0.333333
  vertex -0.777778 -0.555556 0.555556
  vertex -0.777778 -0.777778 0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 -0.777778 0.555556
  vertex -0.777778 -0.777778 0.333333
  vertex -0.777778 -0.555556 0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.777778 -0.777778 0.555556
  vertex -0.777778 -0.555556 0.555556
  vertex -1 -0.555556 0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -1 -0.555556 0.555556
  vertex -1 -0.777778 0.555556
  vertex -0.777778 -0.777778 0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.777778 1
  vertex -1 -0.555556 1
  vertex -1 -0.555556 0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.555556 0.777778
  vertex -1 -0.777778 0.777778
  vertex -1 -0.777778 1
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 -0.555556 0.777778
  vertex -0.777778 -0.555556 1
  vertex -0.777778 -0.777778 1
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 -0.777778 1
  vertex -0.777778 -0.777778 0.777778
  vertex -0.777778 -0.555556 0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -1 -0.555556 0.777778
  vertex -0.777778 -0.555556 0.777778
  vertex -0.777778 -0.777778 0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.777778 -0.777778 0.777778
  vertex -1 -0.777778 0.777778
  vertex -1 -0.555556 0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.777778 -0.777778 1
  vertex -0.777778 -0.555556 1
  vertex -1 -0.555556 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -1 -0.555556 1
  vertex -1 -0.777778 1
  vertex -0.777778 -0.777778 1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.555556 0.555556
  vertex -1 -0.333333 0.555556
  vertex -1 -0.333333 0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.333333 0.333333
  vertex -1 -0.555556 0.333333
  vertex -1 -0.555556 0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.555556 0.777778
  vertex -1 -0.333333 0.777778
  vertex -1 -0.333333 0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.333333 0.555556
  vertex -1 -0.555556 0.555556
  vertex -1 -0.555556 0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 -0.333333 0.555556
  vertex -0.777778 -0.333333 0.777778
  vertex -0.777778 -0.555556 0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 -0.555556 0.777778
  vertex -0.777778 -0.555556 0.555556
  vertex -0.777778 -0.333333 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.777778 -0.555556 0.555556
  vertex -0.777778 -0.555556 0.777778
  vertex -1 -0.555556 0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -1 -0.555556 0.777778
  vertex -1 -0.555556 0.555556
  vertex -0.777778 -0.555556 0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.555556 1
  vertex -1 -0.333333 1
  vertex -1 -0.333333 0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.333333 0.777778
  vertex -1 -0.555556 0.777778
  vertex -1 -0.555556 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.777778 -0.555556 1
  vertex -0.777778 -0.333333 1
  vertex -1 -0.333333 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -1 -0.333333 1
  vertex -1 -0.555556 1
  vertex -0.777778 -0.555556 1
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.555556 -1 0.333333
  vertex -0.555556 -1 0.555556
  vertex -0.777778 -1 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.777778 -1 0.555556
  vertex -0.777778 -1 0.333333
  vertex -0.555556 -1 0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.777778 -0.777778 0.555556
  vertex -0.555556 -0.777778 0.555556
  vertex -0.555556 -0.777778 0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.555556 -0.777778 0.333333
  vertex -0.777778 -0.777778 0.333333
  vertex -0.777778 -0.777778 0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.555556 -1 0.555556
  vertex -0.555556 -0.777778 0.555556
  vertex -0.777778 -0.777778 0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.777778 -0.777778 0.555556
  vertex -0.777778 -1 0.555556
  vertex -0.555556 -1 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.555556 -1 0.777778
  vertex -0.555556 -1 1
  vertex -0.777778 -1 1
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.777778 -1 1
  vertex -0.777778 -1 0.777778
  vertex -0.555556 -1 0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.777778 -0.777778 1
  vertex -0.555556 -0.777778 1
  vertex -0.555556 -0.777778 0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.555556 -0.777778 0.777778
  vertex -0.777778 -0.777778 0.777778
  vertex -0.777778 -0.777778 1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.777778 -0.777778 0.777778
  vertex -0.555556 -0.777778 0.777778
  vertex -0.555556 -1 0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.555556 -1 0.777778
  vertex -0.777778 -1 0.777778
  vertex -0.777778 -0.777778 0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.555556 -1 1
  vertex -0.555556 -0.777778 1
  vertex -0.777778 -0.777778 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.777778 -0.777778 1
  vertex -0.777778 -1 1
  vertex -0.555556 -1 1
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.555556 -0.555556 0.333333
  vertex -0.555556 -0.555556 0.555556
  vertex -0.777778 -0.555556 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.777778 -0.555556 0.555556
  vertex -0.777778 -0.555556 0.333333
  vertex -0.555556 -0.555556 0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.555556 -0.555556 0.555556
  vertex -0.555556 -0.333333 0.555556
  vertex -0.777778 -0.333333 0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.777778 -0.333333 0.555556
  vertex -0.777778 -0.555556 0.555556
  vertex -0.555556 -0.555556 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.555556 -0.555556 0.777778
  vertex -0.555556 -0.555556 1
  vertex -0.777778 -0.555556 1
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.777778 -0.555556 1
  vertex -0.777778 -0.555556 0.777778
  vertex -0.555556 -0.555556 0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.777778 -0.333333 0.777778
  vertex -0.555556 -0.333333 0.777778
  vertex -0.555556 -0.555556 0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.555556 -0.555556 0.777778
  vertex -0.777778 -0.555556 0.777778
  vertex -0.777778 -0.333333 0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.555556 -0.555556 1
  vertex -0.555556 -0.333333 1
  vertex -0.777778 -0.333333 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.777778 -0.333333 1
  vertex -0.777778 -0.555556 1
  vertex -0.555556 -0.555556 1
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.333333 -1 0.333333
  vertex -0.333333 -1 0.555556
  vertex -0.555556 -1 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.555556 -1 0.555556
  vertex -0.555556 -1 0.333333
  vertex -0.333333 -1 0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 -1 0.777778
  vertex -0.555556 -0.777778 0.777778
  vertex -0.555556 -0.777778 0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 -0.777778 0.555556
  vertex -0.555556 -1 0.555556
  vertex -0.555556 -1 0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.333333 -1 0.555556
  vertex -0.333333 -1 0.777778
  vertex -0.555556 -1 0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.555556 -1 0.777778
  vertex -0.555556 -1 0.555556
  vertex -0.333333 -1 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.555556 -0.777778 0.777778
  vertex -0.333333 -0.777778 0.777778
  vertex -0.333333 -0.777778 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.333333 -0.777778 0.555556
  vertex -0.555556 -0.777778 0.555556
  vertex -0.555556 -0.777778 0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.333333 -1 0.777778
  vertex -0.333333 -1 1
  vertex -0.555556 -1 1
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.555556 -1 1
  vertex -0.555556 -1 0.777778
  vertex -0.333333 -1 0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.333333 -1 1
  vertex -0.333333 -0.777778 1
  vertex -0.555556 -0.777778 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.555556 -0.777778 1
  vertex -0.555556 -1 1
  vertex -0.333333 -1 1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 -0.777778 0.555556
  vertex -0.555556 -0.555556 0.555556
  vertex -0.555556 -0.555556 0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 -0.555556 0.333333
  vertex -0.555556 -0.777778 0.333333
  vertex -0.555556 -0.777778 0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.333333 -0.777778 0.555556
  vertex -0.333333 -0.555556 0.555556
  vertex -0.555556 -0.555556 0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.555556 -0.555556 0.555556
  vertex -0.555556 -0.777778 0.555556
  vertex -0.333333 -0.777778 0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 -0.777778 1
  vertex -0.555556 -0.555556 1
  vertex -0.555556 -0.555556 0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 -0.555556 0.777778
  vertex -0.555556 -0.777778 0.777778
  vertex -0.555556 -0.777778 1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.555556 -0.555556 0.777778
  vertex -0.333333 -0.555556 0.777778
  vertex -0.333333 -0.777778 0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.333333 -0.777778 0.777778
  vertex -0.555556 -0.777778 0.777778
  vertex -0.555556 -0.555556 0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.333333 -0.777778 1
  vertex -0.333333 -0.555556 1
  vertex -0.555556 -0.555556 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.555556 -0.555556 1
  vertex -0.555556 -0.777778 1
  vertex -0.333333 -0.777778 1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 -0.555556 0.777778
  vertex -0.555556 -0.333333 0.777778
  vertex -0.555556 -0.333333 0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 -0.333333 0.555556
  vertex -0.555556 -0.555556 0.555556
  vertex -0.555556 -0.555556 0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.333333 -0.555556 0.555556
  vertex -0.333333 -0.555556 0.777778
  vertex -0.555556 -0.555556 0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.555556 -0.555556 0.777778
  vertex -0.555556 -0.555556 0.555556
  vertex -0.333333 -0.555556 0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.333333 -0.555556 1
  vertex -0.333333 -0.333333 1
  vertex -0.555556 -0.333333 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.555556 -0.333333 1
  vertex -0.555556 -0.555556 1
  vertex -0.333333 -0.555556 1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.333333 -0.777778
  vertex -1 -0.111111 -0.777778
  vertex -1 -0.111111 -1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.111111 -1
  vertex -1 -0.333333 -1
  vertex -1 -0.333333 -0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -1 -0.111111 -1
  vertex -0.777778 -0.111111 -1
  vertex -0.777778 -0.333333 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.777778 -0.333333 -1
  vertex -1 -0.333333 -1
  vertex -1 -0.111111 -1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.333333 -0.555556
  vertex -1 -0.111111 -0.555556
  vertex -1 -0.111111 -0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.111111 -0.777778
  vertex -1 -0.333333 -0.777778
  vertex -1 -0.333333 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 -0.111111 -0.777778
  vertex -0.777778 -0.111111 -0.555556
  vertex -0.777778 -0.333333 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 -0.333333 -0.555556
  vertex -0.777778 -0.333333 -0.777778
  vertex -0.777778 -0.111111 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -1 -0.111111 -0.555556
  vertex -0.777778 -0.111111 -0.555556
  vertex -0.777778 -0.111111 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.777778 -0.111111 -0.777778
  vertex -1 -0.111111 -0.777778
  vertex -1 -0.111111 -0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.333333 -0.333333
  vertex -1 -0.111111 -0.333333
  vertex -1 -0.111111 -0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.111111 -0.555556
  vertex -1 -0.333333 -0.555556
  vertex -1 -0.333333 -0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.777778 -0.333333 -0.333333
  vertex -0.777778 -0.111111 -0.333333
  vertex -1 -0.111111 -0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -1 -0.111111 -0.333333
  vertex -1 -0.333333 -0.333333
  vertex -0.777778 -0.333333 -0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.111111 -0.777778
  vertex -1 0.111111 -0.777778
  vertex -1 0.111111 -1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.111111 -1
  vertex -1 -0.111111 -1
  vertex -1 -0.111111 -0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 0.111111 -1
  vertex -0.777778 0.111111 -0.777778
  vertex -0.777778 -0.111111 -0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 -0.111111 -0.777778
  vertex -0.777778 -0.111111 -1
  vertex -0.777778 0.111111 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -1 0.111111 -1
  vertex -0.777778 0.111111 -1
  vertex -0.777778 -0.111111 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.777778 -0.111111 -1
  vertex -1 -0.111111 -1
  vertex -1 0.111111 -1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.777778 -0.111111 -0.777778
  vertex -0.777778 0.111111 -0.777778
  vertex -1 0.111111 -0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -1 0.111111 -0.777778
  vertex -1 -0.111111 -0.777778
  vertex -0.777778 -0.111111 -0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.111111 -0.333333
  vertex -1 0.111111 -0.333333
  vertex -1 0.111111 -0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.111111 -0.555556
  vertex -1 -0.111111 -0.555556
  vertex -1 -0.111111 -0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 0.111111 -0.555556
  vertex -0.777778 0.111111 -0.333333
  vertex -0.777778 -0.111111 -0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 -0.111111 -0.333333
  vertex -0.777778 -0.111111 -0.555556
  vertex -0.777778 0.111111 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -1 0.111111 -0.555556
  vertex -0.777778 0.111111 -0.555556
  vertex -0.777778 -0.111111 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.777778 -0.111111 -0.555556
  vertex -1 -0.111111 -0.555556
  vertex -1 0.111111 -0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.777778 -0.111111 -0.333333
  vertex -0.777778 0.111111 -0.333333
  vertex -1 0.111111 -0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -1 0.111111 -0.333333
  vertex -1 -0.111111 -0.333333
  vertex -0.777778 -0.111111 -0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.111111 -0.777778
  vertex -1 0.333333 -0.777778
  vertex -1 0.333333 -1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.333333 -1
  vertex -1 0.111111 -1
  vertex -1 0.111111 -0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -1 0.333333 -1
  vertex -0.777778 0.333333 -1
  vertex -0.777778 0.111111 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.777778 0.111111 -1
  vertex -1 0.111111 -1
  vertex -1 0.333333 -1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.111111 -0.555556
  vertex -1 0.333333 -0.555556
  vertex -1 0.333333 -0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.333333 -0.777778
  vertex -1 0.111111 -0.777778
  vertex -1 0.111111 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 0.333333 -0.777778
  vertex -0.777778 0.333333 -0.555556
  vertex -0.777778 0.111111 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 0.111111 -0.555556
  vertex -0.777778 0.111111 -0.777778
  vertex -0.777778 0.333333 -0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.777778 0.111111 -0.777778
  vertex -0.777778 0.111111 -0.555556
  vertex -1 0.111111 -0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -1 0.111111 -0.555556
  vertex -1 0.111111 -0.777778
  vertex -0.777778 0.111111 -0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.111111 -0.333333
  vertex -1 0.333333 -0.333333
  vertex -1 0.333333 -0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.333333 -0.555556
  vertex -1 0.111111 -0.555556
  vertex -1 0.111111 -0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.777778 0.111111 -0.333333
  vertex -0.777778 0.333333 -0.333333
  vertex -1 0.333333 -0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -1 0.333333 -0.333333
  vertex -1 0.111111 -0.333333
  vertex -0.777778 0.111111 -0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.777778 -0.111111 -0.777778
  vertex -0.555556 -0.111111 -0.777778
  vertex -0.555556 -0.111111 -1
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.555556 -0.111111 -1
  vertex -0.777778 -0.111111 -1
  vertex -0.777778 -0.111111 -0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.777778 -0.111111 -1
  vertex -0.555556 -0.111111 -1
  vertex -0.555556 -0.333333 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.555556 -0.333333 -1
  vertex -0.777778 -0.333333 -1
  vertex -0.777778 -0.111111 -1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.555556 -0.333333 -0.777778
  vertex -0.555556 -0.111111 -0.777778
  vertex -0.777778 -0.111111 -0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.777778 -0.111111 -0.777778
  vertex -0.777778 -0.333333 -0.777778
  vertex -0.555556 -0.333333 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.777778 -0.111111 -0.333333
  vertex -0.555556 -0.111111 -0.333333
  vertex -0.555556 -0.111111 -0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.555556 -0.111111 -0.555556
  vertex -0.777778 -0.111111 -0.555556
  vertex -0.777778 -0.111111 -0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.777778 -0.111111 -0.555556
  vertex -0.555556 -0.111111 -0.555556
  vertex -0.555556 -0.333333 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.555556 -0.333333 -0.555556
  vertex -0.777778 -0.333333 -0.555556
  vertex -0.777778 -0.111111 -0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.555556 -0.333333 -0.333333
  vertex -0.555556 -0.111111 -0.333333
  vertex -0.777778 -0.111111 -0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.777778 -0.111111 -0.333333
  vertex -0.777778 -0.333333 -0.333333
  vertex -0.555556 -0.333333 -0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.555556 0.111111 -1
  vertex -0.555556 0.111111 -0.777778
  vertex -0.777778 0.111111 -0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.777778 0.111111 -0.777778
  vertex -0.777778 0.111111 -1
  vertex -0.555556 0.111111 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.777778 0.333333 -1
  vertex -0.555556 0.333333 -1
  vertex -0.555556 0.111111 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.555556 0.111111 -1
  vertex -0.777778 0.111111 -1
  vertex -0.777778 0.333333 -1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.555556 0.111111 -0.777778
  vertex -0.555556 0.333333 -0.777778
  vertex -0.777778 0.333333 -0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.777778 0.333333 -0.777778
  vertex -0.777778 0.111111 -0.777778
  vertex -0.555556 0.111111 -0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.555556 0.111111 -0.555556
  vertex -0.555556 0.111111 -0.333333
  vertex -0.777778 0.111111 -0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.777778 0.111111 -0.333333
  vertex -0.777778 0.111111 -0.555556
  vertex -0.555556 0.111111 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.777778 0.333333 -0.555556
  vertex -0.555556 0.333333 -0.555556
  vertex -0.555556 0.111111 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.555556 0.111111 -0.555556
  vertex -0.777778 0.111111 -0.555556
  vertex -0.777778 0.333333 -0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.555556 0.111111 -0.333333
  vertex -0.555556 0.333333 -0.333333
  vertex -0.777778 0.333333 -0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.777778 0.333333 -0.333333
  vertex -0.777778 0.111111 -0.333333
  vertex -0.555556 0.111111 -0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 -0.111111 -1
  vertex -0.333333 -0.111111 -0.777778
  vertex -0.333333 -0.333333 -0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 -0.333333 -0.777778
  vertex -0.333333 -0.333333 -1
  vertex -0.333333 -0.111111 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.555556 -0.111111 -1
  vertex -0.333333 -0.111111 -1
  vertex -0.333333 -0.333333 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.333333 -0.333333 -1
  vertex -0.555556 -0.333333 -1
  vertex -0.555556 -0.111111 -1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 -0.333333 -0.555556
  vertex -0.555556 -0.111111 -0.555556
  vertex -0.555556 -0.111111 -0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 -0.111111 -0.777778
  vertex -0.555556 -0.333333 -0.777778
  vertex -0.555556 -0.333333 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 -0.111111 -0.777778
  vertex -0.333333 -0.111111 -0.555556
  vertex -0.333333 -0.333333 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 -0.333333 -0.555556
  vertex -0.333333 -0.333333 -0.777778
  vertex -0.333333 -0.111111 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.555556 -0.111111 -0.555556
  vertex -0.333333 -0.111111 -0.555556
  vertex -0.333333 -0.111111 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.333333 -0.111111 -0.777778
  vertex -0.555556 -0.111111 -0.777778
  vertex -0.555556 -0.111111 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 -0.111111 -0.555556
  vertex -0.333333 -0.111111 -0.333333
  vertex -0.333333 -0.333333 -0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 -0.333333 -0.333333
  vertex -0.333333 -0.333333 -0.555556
  vertex -0.333333 -0.111111 -0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.333333 -0.333333 -0.333333
  vertex -0.333333 -0.111111 -0.333333
  vertex -0.555556 -0.111111 -0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.555556 -0.111111 -0.333333
  vertex -0.555556 -0.333333 -0.333333
  vertex -0.333333 -0.333333 -0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 -0.111111 -0.777778
  vertex -0.555556 0.111111 -0.777778
  vertex -0.555556 0.111111 -1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 0.111111 -1
  vertex -0.555556 -0.111111 -1
  vertex -0.555556 -0.111111 -0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 0.111111 -1
  vertex -0.333333 0.111111 -0.777778
  vertex -0.333333 -0.111111 -0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 -0.111111 -0.777778
  vertex -0.333333 -0.111111 -1
  vertex -0.333333 0.111111 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.555556 0.111111 -1
  vertex -0.333333 0.111111 -1
  vertex -0.333333 -0.111111 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.333333 -0.111111 -1
  vertex -0.555556 -0.111111 -1
  vertex -0.555556 0.111111 -1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.333333 -0.111111 -0.777778
  vertex -0.333333 0.111111 -0.777778
  vertex -0.555556 0.111111 -0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.555556 0.111111 -0.777778
  vertex -0.555556 -0.111111 -0.777778
  vertex -0.333333 -0.111111 -0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 -0.111111 -0.333333
  vertex -0.555556 0.111111 -0.333333
  vertex -0.555556 0.111111 -0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 0.111111 -0.555556
  vertex -0.555556 -0.111111 -0.555556
  vertex -0.555556 -0.111111 -0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 0.111111 -0.555556
  vertex -0.333333 0.111111 -0.333333
  vertex -0.333333 -0.111111 -0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 -0.111111 -0.333333
  vertex -0.333333 -0.111111 -0.555556
  vertex -0.333333 0.111111 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.555556 0.111111 -0.555556
  vertex -0.333333 0.111111 -0.555556
  vertex -0.333333 -0.111111 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.333333 -0.111111 -0.555556
  vertex -0.555556 -0.111111 -0.555556
  vertex -0.555556 0.111111 -0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.333333 -0.111111 -0.333333
  vertex -0.333333 0.111111 -0.333333
  vertex -0.555556 0.111111 -0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.555556 0.111111 -0.333333
  vertex -0.555556 -0.111111 -0.333333
  vertex -0.333333 -0.111111 -0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 0.333333 -1
  vertex -0.333333 0.333333 -0.777778
  vertex -0.333333 0.111111 -0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 0.111111 -0.777778
  vertex -0.333333 0.111111 -1
  vertex -0.333333 0.333333 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.555556 0.333333 -1
  vertex -0.333333 0.333333 -1
  vertex -0.333333 0.111111 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.333333 0.111111 -1
  vertex -0.555556 0.111111 -1
  vertex -0.555556 0.333333 -1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 0.111111 -0.555556
  vertex -0.555556 0.333333 -0.555556
  vertex -0.555556 0.333333 -0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 0.333333 -0.777778
  vertex -0.555556 0.111111 -0.777778
  vertex -0.555556 0.111111 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 0.333333 -0.777778
  vertex -0.333333 0.333333 -0.555556
  vertex -0.333333 0.111111 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 0.111111 -0.555556
  vertex -0.333333 0.111111 -0.777778
  vertex -0.333333 0.333333 -0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.333333 0.111111 -0.777778
  vertex -0.333333 0.111111 -0.555556
  vertex -0.555556 0.111111 -0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.555556 0.111111 -0.555556
  vertex -0.555556 0.111111 -0.777778
  vertex -0.333333 0.111111 -0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 0.333333 -0.555556
  vertex -0.333333 0.333333 -0.333333
  vertex -0.333333 0.111111 -0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 0.111111 -0.333333
  vertex -0.333333 0.111111 -0.555556
  vertex -0.333333 0.333333 -0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.333333 0.111111 -0.333333
  vertex -0.333333 0.333333 -0.333333
  vertex -0.555556 0.333333 -0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.555556 0.333333 -0.333333
  vertex -0.555556 0.111111 -0.333333
  vertex -0.333333 0.111111 -0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.333333 0.555556
  vertex -1 -0.111111 0.555556
  vertex -1 -0.111111 0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.111111 0.333333
  vertex -1 -0.333333 0.333333
  vertex -1 -0.333333 0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -1 -0.111111 0.333333
  vertex -0.777778 -0.111111 0.333333
  vertex -0.777778 -0.333333 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.777778 -0.333333 0.333333
  vertex -1 -0.333333 0.333333
  vertex -1 -0.111111 0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.333333 0.777778
  vertex -1 -0.111111 0.777778
  vertex -1 -0.111111 0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.111111 0.555556
  vertex -1 -0.333333 0.555556
  vertex -1 -0.333333 0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 -0.111111 0.555556
  vertex -0.777778 -0.111111 0.777778
  vertex -0.777778 -0.333333 0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 -0.333333 0.777778
  vertex -0.777778 -0.333333 0.555556
  vertex -0.777778 -0.111111 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -1 -0.111111 0.777778
  vertex -0.777778 -0.111111 0.777778
  vertex -0.777778 -0.111111 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.777778 -0.111111 0.555556
  vertex -1 -0.111111 0.555556
  vertex -1 -0.111111 0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.333333 1
  vertex -1 -0.111111 1
  vertex -1 -0.111111 0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.111111 0.777778
  vertex -1 -0.333333 0.777778
  vertex -1 -0.333333 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.777778 -0.333333 1
  vertex -0.777778 -0.111111 1
  vertex -1 -0.111111 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -1 -0.111111 1
  vertex -1 -0.333333 1
  vertex -0.777778 -0.333333 1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.111111 0.555556
  vertex -1 0.111111 0.555556
  vertex -1 0.111111 0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.111111 0.333333
  vertex -1 -0.111111 0.333333
  vertex -1 -0.111111 0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 0.111111 0.333333
  vertex -0.777778 0.111111 0.555556
  vertex -0.777778 -0.111111 0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 -0.111111 0.555556
  vertex -0.777778 -0.111111 0.333333
  vertex -0.777778 0.111111 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -1 0.111111 0.333333
  vertex -0.777778 0.111111 0.333333
  vertex -0.777778 -0.111111 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.777778 -0.111111 0.333333
  vertex -1 -0.111111 0.333333
  vertex -1 0.111111 0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.777778 -0.111111 0.555556
  vertex -0.777778 0.111111 0.555556
  vertex -1 0.111111 0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -1 0.111111 0.555556
  vertex -1 -0.111111 0.555556
  vertex -0.777778 -0.111111 0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 -0.111111 1
  vertex -1 0.111111 1
  vertex -1 0.111111 0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.111111 0.777778
  vertex -1 -0.111111 0.777778
  vertex -1 -0.111111 1
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 0.111111 0.777778
  vertex -0.777778 0.111111 1
  vertex -0.777778 -0.111111 1
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 -0.111111 1
  vertex -0.777778 -0.111111 0.777778
  vertex -0.777778 0.111111 0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -1 0.111111 0.777778
  vertex -0.777778 0.111111 0.777778
  vertex -0.777778 -0.111111 0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.777778 -0.111111 0.777778
  vertex -1 -0.111111 0.777778
  vertex -1 0.111111 0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.777778 -0.111111 1
  vertex -0.777778 0.111111 1
  vertex -1 0.111111 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -1 0.111111 1
  vertex -1 -0.111111 1
  vertex -0.777778 -0.111111 1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.111111 0.555556
  vertex -1 0.333333 0.555556
  vertex -1 0.333333 0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.333333 0.333333
  vertex -1 0.111111 0.333333
  vertex -1 0.111111 0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -1 0.333333 0.333333
  vertex -0.777778 0.333333 0.333333
  vertex -0.777778 0.111111 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.777778 0.111111 0.333333
  vertex -1 0.111111 0.333333
  vertex -1 0.333333 0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.111111 0.777778
  vertex -1 0.333333 0.777778
  vertex -1 0.333333 0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.333333 0.555556
  vertex -1 0.111111 0.555556
  vertex -1 0.111111 0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 0.333333 0.555556
  vertex -0.777778 0.333333 0.777778
  vertex -0.777778 0.111111 0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 0.111111 0.777778
  vertex -0.777778 0.111111 0.555556
  vertex -0.777778 0.333333 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.777778 0.111111 0.555556
  vertex -0.777778 0.111111 0.777778
  vertex -1 0.111111 0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -1 0.111111 0.777778
  vertex -1 0.111111 0.555556
  vertex -0.777778 0.111111 0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.111111 1
  vertex -1 0.333333 1
  vertex -1 0.333333 0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.333333 0.777778
  vertex -1 0.111111 0.777778
  vertex -1 0.111111 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.777778 0.111111 1
  vertex -0.777778 0.333333 1
  vertex -1 0.333333 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -1 0.333333 1
  vertex -1 0.111111 1
  vertex -0.777778 0.111111 1
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.777778 -0.111111 0.555556
  vertex -0.555556 -0.111111 0.555556
  vertex -0.555556 -0.111111 0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.555556 -0.111111 0.333333
  vertex -0.777778 -0.111111 0.333333
  vertex -0.777778 -0.111111 0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.777778 -0.111111 0.333333
  vertex -0.555556 -0.111111 0.333333
  vertex -0.555556 -0.333333 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.555556 -0.333333 0.333333
  vertex -0.777778 -0.333333 0.333333
  vertex -0.777778 -0.111111 0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.555556 -0.333333 0.555556
  vertex -0.555556 -0.111111 0.555556
  vertex -0.777778 -0.111111 0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.777778 -0.111111 0.555556
  vertex -0.777778 -0.333333 0.555556
  vertex -0.555556 -0.333333 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.777778 -0.111111 1
  vertex -0.555556 -0.111111 1
  vertex -0.555556 -0.111111 0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.555556 -0.111111 0.777778
  vertex -0.777778 -0.111111 0.777778
  vertex -0.777778 -0.111111 1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.777778 -0.111111 0.777778
  vertex -0.555556 -0.111111 0.777778
  vertex -0.555556 -0.333333 0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.555556 -0.333333 0.777778
  vertex -0.777778 -0.333333 0.777778
  vertex -0.777778 -0.111111 0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.555556 -0.333333 1
  vertex -0.555556 -0.111111 1
  vertex -0.777778 -0.111111 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.777778 -0.111111 1
  vertex -0.777778 -0.333333 1
  vertex -0.555556 -0.333333 1
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.555556 0.111111 0.333333
  vertex -0.555556 0.111111 0.555556
  vertex -0.777778 0.111111 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.777778 0.111111 0.555556
  vertex -0.777778 0.111111 0.333333
  vertex -0.555556 0.111111 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.777778 0.333333 0.333333
  vertex -0.555556 0.333333 0.333333
  vertex -0.555556 0.111111 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.555556 0.111111 0.333333
  vertex -0.777778 0.111111 0.333333
  vertex -0.777778 0.333333 0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.555556 0.111111 0.555556
  vertex -0.555556 0.333333 0.555556
  vertex -0.777778 0.333333 0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.777778 0.333333 0.555556
  vertex -0.777778 0.111111 0.555556
  vertex -0.555556 0.111111 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.555556 0.111111 0.777778
  vertex -0.555556 0.111111 1
  vertex -0.777778 0.111111 1
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.777778 0.111111 1
  vertex -0.777778 0.111111 0.777778
  vertex -0.555556 0.111111 0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.777778 0.333333 0.777778
  vertex -0.555556 0.333333 0.777778
  vertex -0.555556 0.111111 0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.555556 0.111111 0.777778
  vertex -0.777778 0.111111 0.777778
  vertex -0.777778 0.333333 0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.555556 0.111111 1
  vertex -0.555556 0.333333 1
  vertex -0.777778 0.333333 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.777778 0.333333 1
  vertex -0.777778 0.111111 1
  vertex -0.555556 0.111111 1
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 -0.111111 0.333333
  vertex -0.333333 -0.111111 0.555556
  vertex -0.333333 -0.333333 0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 -0.333333 0.555556
  vertex -0.333333 -0.333333 0.333333
  vertex -0.333333 -0.111111 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.555556 -0.111111 0.333333
  vertex -0.333333 -0.111111 0.333333
  vertex -0.333333 -0.333333 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.333333 -0.333333 0.333333
  vertex -0.555556 -0.333333 0.333333
  vertex -0.555556 -0.111111 0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 -0.333333 0.777778
  vertex -0.555556 -0.111111 0.777778
  vertex -0.555556 -0.111111 0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 -0.111111 0.555556
  vertex -0.555556 -0.333333 0.555556
  vertex -0.555556 -0.333333 0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 -0.111111 0.555556
  vertex -0.333333 -0.111111 0.777778
  vertex -0.333333 -0.333333 0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 -0.333333 0.777778
  vertex -0.333333 -0.333333 0.555556
  vertex -0.333333 -0.111111 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.555556 -0.111111 0.777778
  vertex -0.333333 -0.111111 0.777778
  vertex -0.333333 -0.111111 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.333333 -0.111111 0.555556
  vertex -0.555556 -0.111111 0.555556
  vertex -0.555556 -0.111111 0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 -0.111111 0.777778
  vertex -0.333333 -0.111111 1
  vertex -0.333333 -0.333333 1
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 -0.333333 1
  vertex -0.333333 -0.333333 0.777778
  vertex -0.333333 -0.111111 0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.333333 -0.333333 1
  vertex -0.333333 -0.111111 1
  vertex -0.555556 -0.111111 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.555556 -0.111111 1
  vertex -0.555556 -0.333333 1
  vertex -0.333333 -0.333333 1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 -0.111111 0.555556
  vertex -0.555556 0.111111 0.555556
  vertex -0.555556 0.111111 0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 0.111111 0.333333
  vertex -0.555556 -0.111111 0.333333
  vertex -0.555556 -0.111111 0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 0.111111 0.333333
  vertex -0.333333 0.111111 0.555556
  vertex -0.333333 -0.111111 0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 -0.111111 0.555556
  vertex -0.333333 -0.111111 0.333333
  vertex -0.333333 0.111111 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.555556 0.111111 0.333333
  vertex -0.333333 0.111111 0.333333
  vertex -0.333333 -0.111111 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.333333 -0.111111 0.333333
  vertex -0.555556 -0.111111 0.333333
  vertex -0.555556 0.111111 0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.333333 -0.111111 0.555556
  vertex -0.333333 0.111111 0.555556
  vertex -0.555556 0.111111 0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.555556 0.111111 0.555556
  vertex -0.555556 -0.111111 0.555556
  vertex -0.333333 -0.111111 0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 -0.111111 1
  vertex -0.555556 0.111111 1
  vertex -0.555556 0.111111 0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 0.111111 0.777778
  vertex -0.555556 -0.111111 0.777778
  vertex -0.555556 -0.111111 1
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 0.111111 0.777778
  vertex -0.333333 0.111111 1
  vertex -0.333333 -0.111111 1
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 -0.111111 1
  vertex -0.333333 -0.111111 0.777778
  vertex -0.333333 0.111111 0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.555556 0.111111 0.777778
  vertex -0.333333 0.111111 0.777778
  vertex -0.333333 -0.111111 0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.333333 -0.111111 0.777778
  vertex -0.555556 -0.111111 0.777778
  vertex -0.555556 0.111111 0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.333333 -0.111111 1
  vertex -0.333333 0.111111 1
  vertex -0.555556 0.111111 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.555556 0.111111 1
  vertex -0.555556 -0.111111 1
  vertex -0.333333 -0.111111 1
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 0.333333 0.333333
  vertex -0.333333 0.333333 0.555556
  vertex -0.333333 0.111111 0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 0.111111 0.555556
  vertex -0.333333 0.111111 0.333333
  vertex -0.333333 0.333333 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.555556 0.333333 0.333333
  vertex -0.333333 0.333333 0.333333
  vertex -0.333333 0.111111 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.333333 0.111111 0.333333
  vertex -0.555556 0.111111 0.333333
  vertex -0.555556 0.333333 0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 0.111111 0.777778
  vertex -0.555556 0.333333 0.777778
  vertex -0.555556 0.333333 0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 0.333333 0.555556
  vertex -0.555556 0.111111 0.555556
  vertex -0.555556 0.111111 0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 0.333333 0.555556
  vertex -0.333333 0.333333 0.777778
  vertex -0.333333 0.111111 0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 0.111111 0.777778
  vertex -0.333333 0.111111 0.555556
  vertex -0.333333 0.333333 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.333333 0.111111 0.555556
  vertex -0.333333 0.111111 0.777778
  vertex -0.555556 0.111111 0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.555556 0.111111 0.777778
  vertex -0.555556 0.111111 0.555556
  vertex -0.333333 0.111111 0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 0.333333 0.777778
  vertex -0.333333 0.333333 1
  vertex -0.333333 0.111111 1
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 0.111111 1
  vertex -0.333333 0.111111 0.777778
  vertex -0.333333 0.333333 0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.333333 0.111111 1
  vertex -0.333333 0.333333 1
  vertex -0.555556 0.333333 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.555556 0.333333 1
  vertex -0.555556 0.111111 1
  vertex -0.333333 0.111111 1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.333333 -0.777778
  vertex -1 0.555556 -0.777778
  vertex -1 0.555556 -1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.555556 -1
  vertex -1 0.333333 -1
  vertex -1 0.333333 -0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -1 0.555556 -1
  vertex -0.777778 0.555556 -1
  vertex -0.777778 0.333333 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.777778 0.333333 -1
  vertex -1 0.333333 -1
  vertex -1 0.555556 -1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.333333 -0.555556
  vertex -1 0.555556 -0.555556
  vertex -1 0.555556 -0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.555556 -0.777778
  vertex -1 0.333333 -0.777778
  vertex -1 0.333333 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 0.555556 -0.777778
  vertex -0.777778 0.555556 -0.555556
  vertex -0.777778 0.333333 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 0.333333 -0.555556
  vertex -0.777778 0.333333 -0.777778
  vertex -0.777778 0.555556 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -1 0.555556 -0.555556
  vertex -0.777778 0.555556 -0.555556
  vertex -0.777778 0.555556 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.777778 0.555556 -0.777778
  vertex -1 0.555556 -0.777778
  vertex -1 0.555556 -0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.333333 -0.333333
  vertex -1 0.555556 -0.333333
  vertex -1 0.555556 -0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.555556 -0.555556
  vertex -1 0.333333 -0.555556
  vertex -1 0.333333 -0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.555556 -0.777778
  vertex -1 0.777778 -0.777778
  vertex -1 0.777778 -1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.777778 -1
  vertex -1 0.555556 -1
  vertex -1 0.555556 -0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 0.777778 -1
  vertex -0.777778 0.777778 -0.777778
  vertex -0.777778 0.555556 -0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 0.555556 -0.777778
  vertex -0.777778 0.555556 -1
  vertex -0.777778 0.777778 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -1 0.777778 -1
  vertex -0.777778 0.777778 -1
  vertex -0.777778 0.555556 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.777778 0.555556 -1
  vertex -1 0.555556 -1
  vertex -1 0.777778 -1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.777778 0.555556 -0.777778
  vertex -0.777778 0.777778 -0.777778
  vertex -1 0.777778 -0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -1 0.777778 -0.777778
  vertex -1 0.555556 -0.777778
  vertex -0.777778 0.555556 -0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.555556 -0.333333
  vertex -1 0.777778 -0.333333
  vertex -1 0.777778 -0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.777778 -0.555556
  vertex -1 0.555556 -0.555556
  vertex -1 0.555556 -0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 0.777778 -0.555556
  vertex -0.777778 0.777778 -0.333333
  vertex -0.777778 0.555556 -0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 0.555556 -0.333333
  vertex -0.777778 0.555556 -0.555556
  vertex -0.777778 0.777778 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -1 0.777778 -0.555556
  vertex -0.777778 0.777778 -0.555556
  vertex -0.777778 0.555556 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.777778 0.555556 -0.555556
  vertex -1 0.555556 -0.555556
  vertex -1 0.777778 -0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.777778 -0.777778
  vertex -1 1 -0.777778
  vertex -1 1 -1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 1 -1
  vertex -1 0.777778 -1
  vertex -1 0.777778 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -1 1 -0.777778
  vertex -0.777778 1 -0.777778
  vertex -0.777778 1 -1
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.777778 1 -1
  vertex -1 1 -1
  vertex -1 1 -0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -1 1 -1
  vertex -0.777778 1 -1
  vertex -0.777778 0.777778 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.777778 0.777778 -1
  vertex -1 0.777778 -1
  vertex -1 1 -1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.777778 -0.555556
  vertex -1 1 -0.555556
  vertex -1 1 -0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 1 -0.777778
  vertex -1 0.777778 -0.777778
  vertex -1 0.777778 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 1 -0.777778
  vertex -0.777778 1 -0.555556
  vertex -0.777778 0.777778 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 0.777778 -0.555556
  vertex -0.777778 0.777778 -0.777778
  vertex -0.777778 1 -0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.777778 0.777778 -0.777778
  vertex -0.777778 0.777778 -0.555556
  vertex -1 0.777778 -0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -1 0.777778 -0.555556
  vertex -1 0.777778 -0.777778
  vertex -0.777778 0.777778 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -1 1 -0.555556
  vertex -0.777778 1 -0.555556
  vertex -0.777778 1 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.777778 1 -0.777778
  vertex -1 1 -0.777778
  vertex -1 1 -0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.777778 -0.333333
  vertex -1 1 -0.333333
  vertex -1 1 -0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 1 -0.555556
  vertex -1 0.777778 -0.555556
  vertex -1 0.777778 -0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -1 1 -0.333333
  vertex -0.777778 1 -0.333333
  vertex -0.777778 1 -0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.777778 1 -0.555556
  vertex -1 1 -0.555556
  vertex -1 1 -0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.777778 0.555556 -0.777778
  vertex -0.555556 0.555556 -0.777778
  vertex -0.555556 0.555556 -1
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.555556 0.555556 -1
  vertex -0.777778 0.555556 -1
  vertex -0.777778 0.555556 -0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.777778 0.555556 -1
  vertex -0.555556 0.555556 -1
  vertex -0.555556 0.333333 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.555556 0.333333 -1
  vertex -0.777778 0.333333 -1
  vertex -0.777778 0.555556 -1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.555556 0.333333 -0.777778
  vertex -0.555556 0.555556 -0.777778
  vertex -0.777778 0.555556 -0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.777778 0.555556 -0.777778
  vertex -0.777778 0.333333 -0.777778
  vertex -0.555556 0.333333 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.777778 0.555556 -0.333333
  vertex -0.555556 0.555556 -0.333333
  vertex -0.555556 0.555556 -0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.555556 0.555556 -0.555556
  vertex -0.777778 0.555556 -0.555556
  vertex -0.777778 0.555556 -0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.777778 0.555556 -0.555556
  vertex -0.555556 0.555556 -0.555556
  vertex -0.555556 0.333333 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.555556 0.333333 -0.555556
  vertex -0.777778 0.333333 -0.555556
  vertex -0.777778 0.555556 -0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.555556 0.777778 -1
  vertex -0.555556 0.777778 -0.777778
  vertex -0.777778 0.777778 -0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.777778 0.777778 -0.777778
  vertex -0.777778 0.777778 -1
  vertex -0.555556 0.777778 -1
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.777778 1 -0.777778
  vertex -0.555556 1 -0.777778
  vertex -0.555556 1 -1
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.555556 1 -1
  vertex -0.777778 1 -1
  vertex -0.777778 1 -0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.777778 1 -1
  vertex -0.555556 1 -1
  vertex -0.555556 0.777778 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.555556 0.777778 -1
  vertex -0.777778 0.777778 -1
  vertex -0.777778 1 -1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.555556 0.777778 -0.777778
  vertex -0.555556 1 -0.777778
  vertex -0.777778 1 -0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.777778 1 -0.777778
  vertex -0.777778 0.777778 -0.777778
  vertex -0.555556 0.777778 -0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.555556 0.777778 -0.555556
  vertex -0.555556 0.777778 -0.333333
  vertex -0.777778 0.777778 -0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.777778 0.777778 -0.333333
  vertex -0.777778 0.777778 -0.555556
  vertex -0.555556 0.777778 -0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.777778 1 -0.333333
  vertex -0.555556 1 -0.333333
  vertex -0.555556 1 -0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.555556 1 -0.555556
  vertex -0.777778 1 -0.555556
  vertex -0.777778 1 -0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.777778 1 -0.555556
  vertex -0.555556 1 -0.555556
  vertex -0.555556 0.777778 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.555556 0.777778 -0.555556
  vertex -0.777778 0.777778 -0.555556
  vertex -0.777778 1 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.555556 0.555556 -1
  vertex -0.333333 0.555556 -1
  vertex -0.333333 0.333333 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.333333 0.333333 -1
  vertex -0.555556 0.333333 -1
  vertex -0.555556 0.555556 -1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 0.333333 -0.555556
  vertex -0.555556 0.555556 -0.555556
  vertex -0.555556 0.555556 -0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 0.555556 -0.777778
  vertex -0.555556 0.333333 -0.777778
  vertex -0.555556 0.333333 -0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.555556 0.555556 -0.555556
  vertex -0.333333 0.555556 -0.555556
  vertex -0.333333 0.555556 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.333333 0.555556 -0.777778
  vertex -0.555556 0.555556 -0.777778
  vertex -0.555556 0.555556 -0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 0.555556 -0.777778
  vertex -0.555556 0.777778 -0.777778
  vertex -0.555556 0.777778 -1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 0.777778 -1
  vertex -0.555556 0.555556 -1
  vertex -0.555556 0.555556 -0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.555556 0.777778 -1
  vertex -0.333333 0.777778 -1
  vertex -0.333333 0.555556 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.333333 0.555556 -1
  vertex -0.555556 0.555556 -1
  vertex -0.555556 0.777778 -1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.333333 0.555556 -0.777778
  vertex -0.333333 0.777778 -0.777778
  vertex -0.555556 0.777778 -0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.555556 0.777778 -0.777778
  vertex -0.555556 0.555556 -0.777778
  vertex -0.333333 0.555556 -0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 0.555556 -0.333333
  vertex -0.555556 0.777778 -0.333333
  vertex -0.555556 0.777778 -0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 0.777778 -0.555556
  vertex -0.555556 0.555556 -0.555556
  vertex -0.555556 0.555556 -0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.555556 0.777778 -0.555556
  vertex -0.333333 0.777778 -0.555556
  vertex -0.333333 0.555556 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.333333 0.555556 -0.555556
  vertex -0.555556 0.555556 -0.555556
  vertex -0.555556 0.777778 -0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.555556 1 -0.777778
  vertex -0.333333 1 -0.777778
  vertex -0.333333 1 -1
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.333333 1 -1
  vertex -0.555556 1 -1
  vertex -0.555556 1 -0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.555556 1 -1
  vertex -0.333333 1 -1
  vertex -0.333333 0.777778 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.333333 0.777778 -1
  vertex -0.555556 0.777778 -1
  vertex -0.555556 1 -1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 0.777778 -0.555556
  vertex -0.555556 1 -0.555556
  vertex -0.555556 1 -0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 1 -0.777778
  vertex -0.555556 0.777778 -0.777778
  vertex -0.555556 0.777778 -0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.333333 0.777778 -0.777778
  vertex -0.333333 0.777778 -0.555556
  vertex -0.555556 0.777778 -0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.555556 0.777778 -0.555556
  vertex -0.555556 0.777778 -0.777778
  vertex -0.333333 0.777778 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.555556 1 -0.555556
  vertex -0.333333 1 -0.555556
  vertex -0.333333 1 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.333333 1 -0.777778
  vertex -0.555556 1 -0.777778
  vertex -0.555556 1 -0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.555556 1 -0.333333
  vertex -0.333333 1 -0.333333
  vertex -0.333333 1 -0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.333333 1 -0.555556
  vertex -0.555556 1 -0.555556
  vertex -0.555556 1 -0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.333333 -0.111111
  vertex -1 0.555556 -0.111111
  vertex -1 0.555556 -0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.555556 -0.333333
  vertex -1 0.333333 -0.333333
  vertex -1 0.333333 -0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.777778 0.333333 -0.333333
  vertex -0.777778 0.333333 -0.111111
  vertex -1 0.333333 -0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -1 0.333333 -0.111111
  vertex -1 0.333333 -0.333333
  vertex -0.777778 0.333333 -0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.333333 0.111111
  vertex -1 0.555556 0.111111
  vertex -1 0.555556 -0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.555556 -0.111111
  vertex -1 0.333333 -0.111111
  vertex -1 0.333333 0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 0.555556 -0.111111
  vertex -0.777778 0.555556 0.111111
  vertex -0.777778 0.333333 0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 0.333333 0.111111
  vertex -0.777778 0.333333 -0.111111
  vertex -0.777778 0.555556 -0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.777778 0.333333 -0.111111
  vertex -0.777778 0.333333 0.111111
  vertex -1 0.333333 0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -1 0.333333 0.111111
  vertex -1 0.333333 -0.111111
  vertex -0.777778 0.333333 -0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -1 0.555556 0.111111
  vertex -0.777778 0.555556 0.111111
  vertex -0.777778 0.555556 -0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.777778 0.555556 -0.111111
  vertex -1 0.555556 -0.111111
  vertex -1 0.555556 0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.333333 0.333333
  vertex -1 0.555556 0.333333
  vertex -1 0.555556 0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.555556 0.111111
  vertex -1 0.333333 0.111111
  vertex -1 0.333333 0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.777778 0.333333 0.111111
  vertex -0.777778 0.333333 0.333333
  vertex -1 0.333333 0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -1 0.333333 0.333333
  vertex -1 0.333333 0.111111
  vertex -0.777778 0.333333 0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.555556 -0.111111
  vertex -1 0.777778 -0.111111
  vertex -1 0.777778 -0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.777778 -0.333333
  vertex -1 0.555556 -0.333333
  vertex -1 0.555556 -0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 0.777778 -0.333333
  vertex -0.777778 0.777778 -0.111111
  vertex -0.777778 0.555556 -0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 0.555556 -0.111111
  vertex -0.777778 0.555556 -0.333333
  vertex -0.777778 0.777778 -0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.777778 0.555556 -0.111111
  vertex -0.777778 0.777778 -0.111111
  vertex -1 0.777778 -0.111111
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -1 0.777778 -0.111111
  vertex -1 0.555556 -0.111111
  vertex -0.777778 0.555556 -0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.555556 0.333333
  vertex -1 0.777778 0.333333
  vertex -1 0.777778 0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.777778 0.111111
  vertex -1 0.555556 0.111111
  vertex -1 0.555556 0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 0.777778 0.111111
  vertex -0.777778 0.777778 0.333333
  vertex -0.777778 0.555556 0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 0.555556 0.333333
  vertex -0.777778 0.555556 0.111111
  vertex -0.777778 0.777778 0.111111
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -1 0.777778 0.111111
  vertex -0.777778 0.777778 0.111111
  vertex -0.777778 0.555556 0.111111
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.777778 0.555556 0.111111
  vertex -1 0.555556 0.111111
  vertex -1 0.777778 0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.777778 -0.111111
  vertex -1 1 -0.111111
  vertex -1 1 -0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 1 -0.333333
  vertex -1 0.777778 -0.333333
  vertex -1 0.777778 -0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -1 1 -0.111111
  vertex -0.777778 1 -0.111111
  vertex -0.777778 1 -0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.777778 1 -0.333333
  vertex -1 1 -0.333333
  vertex -1 1 -0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.777778 0.111111
  vertex -1 1 0.111111
  vertex -1 1 -0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 1 -0.111111
  vertex -1 0.777778 -0.111111
  vertex -1 0.777778 0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 1 -0.111111
  vertex -0.777778 1 0.111111
  vertex -0.777778 0.777778 0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 0.777778 0.111111
  vertex -0.777778 0.777778 -0.111111
  vertex -0.777778 1 -0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.777778 0.777778 -0.111111
  vertex -0.777778 0.777778 0.111111
  vertex -1 0.777778 0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -1 0.777778 0.111111
  vertex -1 0.777778 -0.111111
  vertex -0.777778 0.777778 -0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -1 1 0.111111
  vertex -0.777778 1 0.111111
  vertex -0.777778 1 -0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.777778 1 -0.111111
  vertex -1 1 -0.111111
  vertex -1 1 0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.777778 0.333333
  vertex -1 1 0.333333
  vertex -1 1 0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 1 0.111111
  vertex -1 0.777778 0.111111
  vertex -1 0.777778 0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -1 1 0.333333
  vertex -0.777778 1 0.333333
  vertex -0.777778 1 0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.777778 1 0.111111
  vertex -1 1 0.111111
  vertex -1 1 0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.555556 0.333333 -0.333333
  vertex -0.555556 0.333333 -0.111111
  vertex -0.777778 0.333333 -0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.777778 0.333333 -0.111111
  vertex -0.777778 0.333333 -0.333333
  vertex -0.555556 0.333333 -0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.777778 0.555556 -0.111111
  vertex -0.555556 0.555556 -0.111111
  vertex -0.555556 0.555556 -0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.555556 0.555556 -0.333333
  vertex -0.777778 0.555556 -0.333333
  vertex -0.777778 0.555556 -0.111111
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.555556 0.333333 -0.111111
  vertex -0.555556 0.555556 -0.111111
  vertex -0.777778 0.555556 -0.111111
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.777778 0.555556 -0.111111
  vertex -0.777778 0.333333 -0.111111
  vertex -0.555556 0.333333 -0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.555556 0.333333 0.111111
  vertex -0.555556 0.333333 0.333333
  vertex -0.777778 0.333333 0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.777778 0.333333 0.333333
  vertex -0.777778 0.333333 0.111111
  vertex -0.555556 0.333333 0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.777778 0.555556 0.333333
  vertex -0.555556 0.555556 0.333333
  vertex -0.555556 0.555556 0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.555556 0.555556 0.111111
  vertex -0.777778 0.555556 0.111111
  vertex -0.777778 0.555556 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.777778 0.555556 0.111111
  vertex -0.555556 0.555556 0.111111
  vertex -0.555556 0.333333 0.111111
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.555556 0.333333 0.111111
  vertex -0.777778 0.333333 0.111111
  vertex -0.777778 0.555556 0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.555556 0.777778 -0.333333
  vertex -0.555556 0.777778 -0.111111
  vertex -0.777778 0.777778 -0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.777778 0.777778 -0.111111
  vertex -0.777778 0.777778 -0.333333
  vertex -0.555556 0.777778 -0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.777778 1 -0.111111
  vertex -0.555556 1 -0.111111
  vertex -0.555556 1 -0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.555556 1 -0.333333
  vertex -0.777778 1 -0.333333
  vertex -0.777778 1 -0.111111
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.555556 0.777778 -0.111111
  vertex -0.555556 1 -0.111111
  vertex -0.777778 1 -0.111111
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.777778 1 -0.111111
  vertex -0.777778 0.777778 -0.111111
  vertex -0.555556 0.777778 -0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.555556 0.777778 0.111111
  vertex -0.555556 0.777778 0.333333
  vertex -0.777778 0.777778 0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.777778 0.777778 0.333333
  vertex -0.777778 0.777778 0.111111
  vertex -0.555556 0.777778 0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.777778 1 0.333333
  vertex -0.555556 1 0.333333
  vertex -0.555556 1 0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.555556 1 0.111111
  vertex -0.777778 1 0.111111
  vertex -0.777778 1 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.777778 1 0.111111
  vertex -0.555556 1 0.111111
  vertex -0.555556 0.777778 0.111111
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.555556 0.777778 0.111111
  vertex -0.777778 0.777778 0.111111
  vertex -0.777778 1 0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 0.555556 -0.333333
  vertex -0.333333 0.555556 -0.111111
  vertex -0.333333 0.333333 -0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 0.333333 -0.111111
  vertex -0.333333 0.333333 -0.333333
  vertex -0.333333 0.555556 -0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.333333 0.333333 -0.333333
  vertex -0.333333 0.333333 -0.111111
  vertex -0.555556 0.333333 -0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.555556 0.333333 -0.111111
  vertex -0.555556 0.333333 -0.333333
  vertex -0.333333 0.333333 -0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 0.333333 0.111111
  vertex -0.555556 0.555556 0.111111
  vertex -0.555556 0.555556 -0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 0.555556 -0.111111
  vertex -0.555556 0.333333 -0.111111
  vertex -0.555556 0.333333 0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 0.555556 -0.111111
  vertex -0.333333 0.555556 0.111111
  vertex -0.333333 0.333333 0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 0.333333 0.111111
  vertex -0.333333 0.333333 -0.111111
  vertex -0.333333 0.555556 -0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.333333 0.333333 -0.111111
  vertex -0.333333 0.333333 0.111111
  vertex -0.555556 0.333333 0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.555556 0.333333 0.111111
  vertex -0.555556 0.333333 -0.111111
  vertex -0.333333 0.333333 -0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.555556 0.555556 0.111111
  vertex -0.333333 0.555556 0.111111
  vertex -0.333333 0.555556 -0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.333333 0.555556 -0.111111
  vertex -0.555556 0.555556 -0.111111
  vertex -0.555556 0.555556 0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 0.555556 0.111111
  vertex -0.333333 0.555556 0.333333
  vertex -0.333333 0.333333 0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 0.333333 0.333333
  vertex -0.333333 0.333333 0.111111
  vertex -0.333333 0.555556 0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.333333 0.333333 0.111111
  vertex -0.333333 0.333333 0.333333
  vertex -0.555556 0.333333 0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.555556 0.333333 0.333333
  vertex -0.555556 0.333333 0.111111
  vertex -0.333333 0.333333 0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 0.555556 -0.111111
  vertex -0.555556 0.777778 -0.111111
  vertex -0.555556 0.777778 -0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 0.777778 -0.333333
  vertex -0.555556 0.555556 -0.333333
  vertex -0.555556 0.555556 -0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 0.777778 -0.333333
  vertex -0.333333 0.777778 -0.111111
  vertex -0.333333 0.555556 -0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 0.555556 -0.111111
  vertex -0.333333 0.555556 -0.333333
  vertex -0.333333 0.777778 -0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.333333 0.555556 -0.111111
  vertex -0.333333 0.777778 -0.111111
  vertex -0.555556 0.777778 -0.111111
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.555556 0.777778 -0.111111
  vertex -0.555556 0.555556 -0.111111
  vertex -0.333333 0.555556 -0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 0.555556 0.333333
  vertex -0.555556 0.777778 0.333333
  vertex -0.555556 0.777778 0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 0.777778 0.111111
  vertex -0.555556 0.555556 0.111111
  vertex -0.555556 0.555556 0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 0.777778 0.111111
  vertex -0.333333 0.777778 0.333333
  vertex -0.333333 0.555556 0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 0.555556 0.333333
  vertex -0.333333 0.555556 0.111111
  vertex -0.333333 0.777778 0.111111
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.555556 0.777778 0.111111
  vertex -0.333333 0.777778 0.111111
  vertex -0.333333 0.555556 0.111111
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.333333 0.555556 0.111111
  vertex -0.555556 0.555556 0.111111
  vertex -0.555556 0.777778 0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 1 -0.333333
  vertex -0.333333 1 -0.111111
  vertex -0.333333 0.777778 -0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 0.777778 -0.111111
  vertex -0.333333 0.777778 -0.333333
  vertex -0.333333 1 -0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.555556 1 -0.111111
  vertex -0.333333 1 -0.111111
  vertex -0.333333 1 -0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.333333 1 -0.333333
  vertex -0.555556 1 -0.333333
  vertex -0.555556 1 -0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 0.777778 0.111111
  vertex -0.555556 1 0.111111
  vertex -0.555556 1 -0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 1 -0.111111
  vertex -0.555556 0.777778 -0.111111
  vertex -0.555556 0.777778 0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 1 -0.111111
  vertex -0.333333 1 0.111111
  vertex -0.333333 0.777778 0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 0.777778 0.111111
  vertex -0.333333 0.777778 -0.111111
  vertex -0.333333 1 -0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.333333 0.777778 -0.111111
  vertex -0.333333 0.777778 0.111111
  vertex -0.555556 0.777778 0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.555556 0.777778 0.111111
  vertex -0.555556 0.777778 -0.111111
  vertex -0.333333 0.777778 -0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.555556 1 0.111111
  vertex -0.333333 1 0.111111
  vertex -0.333333 1 -0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.333333 1 -0.111111
  vertex -0.555556 1 -0.111111
  vertex -0.555556 1 0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 1 0.111111
  vertex -0.333333 1 0.333333
  vertex -0.333333 0.777778 0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.333333 0.777778 0.333333
  vertex -0.333333 0.777778 0.111111
  vertex -0.333333 1 0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.555556 1 0.333333
  vertex -0.333333 1 0.333333
  vertex -0.333333 1 0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.333333 1 0.111111
  vertex -0.555556 1 0.111111
  vertex -0.555556 1 0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.333333 0.555556
  vertex -1 0.555556 0.555556
  vertex -1 0.555556 0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.555556 0.333333
  vertex -1 0.333333 0.333333
  vertex -1 0.333333 0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.333333 0.777778
  vertex -1 0.555556 0.777778
  vertex -1 0.555556 0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.555556 0.555556
  vertex -1 0.333333 0.555556
  vertex -1 0.333333 0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 0.555556 0.555556
  vertex -0.777778 0.555556 0.777778
  vertex -0.777778 0.333333 0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 0.333333 0.777778
  vertex -0.777778 0.333333 0.555556
  vertex -0.777778 0.555556 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -1 0.555556 0.777778
  vertex -0.777778 0.555556 0.777778
  vertex -0.777778 0.555556 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.777778 0.555556 0.555556
  vertex -1 0.555556 0.555556
  vertex -1 0.555556 0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.333333 1
  vertex -1 0.555556 1
  vertex -1 0.555556 0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.555556 0.777778
  vertex -1 0.333333 0.777778
  vertex -1 0.333333 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.777778 0.333333 1
  vertex -0.777778 0.555556 1
  vertex -1 0.555556 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -1 0.555556 1
  vertex -1 0.333333 1
  vertex -0.777778 0.333333 1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.555556 0.555556
  vertex -1 0.777778 0.555556
  vertex -1 0.777778 0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.777778 0.333333
  vertex -1 0.555556 0.333333
  vertex -1 0.555556 0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 0.777778 0.333333
  vertex -0.777778 0.777778 0.555556
  vertex -0.777778 0.555556 0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 0.555556 0.555556
  vertex -0.777778 0.555556 0.333333
  vertex -0.777778 0.777778 0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.777778 0.555556 0.555556
  vertex -0.777778 0.777778 0.555556
  vertex -1 0.777778 0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -1 0.777778 0.555556
  vertex -1 0.555556 0.555556
  vertex -0.777778 0.555556 0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.555556 1
  vertex -1 0.777778 1
  vertex -1 0.777778 0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.777778 0.777778
  vertex -1 0.555556 0.777778
  vertex -1 0.555556 1
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 0.777778 0.777778
  vertex -0.777778 0.777778 1
  vertex -0.777778 0.555556 1
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 0.555556 1
  vertex -0.777778 0.555556 0.777778
  vertex -0.777778 0.777778 0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -1 0.777778 0.777778
  vertex -0.777778 0.777778 0.777778
  vertex -0.777778 0.555556 0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.777778 0.555556 0.777778
  vertex -1 0.555556 0.777778
  vertex -1 0.777778 0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.777778 0.555556 1
  vertex -0.777778 0.777778 1
  vertex -1 0.777778 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -1 0.777778 1
  vertex -1 0.555556 1
  vertex -0.777778 0.555556 1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.777778 0.555556
  vertex -1 1 0.555556
  vertex -1 1 0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 1 0.333333
  vertex -1 0.777778 0.333333
  vertex -1 0.777778 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -1 1 0.555556
  vertex -0.777778 1 0.555556
  vertex -0.777778 1 0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.777778 1 0.333333
  vertex -1 1 0.333333
  vertex -1 1 0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.777778 0.777778
  vertex -1 1 0.777778
  vertex -1 1 0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 1 0.555556
  vertex -1 0.777778 0.555556
  vertex -1 0.777778 0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 1 0.555556
  vertex -0.777778 1 0.777778
  vertex -0.777778 0.777778 0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.777778 0.777778 0.777778
  vertex -0.777778 0.777778 0.555556
  vertex -0.777778 1 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.777778 0.777778 0.555556
  vertex -0.777778 0.777778 0.777778
  vertex -1 0.777778 0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -1 0.777778 0.777778
  vertex -1 0.777778 0.555556
  vertex -0.777778 0.777778 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -1 1 0.777778
  vertex -0.777778 1 0.777778
  vertex -0.777778 1 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.777778 1 0.555556
  vertex -1 1 0.555556
  vertex -1 1 0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 0.777778 1
  vertex -1 1 1
  vertex -1 1 0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -1 1 0.777778
  vertex -1 0.777778 0.777778
  vertex -1 0.777778 1
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -1 1 1
  vertex -0.777778 1 1
  vertex -0.777778 1 0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.777778 1 0.777778
  vertex -1 1 0.777778
  vertex -1 1 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.777778 0.777778 1
  vertex -0.777778 1 1
  vertex -1 1 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -1 1 1
  vertex -1 0.777778 1
  vertex -0.777778 0.777778 1
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.777778 0.555556 0.555556
  vertex -0.555556 0.555556 0.555556
  vertex -0.555556 0.555556 0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.555556 0.555556 0.333333
  vertex -0.777778 0.555556 0.333333
  vertex -0.777778 0.555556 0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.555556 0.333333 0.555556
  vertex -0.555556 0.555556 0.555556
  vertex -0.777778 0.555556 0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.777778 0.555556 0.555556
  vertex -0.777778 0.333333 0.555556
  vertex -0.555556 0.333333 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.777778 0.555556 1
  vertex -0.555556 0.555556 1
  vertex -0.555556 0.555556 0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.555556 0.555556 0.777778
  vertex -0.777778 0.555556 0.777778
  vertex -0.777778 0.555556 1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.777778 0.555556 0.777778
  vertex -0.555556 0.555556 0.777778
  vertex -0.555556 0.333333 0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.555556 0.333333 0.777778
  vertex -0.777778 0.333333 0.777778
  vertex -0.777778 0.555556 0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.555556 0.333333 1
  vertex -0.555556 0.555556 1
  vertex -0.777778 0.555556 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.777778 0.555556 1
  vertex -0.777778 0.333333 1
  vertex -0.555556 0.333333 1
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.555556 0.777778 0.333333
  vertex -0.555556 0.777778 0.555556
  vertex -0.777778 0.777778 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.777778 0.777778 0.555556
  vertex -0.777778 0.777778 0.333333
  vertex -0.555556 0.777778 0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.777778 1 0.555556
  vertex -0.555556 1 0.555556
  vertex -0.555556 1 0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.555556 1 0.333333
  vertex -0.777778 1 0.333333
  vertex -0.777778 1 0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.555556 0.777778 0.555556
  vertex -0.555556 1 0.555556
  vertex -0.777778 1 0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.777778 1 0.555556
  vertex -0.777778 0.777778 0.555556
  vertex -0.555556 0.777778 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.555556 0.777778 0.777778
  vertex -0.555556 0.777778 1
  vertex -0.777778 0.777778 1
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.777778 0.777778 1
  vertex -0.777778 0.777778 0.777778
  vertex -0.555556 0.777778 0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.777778 1 1
  vertex -0.555556 1 1
  vertex -0.555556 1 0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.555556 1 0.777778
  vertex -0.777778 1 0.777778
  vertex -0.777778 1 1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.777778 1 0.777778
  vertex -0.555556 1 0.777778
  vertex -0.555556 0.777778 0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.555556 0.777778 0.777778
  vertex -0.777778 0.777778 0.777778
  vertex -0.777778 1 0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.555556 0.777778 1
  vertex -0.555556 1 1
  vertex -0.777778 1 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.777778 1 1
  vertex -0.777778 0.777778 1
  vertex -0.555556 0.777778 1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 0.333333 0.777778
  vertex -0.555556 0.555556 0.777778
  vertex -0.555556 0.555556 0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 0.555556 0.555556
  vertex -0.555556 0.333333 0.555556
  vertex -0.555556 0.333333 0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.555556 0.555556 0.777778
  vertex -0.333333 0.555556 0.777778
  vertex -0.333333 0.555556 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.333333 0.555556 0.555556
  vertex -0.555556 0.555556 0.555556
  vertex -0.555556 0.555556 0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.333333 0.333333 1
  vertex -0.333333 0.555556 1
  vertex -0.555556 0.555556 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.555556 0.555556 1
  vertex -0.555556 0.333333 1
  vertex -0.333333 0.333333 1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 0.555556 0.555556
  vertex -0.555556 0.777778 0.555556
  vertex -0.555556 0.777778 0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 0.777778 0.333333
  vertex -0.555556 0.555556 0.333333
  vertex -0.555556 0.555556 0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.333333 0.555556 0.555556
  vertex -0.333333 0.777778 0.555556
  vertex -0.555556 0.777778 0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.555556 0.777778 0.555556
  vertex -0.555556 0.555556 0.555556
  vertex -0.333333 0.555556 0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 0.555556 1
  vertex -0.555556 0.777778 1
  vertex -0.555556 0.777778 0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 0.777778 0.777778
  vertex -0.555556 0.555556 0.777778
  vertex -0.555556 0.555556 1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.555556 0.777778 0.777778
  vertex -0.333333 0.777778 0.777778
  vertex -0.333333 0.555556 0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.333333 0.555556 0.777778
  vertex -0.555556 0.555556 0.777778
  vertex -0.555556 0.777778 0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.333333 0.555556 1
  vertex -0.333333 0.777778 1
  vertex -0.555556 0.777778 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.555556 0.777778 1
  vertex -0.555556 0.555556 1
  vertex -0.333333 0.555556 1
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.555556 1 0.555556
  vertex -0.333333 1 0.555556
  vertex -0.333333 1 0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.333333 1 0.333333
  vertex -0.555556 1 0.333333
  vertex -0.555556 1 0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 0.777778 0.777778
  vertex -0.555556 1 0.777778
  vertex -0.555556 1 0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex -0.555556 1 0.555556
  vertex -0.555556 0.777778 0.555556
  vertex -0.555556 0.777778 0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.333333 0.777778 0.555556
  vertex -0.333333 0.777778 0.777778
  vertex -0.555556 0.777778 0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.555556 0.777778 0.777778
  vertex -0.555556 0.777778 0.555556
  vertex -0.333333 0.777778 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.555556 1 0.777778
  vertex -0.333333 1 0.777778
  vertex -0.333333 1 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.333333 1 0.555556
  vertex -0.555556 1 0.555556
  vertex -0.555556 1 0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.555556 1 1
  vertex -0.333333 1 1
  vertex -0.333333 1 0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.333333 1 0.777778
  vertex -0.555556 1 0.777778
  vertex -0.555556 1 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.333333 0.777778 1
  vertex -0.333333 1 1
  vertex -0.555556 1 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.555556 1 1
  vertex -0.555556 0.777778 1
  vertex -0.333333 0.777778 1
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.111111 -1 -1
  vertex -0.111111 -1 -0.777778
  vertex -0.333333 -1 -0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.333333 -1 -0.777778
  vertex -0.333333 -1 -1
  vertex -0.111111 -1 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.333333 -0.777778 -1
  vertex -0.111111 -0.777778 -1
  vertex -0.111111 -1 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.111111 -1 -1
  vertex -0.333333 -1 -1
  vertex -0.333333 -0.777778 -1
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.111111 -0.777778 -0.777778
  vertex -0.111111 -0.777778 -0.555556
  vertex -0.111111 -1 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.111111 -1 -0.555556
  vertex -0.111111 -1 -0.777778
  vertex -0.111111 -0.777778 -0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.111111 -1 -0.777778
  vertex -0.111111 -1 -0.555556
  vertex -0.333333 -1 -0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.333333 -1 -0.555556
  vertex -0.333333 -1 -0.777778
  vertex -0.111111 -1 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.333333 -0.777778 -0.555556
  vertex -0.111111 -0.777778 -0.555556
  vertex -0.111111 -0.777778 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.111111 -0.777778 -0.777778
  vertex -0.333333 -0.777778 -0.777778
  vertex -0.333333 -0.777778 -0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.111111 -1 -0.555556
  vertex -0.111111 -1 -0.333333
  vertex -0.333333 -1 -0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.333333 -1 -0.333333
  vertex -0.333333 -1 -0.555556
  vertex -0.111111 -1 -0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.111111 -1 -0.333333
  vertex -0.111111 -0.777778 -0.333333
  vertex -0.333333 -0.777778 -0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.333333 -0.777778 -0.333333
  vertex -0.333333 -1 -0.333333
  vertex -0.111111 -1 -0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.111111 -0.555556 -1
  vertex -0.111111 -0.555556 -0.777778
  vertex -0.111111 -0.777778 -0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.111111 -0.777778 -0.777778
  vertex -0.111111 -0.777778 -1
  vertex -0.111111 -0.555556 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.333333 -0.555556 -1
  vertex -0.111111 -0.555556 -1
  vertex -0.111111 -0.777778 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.111111 -0.777778 -1
  vertex -0.333333 -0.777778 -1
  vertex -0.333333 -0.555556 -1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.111111 -0.777778 -0.777778
  vertex -0.111111 -0.555556 -0.777778
  vertex -0.333333 -0.555556 -0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.333333 -0.555556 -0.777778
  vertex -0.333333 -0.777778 -0.777778
  vertex -0.111111 -0.777778 -0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.111111 -0.555556 -0.555556
  vertex -0.111111 -0.555556 -0.333333
  vertex -0.111111 -0.777778 -0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.111111 -0.777778 -0.333333
  vertex -0.111111 -0.777778 -0.555556
  vertex -0.111111 -0.555556 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.333333 -0.555556 -0.555556
  vertex -0.111111 -0.555556 -0.555556
  vertex -0.111111 -0.777778 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.111111 -0.777778 -0.555556
  vertex -0.333333 -0.777778 -0.555556
  vertex -0.333333 -0.555556 -0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.111111 -0.777778 -0.333333
  vertex -0.111111 -0.555556 -0.333333
  vertex -0.333333 -0.555556 -0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.333333 -0.555556 -0.333333
  vertex -0.333333 -0.777778 -0.333333
  vertex -0.111111 -0.777778 -0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.333333 -0.333333 -0.777778
  vertex -0.111111 -0.333333 -0.777778
  vertex -0.111111 -0.333333 -1
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.111111 -0.333333 -1
  vertex -0.333333 -0.333333 -1
  vertex -0.333333 -0.333333 -0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.333333 -0.333333 -1
  vertex -0.111111 -0.333333 -1
  vertex -0.111111 -0.555556 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.111111 -0.555556 -1
  vertex -0.333333 -0.555556 -1
  vertex -0.333333 -0.333333 -1
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.111111 -0.333333 -0.777778
  vertex -0.111111 -0.333333 -0.555556
  vertex -0.111111 -0.555556 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.111111 -0.555556 -0.555556
  vertex -0.111111 -0.555556 -0.777778
  vertex -0.111111 -0.333333 -0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.111111 -0.555556 -0.777778
  vertex -0.111111 -0.555556 -0.555556
  vertex -0.333333 -0.555556 -0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.333333 -0.555556 -0.555556
  vertex -0.333333 -0.555556 -0.777778
  vertex -0.111111 -0.555556 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.333333 -0.333333 -0.555556
  vertex -0.111111 -0.333333 -0.555556
  vertex -0.111111 -0.333333 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.111111 -0.333333 -0.777778
  vertex -0.333333 -0.333333 -0.777778
  vertex -0.333333 -0.333333 -0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.333333 -0.333333 -0.333333
  vertex -0.111111 -0.333333 -0.333333
  vertex -0.111111 -0.333333 -0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.111111 -0.333333 -0.555556
  vertex -0.333333 -0.333333 -0.555556
  vertex -0.333333 -0.333333 -0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.111111 -0.555556 -0.333333
  vertex -0.111111 -0.333333 -0.333333
  vertex -0.333333 -0.333333 -0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.333333 -0.333333 -0.333333
  vertex -0.333333 -0.555556 -0.333333
  vertex -0.111111 -0.555556 -0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.111111 -1 -1
  vertex 0.111111 -1 -0.777778
  vertex -0.111111 -1 -0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.111111 -1 -0.777778
  vertex -0.111111 -1 -1
  vertex 0.111111 -1 -1
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.111111 -0.777778 -0.777778
  vertex 0.111111 -0.777778 -0.777778
  vertex 0.111111 -0.777778 -1
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.111111 -0.777778 -1
  vertex -0.111111 -0.777778 -1
  vertex -0.111111 -0.777778 -0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.111111 -0.777778 -1
  vertex 0.111111 -0.777778 -1
  vertex 0.111111 -1 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.111111 -1 -1
  vertex -0.111111 -1 -1
  vertex -0.111111 -0.777778 -1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.111111 -1 -0.777778
  vertex 0.111111 -0.777778 -0.777778
  vertex -0.111111 -0.777778 -0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.111111 -0.777778 -0.777778
  vertex -0.111111 -1 -0.777778
  vertex 0.111111 -1 -0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.111111 -1 -0.555556
  vertex 0.111111 -1 -0.333333
  vertex -0.111111 -1 -0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.111111 -1 -0.333333
  vertex -0.111111 -1 -0.555556
  vertex 0.111111 -1 -0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.111111 -0.777778 -0.333333
  vertex 0.111111 -0.777778 -0.333333
  vertex 0.111111 -0.777778 -0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.111111 -0.777778 -0.555556
  vertex -0.111111 -0.777778 -0.555556
  vertex -0.111111 -0.777778 -0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.111111 -0.777778 -0.555556
  vertex 0.111111 -0.777778 -0.555556
  vertex 0.111111 -1 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.111111 -1 -0.555556
  vertex -0.111111 -1 -0.555556
  vertex -0.111111 -0.777778 -0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.111111 -1 -0.333333
  vertex 0.111111 -0.777778 -0.333333
  vertex -0.111111 -0.777778 -0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.111111 -0.777778 -0.333333
  vertex -0.111111 -1 -0.333333
  vertex 0.111111 -1 -0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.111111 -0.555556 -1
  vertex 0.111111 -0.555556 -0.777778
  vertex -0.111111 -0.555556 -0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.111111 -0.555556 -0.777778
  vertex -0.111111 -0.555556 -1
  vertex 0.111111 -0.555556 -1
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.111111 -0.333333 -0.777778
  vertex 0.111111 -0.333333 -0.777778
  vertex 0.111111 -0.333333 -1
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.111111 -0.333333 -1
  vertex -0.111111 -0.333333 -1
  vertex -0.111111 -0.333333 -0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.111111 -0.333333 -1
  vertex 0.111111 -0.333333 -1
  vertex 0.111111 -0.555556 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.111111 -0.555556 -1
  vertex -0.111111 -0.555556 -1
  vertex -0.111111 -0.333333 -1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.111111 -0.555556 -0.777778
  vertex 0.111111 -0.333333 -0.777778
  vertex -0.111111 -0.333333 -0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.111111 -0.333333 -0.777778
  vertex -0.111111 -0.555556 -0.777778
  vertex 0.111111 -0.555556 -0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.111111 -0.555556 -0.555556
  vertex 0.111111 -0.555556 -0.333333
  vertex -0.111111 -0.555556 -0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.111111 -0.555556 -0.333333
  vertex -0.111111 -0.555556 -0.555556
  vertex 0.111111 -0.555556 -0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.111111 -0.333333 -0.333333
  vertex 0.111111 -0.333333 -0.333333
  vertex 0.111111 -0.333333 -0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.111111 -0.333333 -0.555556
  vertex -0.111111 -0.333333 -0.555556
  vertex -0.111111 -0.333333 -0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.111111 -0.333333 -0.555556
  vertex 0.111111 -0.333333 -0.555556
  vertex 0.111111 -0.555556 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.111111 -0.555556 -0.555556
  vertex -0.111111 -0.555556 -0.555556
  vertex -0.111111 -0.333333 -0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.111111 -0.555556 -0.333333
  vertex 0.111111 -0.333333 -0.333333
  vertex -0.111111 -0.333333 -0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.111111 -0.333333 -0.333333
  vertex -0.111111 -0.555556 -0.333333
  vertex 0.111111 -0.555556 -0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.333333 -1 -1
  vertex 0.333333 -1 -0.777778
  vertex 0.111111 -1 -0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.111111 -1 -0.777778
  vertex 0.111111 -1 -1
  vertex 0.333333 -1 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.111111 -0.777778 -1
  vertex 0.333333 -0.777778 -1
  vertex 0.333333 -1 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.333333 -1 -1
  vertex 0.111111 -1 -1
  vertex 0.111111 -0.777778 -1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.111111 -1 -0.555556
  vertex 0.111111 -0.777778 -0.555556
  vertex 0.111111 -0.777778 -0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.111111 -0.777778 -0.777778
  vertex 0.111111 -1 -0.777778
  vertex 0.111111 -1 -0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.333333 -1 -0.777778
  vertex 0.333333 -1 -0.555556
  vertex 0.111111 -1 -0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.111111 -1 -0.555556
  vertex 0.111111 -1 -0.777778
  vertex 0.333333 -1 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.111111 -0.777778 -0.555556
  vertex 0.333333 -0.777778 -0.555556
  vertex 0.333333 -0.777778 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.333333 -0.777778 -0.777778
  vertex 0.111111 -0.777778 -0.777778
  vertex 0.111111 -0.777778 -0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.333333 -1 -0.555556
  vertex 0.333333 -1 -0.333333
  vertex 0.111111 -1 -0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.111111 -1 -0.333333
  vertex 0.111111 -1 -0.555556
  vertex 0.333333 -1 -0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.333333 -1 -0.333333
  vertex 0.333333 -0.777778 -0.333333
  vertex 0.111111 -0.777778 -0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.111111 -0.777778 -0.333333
  vertex 0.111111 -1 -0.333333
  vertex 0.333333 -1 -0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.111111 -0.777778 -0.777778
  vertex 0.111111 -0.555556 -0.777778
  vertex 0.111111 -0.555556 -1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.111111 -0.555556 -1
  vertex 0.111111 -0.777778 -1
  vertex 0.111111 -0.777778 -0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.111111 -0.555556 -1
  vertex 0.333333 -0.555556 -1
  vertex 0.333333 -0.777778 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.333333 -0.777778 -1
  vertex 0.111111 -0.777778 -1
  vertex 0.111111 -0.555556 -1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.333333 -0.777778 -0.777778
  vertex 0.333333 -0.555556 -0.777778
  vertex 0.111111 -0.555556 -0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.111111 -0.555556 -0.777778
  vertex 0.111111 -0.777778 -0.777778
  vertex 0.333333 -0.777778 -0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.111111 -0.777778 -0.333333
  vertex 0.111111 -0.555556 -0.333333
  vertex 0.111111 -0.555556 -0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.111111 -0.555556 -0.555556
  vertex 0.111111 -0.777778 -0.555556
  vertex 0.111111 -0.777778 -0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.111111 -0.555556 -0.555556
  vertex 0.333333 -0.555556 -0.555556
  vertex 0.333333 -0.777778 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.333333 -0.777778 -0.555556
  vertex 0.111111 -0.777778 -0.555556
  vertex 0.111111 -0.555556 -0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.333333 -0.777778 -0.333333
  vertex 0.333333 -0.555556 -0.333333
  vertex 0.111111 -0.555556 -0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.111111 -0.555556 -0.333333
  vertex 0.111111 -0.777778 -0.333333
  vertex 0.333333 -0.777778 -0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.111111 -0.333333 -0.777778
  vertex 0.333333 -0.333333 -0.777778
  vertex 0.333333 -0.333333 -1
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.333333 -0.333333 -1
  vertex 0.111111 -0.333333 -1
  vertex 0.111111 -0.333333 -0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.111111 -0.333333 -1
  vertex 0.333333 -0.333333 -1
  vertex 0.333333 -0.555556 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.333333 -0.555556 -1
  vertex 0.111111 -0.555556 -1
  vertex 0.111111 -0.333333 -1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.111111 -0.555556 -0.555556
  vertex 0.111111 -0.333333 -0.555556
  vertex 0.111111 -0.333333 -0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.111111 -0.333333 -0.777778
  vertex 0.111111 -0.555556 -0.777778
  vertex 0.111111 -0.555556 -0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.333333 -0.555556 -0.777778
  vertex 0.333333 -0.555556 -0.555556
  vertex 0.111111 -0.555556 -0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.111111 -0.555556 -0.555556
  vertex 0.111111 -0.555556 -0.777778
  vertex 0.333333 -0.555556 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.111111 -0.333333 -0.555556
  vertex 0.333333 -0.333333 -0.555556
  vertex 0.333333 -0.333333 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.333333 -0.333333 -0.777778
  vertex 0.111111 -0.333333 -0.777778
  vertex 0.111111 -0.333333 -0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.111111 -0.333333 -0.333333
  vertex 0.333333 -0.333333 -0.333333
  vertex 0.333333 -0.333333 -0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.333333 -0.333333 -0.555556
  vertex 0.111111 -0.333333 -0.555556
  vertex 0.111111 -0.333333 -0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.333333 -0.555556 -0.333333
  vertex 0.333333 -0.333333 -0.333333
  vertex 0.111111 -0.333333 -0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.111111 -0.333333 -0.333333
  vertex 0.111111 -0.555556 -0.333333
  vertex 0.333333 -0.555556 -0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.111111 -1 0.333333
  vertex -0.111111 -1 0.555556
  vertex -0.333333 -1 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.333333 -1 0.555556
  vertex -0.333333 -1 0.333333
  vertex -0.111111 -1 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.333333 -0.777778 0.333333
  vertex -0.111111 -0.777778 0.333333
  vertex -0.111111 -1 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.111111 -1 0.333333
  vertex -0.333333 -1 0.333333
  vertex -0.333333 -0.777778 0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.111111 -0.777778 0.555556
  vertex -0.111111 -0.777778 0.777778
  vertex -0.111111 -1 0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.111111 -1 0.777778
  vertex -0.111111 -1 0.555556
  vertex -0.111111 -0.777778 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.111111 -1 0.555556
  vertex -0.111111 -1 0.777778
  vertex -0.333333 -1 0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.333333 -1 0.777778
  vertex -0.333333 -1 0.555556
  vertex -0.111111 -1 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.333333 -0.777778 0.777778
  vertex -0.111111 -0.777778 0.777778
  vertex -0.111111 -0.777778 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.111111 -0.777778 0.555556
  vertex -0.333333 -0.777778 0.555556
  vertex -0.333333 -0.777778 0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.111111 -1 0.777778
  vertex -0.111111 -1 1
  vertex -0.333333 -1 1
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.333333 -1 1
  vertex -0.333333 -1 0.777778
  vertex -0.111111 -1 0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.111111 -1 1
  vertex -0.111111 -0.777778 1
  vertex -0.333333 -0.777778 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.333333 -0.777778 1
  vertex -0.333333 -1 1
  vertex -0.111111 -1 1
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.111111 -0.555556 0.333333
  vertex -0.111111 -0.555556 0.555556
  vertex -0.111111 -0.777778 0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.111111 -0.777778 0.555556
  vertex -0.111111 -0.777778 0.333333
  vertex -0.111111 -0.555556 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.333333 -0.555556 0.333333
  vertex -0.111111 -0.555556 0.333333
  vertex -0.111111 -0.777778 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.111111 -0.777778 0.333333
  vertex -0.333333 -0.777778 0.333333
  vertex -0.333333 -0.555556 0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.111111 -0.777778 0.555556
  vertex -0.111111 -0.555556 0.555556
  vertex -0.333333 -0.555556 0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.333333 -0.555556 0.555556
  vertex -0.333333 -0.777778 0.555556
  vertex -0.111111 -0.777778 0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.111111 -0.555556 0.777778
  vertex -0.111111 -0.555556 1
  vertex -0.111111 -0.777778 1
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.111111 -0.777778 1
  vertex -0.111111 -0.777778 0.777778
  vertex -0.111111 -0.555556 0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.333333 -0.555556 0.777778
  vertex -0.111111 -0.555556 0.777778
  vertex -0.111111 -0.777778 0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.111111 -0.777778 0.777778
  vertex -0.333333 -0.777778 0.777778
  vertex -0.333333 -0.555556 0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.111111 -0.777778 1
  vertex -0.111111 -0.555556 1
  vertex -0.333333 -0.555556 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.333333 -0.555556 1
  vertex -0.333333 -0.777778 1
  vertex -0.111111 -0.777778 1
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.333333 -0.333333 0.555556
  vertex -0.111111 -0.333333 0.555556
  vertex -0.111111 -0.333333 0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.111111 -0.333333 0.333333
  vertex -0.333333 -0.333333 0.333333
  vertex -0.333333 -0.333333 0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.333333 -0.333333 0.333333
  vertex -0.111111 -0.333333 0.333333
  vertex -0.111111 -0.555556 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.111111 -0.555556 0.333333
  vertex -0.333333 -0.555556 0.333333
  vertex -0.333333 -0.333333 0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.111111 -0.333333 0.555556
  vertex -0.111111 -0.333333 0.777778
  vertex -0.111111 -0.555556 0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.111111 -0.555556 0.777778
  vertex -0.111111 -0.555556 0.555556
  vertex -0.111111 -0.333333 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.111111 -0.555556 0.555556
  vertex -0.111111 -0.555556 0.777778
  vertex -0.333333 -0.555556 0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.333333 -0.555556 0.777778
  vertex -0.333333 -0.555556 0.555556
  vertex -0.111111 -0.555556 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.333333 -0.333333 0.777778
  vertex -0.111111 -0.333333 0.777778
  vertex -0.111111 -0.333333 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.111111 -0.333333 0.555556
  vertex -0.333333 -0.333333 0.555556
  vertex -0.333333 -0.333333 0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.333333 -0.333333 1
  vertex -0.111111 -0.333333 1
  vertex -0.111111 -0.333333 0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.111111 -0.333333 0.777778
  vertex -0.333333 -0.333333 0.777778
  vertex -0.333333 -0.333333 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.111111 -0.555556 1
  vertex -0.111111 -0.333333 1
  vertex -0.333333 -0.333333 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.333333 -0.333333 1
  vertex -0.333333 -0.555556 1
  vertex -0.111111 -0.555556 1
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.111111 -1 0.333333
  vertex 0.111111 -1 0.555556
  vertex -0.111111 -1 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.111111 -1 0.555556
  vertex -0.111111 -1 0.333333
  vertex 0.111111 -1 0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.111111 -0.777778 0.555556
  vertex 0.111111 -0.777778 0.555556
  vertex 0.111111 -0.777778 0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.111111 -0.777778 0.333333
  vertex -0.111111 -0.777778 0.333333
  vertex -0.111111 -0.777778 0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.111111 -0.777778 0.333333
  vertex 0.111111 -0.777778 0.333333
  vertex 0.111111 -1 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.111111 -1 0.333333
  vertex -0.111111 -1 0.333333
  vertex -0.111111 -0.777778 0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.111111 -1 0.555556
  vertex 0.111111 -0.777778 0.555556
  vertex -0.111111 -0.777778 0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.111111 -0.777778 0.555556
  vertex -0.111111 -1 0.555556
  vertex 0.111111 -1 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.111111 -1 0.777778
  vertex 0.111111 -1 1
  vertex -0.111111 -1 1
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.111111 -1 1
  vertex -0.111111 -1 0.777778
  vertex 0.111111 -1 0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.111111 -0.777778 1
  vertex 0.111111 -0.777778 1
  vertex 0.111111 -0.777778 0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.111111 -0.777778 0.777778
  vertex -0.111111 -0.777778 0.777778
  vertex -0.111111 -0.777778 1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.111111 -0.777778 0.777778
  vertex 0.111111 -0.777778 0.777778
  vertex 0.111111 -1 0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.111111 -1 0.777778
  vertex -0.111111 -1 0.777778
  vertex -0.111111 -0.777778 0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.111111 -1 1
  vertex 0.111111 -0.777778 1
  vertex -0.111111 -0.777778 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.111111 -0.777778 1
  vertex -0.111111 -1 1
  vertex 0.111111 -1 1
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.111111 -0.555556 0.333333
  vertex 0.111111 -0.555556 0.555556
  vertex -0.111111 -0.555556 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.111111 -0.555556 0.555556
  vertex -0.111111 -0.555556 0.333333
  vertex 0.111111 -0.555556 0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.111111 -0.333333 0.555556
  vertex 0.111111 -0.333333 0.555556
  vertex 0.111111 -0.333333 0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.111111 -0.333333 0.333333
  vertex -0.111111 -0.333333 0.333333
  vertex -0.111111 -0.333333 0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.111111 -0.333333 0.333333
  vertex 0.111111 -0.333333 0.333333
  vertex 0.111111 -0.555556 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.111111 -0.555556 0.333333
  vertex -0.111111 -0.555556 0.333333
  vertex -0.111111 -0.333333 0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.111111 -0.555556 0.555556
  vertex 0.111111 -0.333333 0.555556
  vertex -0.111111 -0.333333 0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.111111 -0.333333 0.555556
  vertex -0.111111 -0.555556 0.555556
  vertex 0.111111 -0.555556 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.111111 -0.555556 0.777778
  vertex 0.111111 -0.555556 1
  vertex -0.111111 -0.555556 1
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.111111 -0.555556 1
  vertex -0.111111 -0.555556 0.777778
  vertex 0.111111 -0.555556 0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.111111 -0.333333 1
  vertex 0.111111 -0.333333 1
  vertex 0.111111 -0.333333 0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.111111 -0.333333 0.777778
  vertex -0.111111 -0.333333 0.777778
  vertex -0.111111 -0.333333 1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.111111 -0.333333 0.777778
  vertex 0.111111 -0.333333 0.777778
  vertex 0.111111 -0.555556 0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.111111 -0.555556 0.777778
  vertex -0.111111 -0.555556 0.777778
  vertex -0.111111 -0.333333 0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.111111 -0.555556 1
  vertex 0.111111 -0.333333 1
  vertex -0.111111 -0.333333 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.111111 -0.333333 1
  vertex -0.111111 -0.555556 1
  vertex 0.111111 -0.555556 1
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.333333 -1 0.333333
  vertex 0.333333 -1 0.555556
  vertex 0.111111 -1 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.111111 -1 0.555556
  vertex 0.111111 -1 0.333333
  vertex 0.333333 -1 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.111111 -0.777778 0.333333
  vertex 0.333333 -0.777778 0.333333
  vertex 0.333333 -1 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.333333 -1 0.333333
  vertex 0.111111 -1 0.333333
  vertex 0.111111 -0.777778 0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.111111 -1 0.777778
  vertex 0.111111 -0.777778 0.777778
  vertex 0.111111 -0.777778 0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.111111 -0.777778 0.555556
  vertex 0.111111 -1 0.555556
  vertex 0.111111 -1 0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.333333 -1 0.555556
  vertex 0.333333 -1 0.777778
  vertex 0.111111 -1 0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.111111 -1 0.777778
  vertex 0.111111 -1 0.555556
  vertex 0.333333 -1 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.111111 -0.777778 0.777778
  vertex 0.333333 -0.777778 0.777778
  vertex 0.333333 -0.777778 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.333333 -0.777778 0.555556
  vertex 0.111111 -0.777778 0.555556
  vertex 0.111111 -0.777778 0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.333333 -1 0.777778
  vertex 0.333333 -1 1
  vertex 0.111111 -1 1
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.111111 -1 1
  vertex 0.111111 -1 0.777778
  vertex 0.333333 -1 0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.333333 -1 1
  vertex 0.333333 -0.777778 1
  vertex 0.111111 -0.777778 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.111111 -0.777778 1
  vertex 0.111111 -1 1
  vertex 0.333333 -1 1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.111111 -0.777778 0.555556
  vertex 0.111111 -0.555556 0.555556
  vertex 0.111111 -0.555556 0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.111111 -0.555556 0.333333
  vertex 0.111111 -0.777778 0.333333
  vertex 0.111111 -0.777778 0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.111111 -0.555556 0.333333
  vertex 0.333333 -0.555556 0.333333
  vertex 0.333333 -0.777778 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.333333 -0.777778 0.333333
  vertex 0.111111 -0.777778 0.333333
  vertex 0.111111 -0.555556 0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.333333 -0.777778 0.555556
  vertex 0.333333 -0.555556 0.555556
  vertex 0.111111 -0.555556 0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.111111 -0.555556 0.555556
  vertex 0.111111 -0.777778 0.555556
  vertex 0.333333 -0.777778 0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.111111 -0.777778 1
  vertex 0.111111 -0.555556 1
  vertex 0.111111 -0.555556 0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.111111 -0.555556 0.777778
  vertex 0.111111 -0.777778 0.777778
  vertex 0.111111 -0.777778 1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.111111 -0.555556 0.777778
  vertex 0.333333 -0.555556 0.777778
  vertex 0.333333 -0.777778 0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.333333 -0.777778 0.777778
  vertex 0.111111 -0.777778 0.777778
  vertex 0.111111 -0.555556 0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.333333 -0.777778 1
  vertex 0.333333 -0.555556 1
  vertex 0.111111 -0.555556 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.111111 -0.555556 1
  vertex 0.111111 -0.777778 1
  vertex 0.333333 -0.777778 1
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.111111 -0.333333 0.555556
  vertex 0.333333 -0.333333 0.555556
  vertex 0.333333 -0.333333 0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.333333 -0.333333 0.333333
  vertex 0.111111 -0.333333 0.333333
  vertex 0.111111 -0.333333 0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.111111 -0.333333 0.333333
  vertex 0.333333 -0.333333 0.333333
  vertex 0.333333 -0.555556 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.333333 -0.555556 0.333333
  vertex 0.111111 -0.555556 0.333333
  vertex 0.111111 -0.333333 0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.111111 -0.555556 0.777778
  vertex 0.111111 -0.333333 0.777778
  vertex 0.111111 -0.333333 0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.111111 -0.333333 0.555556
  vertex 0.111111 -0.555556 0.555556
  vertex 0.111111 -0.555556 0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.333333 -0.555556 0.555556
  vertex 0.333333 -0.555556 0.777778
  vertex 0.111111 -0.555556 0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.111111 -0.555556 0.777778
  vertex 0.111111 -0.555556 0.555556
  vertex 0.333333 -0.555556 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.111111 -0.333333 0.777778
  vertex 0.333333 -0.333333 0.777778
  vertex 0.333333 -0.333333 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.333333 -0.333333 0.555556
  vertex 0.111111 -0.333333 0.555556
  vertex 0.111111 -0.333333 0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.111111 -0.333333 1
  vertex 0.333333 -0.333333 1
  vertex 0.333333 -0.333333 0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.333333 -0.333333 0.777778
  vertex 0.111111 -0.333333 0.777778
  vertex 0.111111 -0.333333 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.333333 -0.555556 1
  vertex 0.333333 -0.333333 1
  vertex 0.111111 -0.333333 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.111111 -0.333333 1
  vertex 0.111111 -0.555556 1
  vertex 0.333333 -0.555556 1
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.111111 0.333333 -1
  vertex -0.111111 0.333333 -0.777778
  vertex -0.333333 0.333333 -0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.333333 0.333333 -0.777778
  vertex -0.333333 0.333333 -1
  vertex -0.111111 0.333333 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.333333 0.555556 -1
  vertex -0.111111 0.555556 -1
  vertex -0.111111 0.333333 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.111111 0.333333 -1
  vertex -0.333333 0.333333 -1
  vertex -0.333333 0.555556 -1
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.111111 0.555556 -0.777778
  vertex -0.111111 0.555556 -0.555556
  vertex -0.111111 0.333333 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.111111 0.333333 -0.555556
  vertex -0.111111 0.333333 -0.777778
  vertex -0.111111 0.555556 -0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.111111 0.333333 -0.777778
  vertex -0.111111 0.333333 -0.555556
  vertex -0.333333 0.333333 -0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.333333 0.333333 -0.555556
  vertex -0.333333 0.333333 -0.777778
  vertex -0.111111 0.333333 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.333333 0.555556 -0.555556
  vertex -0.111111 0.555556 -0.555556
  vertex -0.111111 0.555556 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.111111 0.555556 -0.777778
  vertex -0.333333 0.555556 -0.777778
  vertex -0.333333 0.555556 -0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.111111 0.333333 -0.555556
  vertex -0.111111 0.333333 -0.333333
  vertex -0.333333 0.333333 -0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.333333 0.333333 -0.333333
  vertex -0.333333 0.333333 -0.555556
  vertex -0.111111 0.333333 -0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.111111 0.333333 -0.333333
  vertex -0.111111 0.555556 -0.333333
  vertex -0.333333 0.555556 -0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.333333 0.555556 -0.333333
  vertex -0.333333 0.333333 -0.333333
  vertex -0.111111 0.333333 -0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.111111 0.777778 -1
  vertex -0.111111 0.777778 -0.777778
  vertex -0.111111 0.555556 -0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.111111 0.555556 -0.777778
  vertex -0.111111 0.555556 -1
  vertex -0.111111 0.777778 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.333333 0.777778 -1
  vertex -0.111111 0.777778 -1
  vertex -0.111111 0.555556 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.111111 0.555556 -1
  vertex -0.333333 0.555556 -1
  vertex -0.333333 0.777778 -1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.111111 0.555556 -0.777778
  vertex -0.111111 0.777778 -0.777778
  vertex -0.333333 0.777778 -0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.333333 0.777778 -0.777778
  vertex -0.333333 0.555556 -0.777778
  vertex -0.111111 0.555556 -0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.111111 0.777778 -0.555556
  vertex -0.111111 0.777778 -0.333333
  vertex -0.111111 0.555556 -0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.111111 0.555556 -0.333333
  vertex -0.111111 0.555556 -0.555556
  vertex -0.111111 0.777778 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.333333 0.777778 -0.555556
  vertex -0.111111 0.777778 -0.555556
  vertex -0.111111 0.555556 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.111111 0.555556 -0.555556
  vertex -0.333333 0.555556 -0.555556
  vertex -0.333333 0.777778 -0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.111111 0.555556 -0.333333
  vertex -0.111111 0.777778 -0.333333
  vertex -0.333333 0.777778 -0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.333333 0.777778 -0.333333
  vertex -0.333333 0.555556 -0.333333
  vertex -0.111111 0.555556 -0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.333333 1 -0.777778
  vertex -0.111111 1 -0.777778
  vertex -0.111111 1 -1
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.111111 1 -1
  vertex -0.333333 1 -1
  vertex -0.333333 1 -0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.333333 1 -1
  vertex -0.111111 1 -1
  vertex -0.111111 0.777778 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.111111 0.777778 -1
  vertex -0.333333 0.777778 -1
  vertex -0.333333 1 -1
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.111111 1 -0.777778
  vertex -0.111111 1 -0.555556
  vertex -0.111111 0.777778 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.111111 0.777778 -0.555556
  vertex -0.111111 0.777778 -0.777778
  vertex -0.111111 1 -0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.111111 0.777778 -0.777778
  vertex -0.111111 0.777778 -0.555556
  vertex -0.333333 0.777778 -0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.333333 0.777778 -0.555556
  vertex -0.333333 0.777778 -0.777778
  vertex -0.111111 0.777778 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.333333 1 -0.555556
  vertex -0.111111 1 -0.555556
  vertex -0.111111 1 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.111111 1 -0.777778
  vertex -0.333333 1 -0.777778
  vertex -0.333333 1 -0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.333333 1 -0.333333
  vertex -0.111111 1 -0.333333
  vertex -0.111111 1 -0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.111111 1 -0.555556
  vertex -0.333333 1 -0.555556
  vertex -0.333333 1 -0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.111111 0.777778 -0.333333
  vertex -0.111111 1 -0.333333
  vertex -0.333333 1 -0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.333333 1 -0.333333
  vertex -0.333333 0.777778 -0.333333
  vertex -0.111111 0.777778 -0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.111111 0.333333 -1
  vertex 0.111111 0.333333 -0.777778
  vertex -0.111111 0.333333 -0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.111111 0.333333 -0.777778
  vertex -0.111111 0.333333 -1
  vertex 0.111111 0.333333 -1
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.111111 0.555556 -0.777778
  vertex 0.111111 0.555556 -0.777778
  vertex 0.111111 0.555556 -1
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.111111 0.555556 -1
  vertex -0.111111 0.555556 -1
  vertex -0.111111 0.555556 -0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.111111 0.555556 -1
  vertex 0.111111 0.555556 -1
  vertex 0.111111 0.333333 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.111111 0.333333 -1
  vertex -0.111111 0.333333 -1
  vertex -0.111111 0.555556 -1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.111111 0.333333 -0.777778
  vertex 0.111111 0.555556 -0.777778
  vertex -0.111111 0.555556 -0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.111111 0.555556 -0.777778
  vertex -0.111111 0.333333 -0.777778
  vertex 0.111111 0.333333 -0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.111111 0.333333 -0.555556
  vertex 0.111111 0.333333 -0.333333
  vertex -0.111111 0.333333 -0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.111111 0.333333 -0.333333
  vertex -0.111111 0.333333 -0.555556
  vertex 0.111111 0.333333 -0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.111111 0.555556 -0.333333
  vertex 0.111111 0.555556 -0.333333
  vertex 0.111111 0.555556 -0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.111111 0.555556 -0.555556
  vertex -0.111111 0.555556 -0.555556
  vertex -0.111111 0.555556 -0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.111111 0.555556 -0.555556
  vertex 0.111111 0.555556 -0.555556
  vertex 0.111111 0.333333 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.111111 0.333333 -0.555556
  vertex -0.111111 0.333333 -0.555556
  vertex -0.111111 0.555556 -0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.111111 0.333333 -0.333333
  vertex 0.111111 0.555556 -0.333333
  vertex -0.111111 0.555556 -0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.111111 0.555556 -0.333333
  vertex -0.111111 0.333333 -0.333333
  vertex 0.111111 0.333333 -0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.111111 0.777778 -1
  vertex 0.111111 0.777778 -0.777778
  vertex -0.111111 0.777778 -0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.111111 0.777778 -0.777778
  vertex -0.111111 0.777778 -1
  vertex 0.111111 0.777778 -1
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.111111 1 -0.777778
  vertex 0.111111 1 -0.777778
  vertex 0.111111 1 -1
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.111111 1 -1
  vertex -0.111111 1 -1
  vertex -0.111111 1 -0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.111111 1 -1
  vertex 0.111111 1 -1
  vertex 0.111111 0.777778 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.111111 0.777778 -1
  vertex -0.111111 0.777778 -1
  vertex -0.111111 1 -1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.111111 0.777778 -0.777778
  vertex 0.111111 1 -0.777778
  vertex -0.111111 1 -0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.111111 1 -0.777778
  vertex -0.111111 0.777778 -0.777778
  vertex 0.111111 0.777778 -0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.111111 0.777778 -0.555556
  vertex 0.111111 0.777778 -0.333333
  vertex -0.111111 0.777778 -0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.111111 0.777778 -0.333333
  vertex -0.111111 0.777778 -0.555556
  vertex 0.111111 0.777778 -0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.111111 1 -0.333333
  vertex 0.111111 1 -0.333333
  vertex 0.111111 1 -0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.111111 1 -0.555556
  vertex -0.111111 1 -0.555556
  vertex -0.111111 1 -0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.111111 1 -0.555556
  vertex 0.111111 1 -0.555556
  vertex 0.111111 0.777778 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.111111 0.777778 -0.555556
  vertex -0.111111 0.777778 -0.555556
  vertex -0.111111 1 -0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.111111 0.777778 -0.333333
  vertex 0.111111 1 -0.333333
  vertex -0.111111 1 -0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.111111 1 -0.333333
  vertex -0.111111 0.777778 -0.333333
  vertex 0.111111 0.777778 -0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.333333 0.333333 -1
  vertex 0.333333 0.333333 -0.777778
  vertex 0.111111 0.333333 -0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.111111 0.333333 -0.777778
  vertex 0.111111 0.333333 -1
  vertex 0.333333 0.333333 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.111111 0.555556 -1
  vertex 0.333333 0.555556 -1
  vertex 0.333333 0.333333 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.333333 0.333333 -1
  vertex 0.111111 0.333333 -1
  vertex 0.111111 0.555556 -1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.111111 0.333333 -0.555556
  vertex 0.111111 0.555556 -0.555556
  vertex 0.111111 0.555556 -0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.111111 0.555556 -0.777778
  vertex 0.111111 0.333333 -0.777778
  vertex 0.111111 0.333333 -0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.333333 0.333333 -0.777778
  vertex 0.333333 0.333333 -0.555556
  vertex 0.111111 0.333333 -0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.111111 0.333333 -0.555556
  vertex 0.111111 0.333333 -0.777778
  vertex 0.333333 0.333333 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.111111 0.555556 -0.555556
  vertex 0.333333 0.555556 -0.555556
  vertex 0.333333 0.555556 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.333333 0.555556 -0.777778
  vertex 0.111111 0.555556 -0.777778
  vertex 0.111111 0.555556 -0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.333333 0.333333 -0.555556
  vertex 0.333333 0.333333 -0.333333
  vertex 0.111111 0.333333 -0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.111111 0.333333 -0.333333
  vertex 0.111111 0.333333 -0.555556
  vertex 0.333333 0.333333 -0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.333333 0.333333 -0.333333
  vertex 0.333333 0.555556 -0.333333
  vertex 0.111111 0.555556 -0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.111111 0.555556 -0.333333
  vertex 0.111111 0.333333 -0.333333
  vertex 0.333333 0.333333 -0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.111111 0.555556 -0.777778
  vertex 0.111111 0.777778 -0.777778
  vertex 0.111111 0.777778 -1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.111111 0.777778 -1
  vertex 0.111111 0.555556 -1
  vertex 0.111111 0.555556 -0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.111111 0.777778 -1
  vertex 0.333333 0.777778 -1
  vertex 0.333333 0.555556 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.333333 0.555556 -1
  vertex 0.111111 0.555556 -1
  vertex 0.111111 0.777778 -1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.333333 0.555556 -0.777778
  vertex 0.333333 0.777778 -0.777778
  vertex 0.111111 0.777778 -0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.111111 0.777778 -0.777778
  vertex 0.111111 0.555556 -0.777778
  vertex 0.333333 0.555556 -0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.111111 0.555556 -0.333333
  vertex 0.111111 0.777778 -0.333333
  vertex 0.111111 0.777778 -0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.111111 0.777778 -0.555556
  vertex 0.111111 0.555556 -0.555556
  vertex 0.111111 0.555556 -0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.111111 0.777778 -0.555556
  vertex 0.333333 0.777778 -0.555556
  vertex 0.333333 0.555556 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.333333 0.555556 -0.555556
  vertex 0.111111 0.555556 -0.555556
  vertex 0.111111 0.777778 -0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.333333 0.555556 -0.333333
  vertex 0.333333 0.777778 -0.333333
  vertex 0.111111 0.777778 -0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.111111 0.777778 -0.333333
  vertex 0.111111 0.555556 -0.333333
  vertex 0.333333 0.555556 -0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.111111 1 -0.777778
  vertex 0.333333 1 -0.777778
  vertex 0.333333 1 -1
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.333333 1 -1
  vertex 0.111111 1 -1
  vertex 0.111111 1 -0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.111111 1 -1
  vertex 0.333333 1 -1
  vertex 0.333333 0.777778 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.333333 0.777778 -1
  vertex 0.111111 0.777778 -1
  vertex 0.111111 1 -1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.111111 0.777778 -0.555556
  vertex 0.111111 1 -0.555556
  vertex 0.111111 1 -0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.111111 1 -0.777778
  vertex 0.111111 0.777778 -0.777778
  vertex 0.111111 0.777778 -0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.333333 0.777778 -0.777778
  vertex 0.333333 0.777778 -0.555556
  vertex 0.111111 0.777778 -0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.111111 0.777778 -0.555556
  vertex 0.111111 0.777778 -0.777778
  vertex 0.333333 0.777778 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.111111 1 -0.555556
  vertex 0.333333 1 -0.555556
  vertex 0.333333 1 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.333333 1 -0.777778
  vertex 0.111111 1 -0.777778
  vertex 0.111111 1 -0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.111111 1 -0.333333
  vertex 0.333333 1 -0.333333
  vertex 0.333333 1 -0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.333333 1 -0.555556
  vertex 0.111111 1 -0.555556
  vertex 0.111111 1 -0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.333333 0.777778 -0.333333
  vertex 0.333333 1 -0.333333
  vertex 0.111111 1 -0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.111111 1 -0.333333
  vertex 0.111111 0.777778 -0.333333
  vertex 0.333333 0.777778 -0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.111111 0.333333 0.333333
  vertex -0.111111 0.333333 0.555556
  vertex -0.333333 0.333333 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.333333 0.333333 0.555556
  vertex -0.333333 0.333333 0.333333
  vertex -0.111111 0.333333 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.333333 0.555556 0.333333
  vertex -0.111111 0.555556 0.333333
  vertex -0.111111 0.333333 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.111111 0.333333 0.333333
  vertex -0.333333 0.333333 0.333333
  vertex -0.333333 0.555556 0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.111111 0.555556 0.555556
  vertex -0.111111 0.555556 0.777778
  vertex -0.111111 0.333333 0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.111111 0.333333 0.777778
  vertex -0.111111 0.333333 0.555556
  vertex -0.111111 0.555556 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.111111 0.333333 0.555556
  vertex -0.111111 0.333333 0.777778
  vertex -0.333333 0.333333 0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.333333 0.333333 0.777778
  vertex -0.333333 0.333333 0.555556
  vertex -0.111111 0.333333 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.333333 0.555556 0.777778
  vertex -0.111111 0.555556 0.777778
  vertex -0.111111 0.555556 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.111111 0.555556 0.555556
  vertex -0.333333 0.555556 0.555556
  vertex -0.333333 0.555556 0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.111111 0.333333 0.777778
  vertex -0.111111 0.333333 1
  vertex -0.333333 0.333333 1
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.333333 0.333333 1
  vertex -0.333333 0.333333 0.777778
  vertex -0.111111 0.333333 0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.111111 0.333333 1
  vertex -0.111111 0.555556 1
  vertex -0.333333 0.555556 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.333333 0.555556 1
  vertex -0.333333 0.333333 1
  vertex -0.111111 0.333333 1
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.111111 0.777778 0.333333
  vertex -0.111111 0.777778 0.555556
  vertex -0.111111 0.555556 0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.111111 0.555556 0.555556
  vertex -0.111111 0.555556 0.333333
  vertex -0.111111 0.777778 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.333333 0.777778 0.333333
  vertex -0.111111 0.777778 0.333333
  vertex -0.111111 0.555556 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.111111 0.555556 0.333333
  vertex -0.333333 0.555556 0.333333
  vertex -0.333333 0.777778 0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.111111 0.555556 0.555556
  vertex -0.111111 0.777778 0.555556
  vertex -0.333333 0.777778 0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.333333 0.777778 0.555556
  vertex -0.333333 0.555556 0.555556
  vertex -0.111111 0.555556 0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.111111 0.777778 0.777778
  vertex -0.111111 0.777778 1
  vertex -0.111111 0.555556 1
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.111111 0.555556 1
  vertex -0.111111 0.555556 0.777778
  vertex -0.111111 0.777778 0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.333333 0.777778 0.777778
  vertex -0.111111 0.777778 0.777778
  vertex -0.111111 0.555556 0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.111111 0.555556 0.777778
  vertex -0.333333 0.555556 0.777778
  vertex -0.333333 0.777778 0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.111111 0.555556 1
  vertex -0.111111 0.777778 1
  vertex -0.333333 0.777778 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.333333 0.777778 1
  vertex -0.333333 0.555556 1
  vertex -0.111111 0.555556 1
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.333333 1 0.555556
  vertex -0.111111 1 0.555556
  vertex -0.111111 1 0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.111111 1 0.333333
  vertex -0.333333 1 0.333333
  vertex -0.333333 1 0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.333333 1 0.333333
  vertex -0.111111 1 0.333333
  vertex -0.111111 0.777778 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.111111 0.777778 0.333333
  vertex -0.333333 0.777778 0.333333
  vertex -0.333333 1 0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.111111 1 0.555556
  vertex -0.111111 1 0.777778
  vertex -0.111111 0.777778 0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex -0.111111 0.777778 0.777778
  vertex -0.111111 0.777778 0.555556
  vertex -0.111111 1 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.111111 0.777778 0.555556
  vertex -0.111111 0.777778 0.777778
  vertex -0.333333 0.777778 0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.333333 0.777778 0.777778
  vertex -0.333333 0.777778 0.555556
  vertex -0.111111 0.777778 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.333333 1 0.777778
  vertex -0.111111 1 0.777778
  vertex -0.111111 1 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.111111 1 0.555556
  vertex -0.333333 1 0.555556
  vertex -0.333333 1 0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.333333 1 1
  vertex -0.111111 1 1
  vertex -0.111111 1 0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.111111 1 0.777778
  vertex -0.333333 1 0.777778
  vertex -0.333333 1 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.111111 0.777778 1
  vertex -0.111111 1 1
  vertex -0.333333 1 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.333333 1 1
  vertex -0.333333 0.777778 1
  vertex -0.111111 0.777778 1
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.111111 0.333333 0.333333
  vertex 0.111111 0.333333 0.555556
  vertex -0.111111 0.333333 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.111111 0.333333 0.555556
  vertex -0.111111 0.333333 0.333333
  vertex 0.111111 0.333333 0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.111111 0.555556 0.555556
  vertex 0.111111 0.555556 0.555556
  vertex 0.111111 0.555556 0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.111111 0.555556 0.333333
  vertex -0.111111 0.555556 0.333333
  vertex -0.111111 0.555556 0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.111111 0.555556 0.333333
  vertex 0.111111 0.555556 0.333333
  vertex 0.111111 0.333333 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.111111 0.333333 0.333333
  vertex -0.111111 0.333333 0.333333
  vertex -0.111111 0.555556 0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.111111 0.333333 0.555556
  vertex 0.111111 0.555556 0.555556
  vertex -0.111111 0.555556 0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.111111 0.555556 0.555556
  vertex -0.111111 0.333333 0.555556
  vertex 0.111111 0.333333 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.111111 0.333333 0.777778
  vertex 0.111111 0.333333 1
  vertex -0.111111 0.333333 1
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.111111 0.333333 1
  vertex -0.111111 0.333333 0.777778
  vertex 0.111111 0.333333 0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.111111 0.555556 1
  vertex 0.111111 0.555556 1
  vertex 0.111111 0.555556 0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.111111 0.555556 0.777778
  vertex -0.111111 0.555556 0.777778
  vertex -0.111111 0.555556 1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.111111 0.555556 0.777778
  vertex 0.111111 0.555556 0.777778
  vertex 0.111111 0.333333 0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.111111 0.333333 0.777778
  vertex -0.111111 0.333333 0.777778
  vertex -0.111111 0.555556 0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.111111 0.333333 1
  vertex 0.111111 0.555556 1
  vertex -0.111111 0.555556 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.111111 0.555556 1
  vertex -0.111111 0.333333 1
  vertex 0.111111 0.333333 1
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.111111 0.777778 0.333333
  vertex 0.111111 0.777778 0.555556
  vertex -0.111111 0.777778 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.111111 0.777778 0.555556
  vertex -0.111111 0.777778 0.333333
  vertex 0.111111 0.777778 0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.111111 1 0.555556
  vertex 0.111111 1 0.555556
  vertex 0.111111 1 0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.111111 1 0.333333
  vertex -0.111111 1 0.333333
  vertex -0.111111 1 0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.111111 1 0.333333
  vertex 0.111111 1 0.333333
  vertex 0.111111 0.777778 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.111111 0.777778 0.333333
  vertex -0.111111 0.777778 0.333333
  vertex -0.111111 1 0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.111111 0.777778 0.555556
  vertex 0.111111 1 0.555556
  vertex -0.111111 1 0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.111111 1 0.555556
  vertex -0.111111 0.777778 0.555556
  vertex 0.111111 0.777778 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.111111 0.777778 0.777778
  vertex 0.111111 0.777778 1
  vertex -0.111111 0.777778 1
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex -0.111111 0.777778 1
  vertex -0.111111 0.777778 0.777778
  vertex 0.111111 0.777778 0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex -0.111111 1 1
  vertex 0.111111 1 1
  vertex 0.111111 1 0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.111111 1 0.777778
  vertex -0.111111 1 0.777778
  vertex -0.111111 1 1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex -0.111111 1 0.777778
  vertex 0.111111 1 0.777778
  vertex 0.111111 0.777778 0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.111111 0.777778 0.777778
  vertex -0.111111 0.777778 0.777778
  vertex -0.111111 1 0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.111111 0.777778 1
  vertex 0.111111 1 1
  vertex -0.111111 1 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex -0.111111 1 1
  vertex -0.111111 0.777778 1
  vertex 0.111111 0.777778 1
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.333333 0.333333 0.333333
  vertex 0.333333 0.333333 0.555556
  vertex 0.111111 0.333333 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.111111 0.333333 0.555556
  vertex 0.111111 0.333333 0.333333
  vertex 0.333333 0.333333 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.111111 0.555556 0.333333
  vertex 0.333333 0.555556 0.333333
  vertex 0.333333 0.333333 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.333333 0.333333 0.333333
  vertex 0.111111 0.333333 0.333333
  vertex 0.111111 0.555556 0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.111111 0.333333 0.777778
  vertex 0.111111 0.555556 0.777778
  vertex 0.111111 0.555556 0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.111111 0.555556 0.555556
  vertex 0.111111 0.333333 0.555556
  vertex 0.111111 0.333333 0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.333333 0.333333 0.555556
  vertex 0.333333 0.333333 0.777778
  vertex 0.111111 0.333333 0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.111111 0.333333 0.777778
  vertex 0.111111 0.333333 0.555556
  vertex 0.333333 0.333333 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.111111 0.555556 0.777778
  vertex 0.333333 0.555556 0.777778
  vertex 0.333333 0.555556 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.333333 0.555556 0.555556
  vertex 0.111111 0.555556 0.555556
  vertex 0.111111 0.555556 0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.333333 0.333333 0.777778
  vertex 0.333333 0.333333 1
  vertex 0.111111 0.333333 1
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.111111 0.333333 1
  vertex 0.111111 0.333333 0.777778
  vertex 0.333333 0.333333 0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.333333 0.333333 1
  vertex 0.333333 0.555556 1
  vertex 0.111111 0.555556 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.111111 0.555556 1
  vertex 0.111111 0.333333 1
  vertex 0.333333 0.333333 1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.111111 0.555556 0.555556
  vertex 0.111111 0.777778 0.555556
  vertex 0.111111 0.777778 0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.111111 0.777778 0.333333
  vertex 0.111111 0.555556 0.333333
  vertex 0.111111 0.555556 0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.111111 0.777778 0.333333
  vertex 0.333333 0.777778 0.333333
  vertex 0.333333 0.555556 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.333333 0.555556 0.333333
  vertex 0.111111 0.555556 0.333333
  vertex 0.111111 0.777778 0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.333333 0.555556 0.555556
  vertex 0.333333 0.777778 0.555556
  vertex 0.111111 0.777778 0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.111111 0.777778 0.555556
  vertex 0.111111 0.555556 0.555556
  vertex 0.333333 0.555556 0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.111111 0.555556 1
  vertex 0.111111 0.777778 1
  vertex 0.111111 0.777778 0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.111111 0.777778 0.777778
  vertex 0.111111 0.555556 0.777778
  vertex 0.111111 0.555556 1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.111111 0.777778 0.777778
  vertex 0.333333 0.777778 0.777778
  vertex 0.333333 0.555556 0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.333333 0.555556 0.777778
  vertex 0.111111 0.555556 0.777778
  vertex 0.111111 0.777778 0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.333333 0.555556 1
  vertex 0.333333 0.777778 1
  vertex 0.111111 0.777778 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.111111 0.777778 1
  vertex 0.111111 0.555556 1
  vertex 0.333333 0.555556 1
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.111111 1 0.555556
  vertex 0.333333 1 0.555556
  vertex 0.333333 1 0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.333333 1 0.333333
  vertex 0.111111 1 0.333333
  vertex 0.111111 1 0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.111111 1 0.333333
  vertex 0.333333 1 0.333333
  vertex 0.333333 0.777778 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.333333 0.777778 0.333333
  vertex 0.111111 0.777778 0.333333
  vertex 0.111111 1 0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.111111 0.777778 0.777778
  vertex 0.111111 1 0.777778
  vertex 0.111111 1 0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.111111 1 0.555556
  vertex 0.111111 0.777778 0.555556
  vertex 0.111111 0.777778 0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.333333 0.777778 0.555556
  vertex 0.333333 0.777778 0.777778
  vertex 0.111111 0.777778 0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.111111 0.777778 0.777778
  vertex 0.111111 0.777778 0.555556
  vertex 0.333333 0.777778 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.111111 1 0.777778
  vertex 0.333333 1 0.777778
  vertex 0.333333 1 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.333333 1 0.555556
  vertex 0.111111 1 0.555556
  vertex 0.111111 1 0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.111111 1 1
  vertex 0.333333 1 1
  vertex 0.333333 1 0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.333333 1 0.777778
  vertex 0.111111 1 0.777778
  vertex 0.111111 1 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.333333 0.777778 1
  vertex 0.333333 1 1
  vertex 0.111111 1 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.111111 1 1
  vertex 0.111111 0.777778 1
  vertex 0.333333 0.777778 1
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.555556 -1 -1
  vertex 0.555556 -1 -0.777778
  vertex 0.333333 -1 -0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.333333 -1 -0.777778
  vertex 0.333333 -1 -1
  vertex 0.555556 -1 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.333333 -0.777778 -1
  vertex 0.555556 -0.777778 -1
  vertex 0.555556 -1 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.555556 -1 -1
  vertex 0.333333 -1 -1
  vertex 0.333333 -0.777778 -1
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 -0.777778 -0.777778
  vertex 0.555556 -0.777778 -0.555556
  vertex 0.555556 -1 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 -1 -0.555556
  vertex 0.555556 -1 -0.777778
  vertex 0.555556 -0.777778 -0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.555556 -1 -0.777778
  vertex 0.555556 -1 -0.555556
  vertex 0.333333 -1 -0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.333333 -1 -0.555556
  vertex 0.333333 -1 -0.777778
  vertex 0.555556 -1 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.333333 -0.777778 -0.555556
  vertex 0.555556 -0.777778 -0.555556
  vertex 0.555556 -0.777778 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.555556 -0.777778 -0.777778
  vertex 0.333333 -0.777778 -0.777778
  vertex 0.333333 -0.777778 -0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.555556 -1 -0.555556
  vertex 0.555556 -1 -0.333333
  vertex 0.333333 -1 -0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.333333 -1 -0.333333
  vertex 0.333333 -1 -0.555556
  vertex 0.555556 -1 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 -0.555556 -1
  vertex 0.555556 -0.555556 -0.777778
  vertex 0.555556 -0.777778 -0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 -0.777778 -0.777778
  vertex 0.555556 -0.777778 -1
  vertex 0.555556 -0.555556 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.333333 -0.555556 -1
  vertex 0.555556 -0.555556 -1
  vertex 0.555556 -0.777778 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.555556 -0.777778 -1
  vertex 0.333333 -0.777778 -1
  vertex 0.333333 -0.555556 -1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.555556 -0.777778 -0.777778
  vertex 0.555556 -0.555556 -0.777778
  vertex 0.333333 -0.555556 -0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.333333 -0.555556 -0.777778
  vertex 0.333333 -0.777778 -0.777778
  vertex 0.555556 -0.777778 -0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 -0.555556 -0.555556
  vertex 0.555556 -0.555556 -0.333333
  vertex 0.555556 -0.777778 -0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 -0.777778 -0.333333
  vertex 0.555556 -0.777778 -0.555556
  vertex 0.555556 -0.555556 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.333333 -0.555556 -0.555556
  vertex 0.555556 -0.555556 -0.555556
  vertex 0.555556 -0.777778 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.555556 -0.777778 -0.555556
  vertex 0.333333 -0.777778 -0.555556
  vertex 0.333333 -0.555556 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.333333 -0.333333 -1
  vertex 0.555556 -0.333333 -1
  vertex 0.555556 -0.555556 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.555556 -0.555556 -1
  vertex 0.333333 -0.555556 -1
  vertex 0.333333 -0.333333 -1
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 -0.333333 -0.777778
  vertex 0.555556 -0.333333 -0.555556
  vertex 0.555556 -0.555556 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 -0.555556 -0.555556
  vertex 0.555556 -0.555556 -0.777778
  vertex 0.555556 -0.333333 -0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.555556 -0.555556 -0.777778
  vertex 0.555556 -0.555556 -0.555556
  vertex 0.333333 -0.555556 -0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.333333 -0.555556 -0.555556
  vertex 0.333333 -0.555556 -0.777778
  vertex 0.555556 -0.555556 -0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.777778 -1 -1
  vertex 0.777778 -1 -0.777778
  vertex 0.555556 -1 -0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.555556 -1 -0.777778
  vertex 0.555556 -1 -1
  vertex 0.777778 -1 -1
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.555556 -0.777778 -0.777778
  vertex 0.777778 -0.777778 -0.777778
  vertex 0.777778 -0.777778 -1
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.777778 -0.777778 -1
  vertex 0.555556 -0.777778 -1
  vertex 0.555556 -0.777778 -0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.555556 -0.777778 -1
  vertex 0.777778 -0.777778 -1
  vertex 0.777778 -1 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.777778 -1 -1
  vertex 0.555556 -1 -1
  vertex 0.555556 -0.777778 -1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.777778 -1 -0.777778
  vertex 0.777778 -0.777778 -0.777778
  vertex 0.555556 -0.777778 -0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.555556 -0.777778 -0.777778
  vertex 0.555556 -1 -0.777778
  vertex 0.777778 -1 -0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.777778 -1 -0.555556
  vertex 0.777778 -1 -0.333333
  vertex 0.555556 -1 -0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.555556 -1 -0.333333
  vertex 0.555556 -1 -0.555556
  vertex 0.777778 -1 -0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.555556 -0.777778 -0.333333
  vertex 0.777778 -0.777778 -0.333333
  vertex 0.777778 -0.777778 -0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.777778 -0.777778 -0.555556
  vertex 0.555556 -0.777778 -0.555556
  vertex 0.555556 -0.777778 -0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.555556 -0.777778 -0.555556
  vertex 0.777778 -0.777778 -0.555556
  vertex 0.777778 -1 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.777778 -1 -0.555556
  vertex 0.555556 -1 -0.555556
  vertex 0.555556 -0.777778 -0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.777778 -0.555556 -1
  vertex 0.777778 -0.555556 -0.777778
  vertex 0.555556 -0.555556 -0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.555556 -0.555556 -0.777778
  vertex 0.555556 -0.555556 -1
  vertex 0.777778 -0.555556 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.555556 -0.333333 -1
  vertex 0.777778 -0.333333 -1
  vertex 0.777778 -0.555556 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.777778 -0.555556 -1
  vertex 0.555556 -0.555556 -1
  vertex 0.555556 -0.333333 -1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.777778 -0.555556 -0.777778
  vertex 0.777778 -0.333333 -0.777778
  vertex 0.555556 -0.333333 -0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.555556 -0.333333 -0.777778
  vertex 0.555556 -0.555556 -0.777778
  vertex 0.777778 -0.555556 -0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.777778 -0.555556 -0.555556
  vertex 0.777778 -0.555556 -0.333333
  vertex 0.555556 -0.555556 -0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.555556 -0.555556 -0.333333
  vertex 0.555556 -0.555556 -0.555556
  vertex 0.777778 -0.555556 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.555556 -0.333333 -0.555556
  vertex 0.777778 -0.333333 -0.555556
  vertex 0.777778 -0.555556 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.777778 -0.555556 -0.555556
  vertex 0.555556 -0.555556 -0.555556
  vertex 0.555556 -0.333333 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.777778 -1
  vertex 1 -0.777778 -0.777778
  vertex 1 -1 -0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -1 -0.777778
  vertex 1 -1 -1
  vertex 1 -0.777778 -1
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 1 -1 -1
  vertex 1 -1 -0.777778
  vertex 0.777778 -1 -0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.777778 -1 -0.777778
  vertex 0.777778 -1 -1
  vertex 1 -1 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.777778 -0.777778 -1
  vertex 1 -0.777778 -1
  vertex 1 -1 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 1 -1 -1
  vertex 0.777778 -1 -1
  vertex 0.777778 -0.777778 -1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 -1 -0.555556
  vertex 0.777778 -0.777778 -0.555556
  vertex 0.777778 -0.777778 -0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 -0.777778 -0.777778
  vertex 0.777778 -1 -0.777778
  vertex 0.777778 -1 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.777778 -0.777778
  vertex 1 -0.777778 -0.555556
  vertex 1 -1 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -1 -0.555556
  vertex 1 -1 -0.777778
  vertex 1 -0.777778 -0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 1 -1 -0.777778
  vertex 1 -1 -0.555556
  vertex 0.777778 -1 -0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.777778 -1 -0.555556
  vertex 0.777778 -1 -0.777778
  vertex 1 -1 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.777778 -0.777778 -0.555556
  vertex 1 -0.777778 -0.555556
  vertex 1 -0.777778 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 1 -0.777778 -0.777778
  vertex 0.777778 -0.777778 -0.777778
  vertex 0.777778 -0.777778 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.777778 -0.555556
  vertex 1 -0.777778 -0.333333
  vertex 1 -1 -0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -1 -0.333333
  vertex 1 -1 -0.555556
  vertex 1 -0.777778 -0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 1 -1 -0.555556
  vertex 1 -1 -0.333333
  vertex 0.777778 -1 -0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.777778 -1 -0.333333
  vertex 0.777778 -1 -0.555556
  vertex 1 -1 -0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 -0.777778 -0.777778
  vertex 0.777778 -0.555556 -0.777778
  vertex 0.777778 -0.555556 -1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 -0.555556 -1
  vertex 0.777778 -0.777778 -1
  vertex 0.777778 -0.777778 -0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.555556 -1
  vertex 1 -0.555556 -0.777778
  vertex 1 -0.777778 -0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.777778 -0.777778
  vertex 1 -0.777778 -1
  vertex 1 -0.555556 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.777778 -0.555556 -1
  vertex 1 -0.555556 -1
  vertex 1 -0.777778 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 1 -0.777778 -1
  vertex 0.777778 -0.777778 -1
  vertex 0.777778 -0.555556 -1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 1 -0.777778 -0.777778
  vertex 1 -0.555556 -0.777778
  vertex 0.777778 -0.555556 -0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.777778 -0.555556 -0.777778
  vertex 0.777778 -0.777778 -0.777778
  vertex 1 -0.777778 -0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 -0.777778 -0.333333
  vertex 0.777778 -0.555556 -0.333333
  vertex 0.777778 -0.555556 -0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 -0.555556 -0.555556
  vertex 0.777778 -0.777778 -0.555556
  vertex 0.777778 -0.777778 -0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.555556 -0.555556
  vertex 1 -0.555556 -0.333333
  vertex 1 -0.777778 -0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.777778 -0.333333
  vertex 1 -0.777778 -0.555556
  vertex 1 -0.555556 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.777778 -0.555556 -0.555556
  vertex 1 -0.555556 -0.555556
  vertex 1 -0.777778 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 1 -0.777778 -0.555556
  vertex 0.777778 -0.777778 -0.555556
  vertex 0.777778 -0.555556 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.333333 -1
  vertex 1 -0.333333 -0.777778
  vertex 1 -0.555556 -0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.555556 -0.777778
  vertex 1 -0.555556 -1
  vertex 1 -0.333333 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.777778 -0.333333 -1
  vertex 1 -0.333333 -1
  vertex 1 -0.555556 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 1 -0.555556 -1
  vertex 0.777778 -0.555556 -1
  vertex 0.777778 -0.333333 -1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 -0.555556 -0.555556
  vertex 0.777778 -0.333333 -0.555556
  vertex 0.777778 -0.333333 -0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 -0.333333 -0.777778
  vertex 0.777778 -0.555556 -0.777778
  vertex 0.777778 -0.555556 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.333333 -0.777778
  vertex 1 -0.333333 -0.555556
  vertex 1 -0.555556 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.555556 -0.555556
  vertex 1 -0.555556 -0.777778
  vertex 1 -0.333333 -0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 1 -0.555556 -0.777778
  vertex 1 -0.555556 -0.555556
  vertex 0.777778 -0.555556 -0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.777778 -0.555556 -0.555556
  vertex 0.777778 -0.555556 -0.777778
  vertex 1 -0.555556 -0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.333333 -0.555556
  vertex 1 -0.333333 -0.333333
  vertex 1 -0.555556 -0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.555556 -0.333333
  vertex 1 -0.555556 -0.555556
  vertex 1 -0.333333 -0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 -1 -0.111111
  vertex 0.333333 -0.777778 -0.111111
  vertex 0.333333 -0.777778 -0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 -0.777778 -0.333333
  vertex 0.333333 -1 -0.333333
  vertex 0.333333 -1 -0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.555556 -1 -0.333333
  vertex 0.555556 -1 -0.111111
  vertex 0.333333 -1 -0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.333333 -1 -0.111111
  vertex 0.333333 -1 -0.333333
  vertex 0.555556 -1 -0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 -1 0.111111
  vertex 0.333333 -0.777778 0.111111
  vertex 0.333333 -0.777778 -0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 -0.777778 -0.111111
  vertex 0.333333 -1 -0.111111
  vertex 0.333333 -1 0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 -0.777778 -0.111111
  vertex 0.555556 -0.777778 0.111111
  vertex 0.555556 -1 0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 -1 0.111111
  vertex 0.555556 -1 -0.111111
  vertex 0.555556 -0.777778 -0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.555556 -1 -0.111111
  vertex 0.555556 -1 0.111111
  vertex 0.333333 -1 0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.333333 -1 0.111111
  vertex 0.333333 -1 -0.111111
  vertex 0.555556 -1 -0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.333333 -0.777778 0.111111
  vertex 0.555556 -0.777778 0.111111
  vertex 0.555556 -0.777778 -0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.555556 -0.777778 -0.111111
  vertex 0.333333 -0.777778 -0.111111
  vertex 0.333333 -0.777778 0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 -1 0.333333
  vertex 0.333333 -0.777778 0.333333
  vertex 0.333333 -0.777778 0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 -0.777778 0.111111
  vertex 0.333333 -1 0.111111
  vertex 0.333333 -1 0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.555556 -1 0.111111
  vertex 0.555556 -1 0.333333
  vertex 0.333333 -1 0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.333333 -1 0.333333
  vertex 0.333333 -1 0.111111
  vertex 0.555556 -1 0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 -0.777778 -0.111111
  vertex 0.333333 -0.555556 -0.111111
  vertex 0.333333 -0.555556 -0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 -0.555556 -0.333333
  vertex 0.333333 -0.777778 -0.333333
  vertex 0.333333 -0.777778 -0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 -0.555556 -0.333333
  vertex 0.555556 -0.555556 -0.111111
  vertex 0.555556 -0.777778 -0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 -0.777778 -0.111111
  vertex 0.555556 -0.777778 -0.333333
  vertex 0.555556 -0.555556 -0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.555556 -0.777778 -0.111111
  vertex 0.555556 -0.555556 -0.111111
  vertex 0.333333 -0.555556 -0.111111
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.333333 -0.555556 -0.111111
  vertex 0.333333 -0.777778 -0.111111
  vertex 0.555556 -0.777778 -0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 -0.777778 0.333333
  vertex 0.333333 -0.555556 0.333333
  vertex 0.333333 -0.555556 0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 -0.555556 0.111111
  vertex 0.333333 -0.777778 0.111111
  vertex 0.333333 -0.777778 0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 -0.555556 0.111111
  vertex 0.555556 -0.555556 0.333333
  vertex 0.555556 -0.777778 0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 -0.777778 0.333333
  vertex 0.555556 -0.777778 0.111111
  vertex 0.555556 -0.555556 0.111111
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.333333 -0.555556 0.111111
  vertex 0.555556 -0.555556 0.111111
  vertex 0.555556 -0.777778 0.111111
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.555556 -0.777778 0.111111
  vertex 0.333333 -0.777778 0.111111
  vertex 0.333333 -0.555556 0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 -0.555556 -0.111111
  vertex 0.333333 -0.333333 -0.111111
  vertex 0.333333 -0.333333 -0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 -0.333333 -0.333333
  vertex 0.333333 -0.555556 -0.333333
  vertex 0.333333 -0.555556 -0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.333333 -0.333333 -0.111111
  vertex 0.555556 -0.333333 -0.111111
  vertex 0.555556 -0.333333 -0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.555556 -0.333333 -0.333333
  vertex 0.333333 -0.333333 -0.333333
  vertex 0.333333 -0.333333 -0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 -0.555556 0.111111
  vertex 0.333333 -0.333333 0.111111
  vertex 0.333333 -0.333333 -0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 -0.333333 -0.111111
  vertex 0.333333 -0.555556 -0.111111
  vertex 0.333333 -0.555556 0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 -0.333333 -0.111111
  vertex 0.555556 -0.333333 0.111111
  vertex 0.555556 -0.555556 0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 -0.555556 0.111111
  vertex 0.555556 -0.555556 -0.111111
  vertex 0.555556 -0.333333 -0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.555556 -0.555556 -0.111111
  vertex 0.555556 -0.555556 0.111111
  vertex 0.333333 -0.555556 0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.333333 -0.555556 0.111111
  vertex 0.333333 -0.555556 -0.111111
  vertex 0.555556 -0.555556 -0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.333333 -0.333333 0.111111
  vertex 0.555556 -0.333333 0.111111
  vertex 0.555556 -0.333333 -0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.555556 -0.333333 -0.111111
  vertex 0.333333 -0.333333 -0.111111
  vertex 0.333333 -0.333333 0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 -0.555556 0.333333
  vertex 0.333333 -0.333333 0.333333
  vertex 0.333333 -0.333333 0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 -0.333333 0.111111
  vertex 0.333333 -0.555556 0.111111
  vertex 0.333333 -0.555556 0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.333333 -0.333333 0.333333
  vertex 0.555556 -0.333333 0.333333
  vertex 0.555556 -0.333333 0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.555556 -0.333333 0.111111
  vertex 0.333333 -0.333333 0.111111
  vertex 0.333333 -0.333333 0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.777778 -1 -0.333333
  vertex 0.777778 -1 -0.111111
  vertex 0.555556 -1 -0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.555556 -1 -0.111111
  vertex 0.555556 -1 -0.333333
  vertex 0.777778 -1 -0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.555556 -0.777778 -0.111111
  vertex 0.777778 -0.777778 -0.111111
  vertex 0.777778 -0.777778 -0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.777778 -0.777778 -0.333333
  vertex 0.555556 -0.777778 -0.333333
  vertex 0.555556 -0.777778 -0.111111
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.777778 -1 -0.111111
  vertex 0.777778 -0.777778 -0.111111
  vertex 0.555556 -0.777778 -0.111111
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.555556 -0.777778 -0.111111
  vertex 0.555556 -1 -0.111111
  vertex 0.777778 -1 -0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.777778 -1 0.111111
  vertex 0.777778 -1 0.333333
  vertex 0.555556 -1 0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.555556 -1 0.333333
  vertex 0.555556 -1 0.111111
  vertex 0.777778 -1 0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.555556 -0.777778 0.333333
  vertex 0.777778 -0.777778 0.333333
  vertex 0.777778 -0.777778 0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.777778 -0.777778 0.111111
  vertex 0.555556 -0.777778 0.111111
  vertex 0.555556 -0.777778 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.555556 -0.777778 0.111111
  vertex 0.777778 -0.777778 0.111111
  vertex 0.777778 -1 0.111111
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.777778 -1 0.111111
  vertex 0.555556 -1 0.111111
  vertex 0.555556 -0.777778 0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.777778 -0.555556 -0.333333
  vertex 0.777778 -0.555556 -0.111111
  vertex 0.555556 -0.555556 -0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.555556 -0.555556 -0.111111
  vertex 0.555556 -0.555556 -0.333333
  vertex 0.777778 -0.555556 -0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.555556 -0.333333 -0.111111
  vertex 0.777778 -0.333333 -0.111111
  vertex 0.777778 -0.333333 -0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.777778 -0.333333 -0.333333
  vertex 0.555556 -0.333333 -0.333333
  vertex 0.555556 -0.333333 -0.111111
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.777778 -0.555556 -0.111111
  vertex 0.777778 -0.333333 -0.111111
  vertex 0.555556 -0.333333 -0.111111
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.555556 -0.333333 -0.111111
  vertex 0.555556 -0.555556 -0.111111
  vertex 0.777778 -0.555556 -0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.777778 -0.555556 0.111111
  vertex 0.777778 -0.555556 0.333333
  vertex 0.555556 -0.555556 0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.555556 -0.555556 0.333333
  vertex 0.555556 -0.555556 0.111111
  vertex 0.777778 -0.555556 0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.555556 -0.333333 0.333333
  vertex 0.777778 -0.333333 0.333333
  vertex 0.777778 -0.333333 0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.777778 -0.333333 0.111111
  vertex 0.555556 -0.333333 0.111111
  vertex 0.555556 -0.333333 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.555556 -0.333333 0.111111
  vertex 0.777778 -0.333333 0.111111
  vertex 0.777778 -0.555556 0.111111
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.777778 -0.555556 0.111111
  vertex 0.555556 -0.555556 0.111111
  vertex 0.555556 -0.333333 0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.777778 -0.333333
  vertex 1 -0.777778 -0.111111
  vertex 1 -1 -0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -1 -0.111111
  vertex 1 -1 -0.333333
  vertex 1 -0.777778 -0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 1 -1 -0.333333
  vertex 1 -1 -0.111111
  vertex 0.777778 -1 -0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.777778 -1 -0.111111
  vertex 0.777778 -1 -0.333333
  vertex 1 -1 -0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 -1 0.111111
  vertex 0.777778 -0.777778 0.111111
  vertex 0.777778 -0.777778 -0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 -0.777778 -0.111111
  vertex 0.777778 -1 -0.111111
  vertex 0.777778 -1 0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.777778 -0.111111
  vertex 1 -0.777778 0.111111
  vertex 1 -1 0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -1 0.111111
  vertex 1 -1 -0.111111
  vertex 1 -0.777778 -0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 1 -1 -0.111111
  vertex 1 -1 0.111111
  vertex 0.777778 -1 0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.777778 -1 0.111111
  vertex 0.777778 -1 -0.111111
  vertex 1 -1 -0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.777778 -0.777778 0.111111
  vertex 1 -0.777778 0.111111
  vertex 1 -0.777778 -0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 1 -0.777778 -0.111111
  vertex 0.777778 -0.777778 -0.111111
  vertex 0.777778 -0.777778 0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.777778 0.111111
  vertex 1 -0.777778 0.333333
  vertex 1 -1 0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -1 0.333333
  vertex 1 -1 0.111111
  vertex 1 -0.777778 0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 1 -1 0.111111
  vertex 1 -1 0.333333
  vertex 0.777778 -1 0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.777778 -1 0.333333
  vertex 0.777778 -1 0.111111
  vertex 1 -1 0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 -0.777778 -0.111111
  vertex 0.777778 -0.555556 -0.111111
  vertex 0.777778 -0.555556 -0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 -0.555556 -0.333333
  vertex 0.777778 -0.777778 -0.333333
  vertex 0.777778 -0.777778 -0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.555556 -0.333333
  vertex 1 -0.555556 -0.111111
  vertex 1 -0.777778 -0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.777778 -0.111111
  vertex 1 -0.777778 -0.333333
  vertex 1 -0.555556 -0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 1 -0.777778 -0.111111
  vertex 1 -0.555556 -0.111111
  vertex 0.777778 -0.555556 -0.111111
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.777778 -0.555556 -0.111111
  vertex 0.777778 -0.777778 -0.111111
  vertex 1 -0.777778 -0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 -0.777778 0.333333
  vertex 0.777778 -0.555556 0.333333
  vertex 0.777778 -0.555556 0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 -0.555556 0.111111
  vertex 0.777778 -0.777778 0.111111
  vertex 0.777778 -0.777778 0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.555556 0.111111
  vertex 1 -0.555556 0.333333
  vertex 1 -0.777778 0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.777778 0.333333
  vertex 1 -0.777778 0.111111
  vertex 1 -0.555556 0.111111
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.777778 -0.555556 0.111111
  vertex 1 -0.555556 0.111111
  vertex 1 -0.777778 0.111111
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 1 -0.777778 0.111111
  vertex 0.777778 -0.777778 0.111111
  vertex 0.777778 -0.555556 0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.333333 -0.333333
  vertex 1 -0.333333 -0.111111
  vertex 1 -0.555556 -0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.555556 -0.111111
  vertex 1 -0.555556 -0.333333
  vertex 1 -0.333333 -0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.777778 -0.333333 -0.111111
  vertex 1 -0.333333 -0.111111
  vertex 1 -0.333333 -0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 1 -0.333333 -0.333333
  vertex 0.777778 -0.333333 -0.333333
  vertex 0.777778 -0.333333 -0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 -0.555556 0.111111
  vertex 0.777778 -0.333333 0.111111
  vertex 0.777778 -0.333333 -0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 -0.333333 -0.111111
  vertex 0.777778 -0.555556 -0.111111
  vertex 0.777778 -0.555556 0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.333333 -0.111111
  vertex 1 -0.333333 0.111111
  vertex 1 -0.555556 0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.555556 0.111111
  vertex 1 -0.555556 -0.111111
  vertex 1 -0.333333 -0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 1 -0.555556 -0.111111
  vertex 1 -0.555556 0.111111
  vertex 0.777778 -0.555556 0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.777778 -0.555556 0.111111
  vertex 0.777778 -0.555556 -0.111111
  vertex 1 -0.555556 -0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.777778 -0.333333 0.111111
  vertex 1 -0.333333 0.111111
  vertex 1 -0.333333 -0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 1 -0.333333 -0.111111
  vertex 0.777778 -0.333333 -0.111111
  vertex 0.777778 -0.333333 0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.333333 0.111111
  vertex 1 -0.333333 0.333333
  vertex 1 -0.555556 0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.555556 0.333333
  vertex 1 -0.555556 0.111111
  vertex 1 -0.333333 0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.777778 -0.333333 0.333333
  vertex 1 -0.333333 0.333333
  vertex 1 -0.333333 0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 1 -0.333333 0.111111
  vertex 0.777778 -0.333333 0.111111
  vertex 0.777778 -0.333333 0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.555556 -1 0.333333
  vertex 0.555556 -1 0.555556
  vertex 0.333333 -1 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.333333 -1 0.555556
  vertex 0.333333 -1 0.333333
  vertex 0.555556 -1 0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 -0.777778 0.555556
  vertex 0.555556 -0.777778 0.777778
  vertex 0.555556 -1 0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 -1 0.777778
  vertex 0.555556 -1 0.555556
  vertex 0.555556 -0.777778 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.555556 -1 0.555556
  vertex 0.555556 -1 0.777778
  vertex 0.333333 -1 0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.333333 -1 0.777778
  vertex 0.333333 -1 0.555556
  vertex 0.555556 -1 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.333333 -0.777778 0.777778
  vertex 0.555556 -0.777778 0.777778
  vertex 0.555556 -0.777778 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.555556 -0.777778 0.555556
  vertex 0.333333 -0.777778 0.555556
  vertex 0.333333 -0.777778 0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.555556 -1 0.777778
  vertex 0.555556 -1 1
  vertex 0.333333 -1 1
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.333333 -1 1
  vertex 0.333333 -1 0.777778
  vertex 0.555556 -1 0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.555556 -1 1
  vertex 0.555556 -0.777778 1
  vertex 0.333333 -0.777778 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.333333 -0.777778 1
  vertex 0.333333 -1 1
  vertex 0.555556 -1 1
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 -0.555556 0.333333
  vertex 0.555556 -0.555556 0.555556
  vertex 0.555556 -0.777778 0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 -0.777778 0.555556
  vertex 0.555556 -0.777778 0.333333
  vertex 0.555556 -0.555556 0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.555556 -0.777778 0.555556
  vertex 0.555556 -0.555556 0.555556
  vertex 0.333333 -0.555556 0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.333333 -0.555556 0.555556
  vertex 0.333333 -0.777778 0.555556
  vertex 0.555556 -0.777778 0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 -0.555556 0.777778
  vertex 0.555556 -0.555556 1
  vertex 0.555556 -0.777778 1
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 -0.777778 1
  vertex 0.555556 -0.777778 0.777778
  vertex 0.555556 -0.555556 0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.333333 -0.555556 0.777778
  vertex 0.555556 -0.555556 0.777778
  vertex 0.555556 -0.777778 0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.555556 -0.777778 0.777778
  vertex 0.333333 -0.777778 0.777778
  vertex 0.333333 -0.555556 0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.555556 -0.777778 1
  vertex 0.555556 -0.555556 1
  vertex 0.333333 -0.555556 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.333333 -0.555556 1
  vertex 0.333333 -0.777778 1
  vertex 0.555556 -0.777778 1
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 -0.333333 0.555556
  vertex 0.555556 -0.333333 0.777778
  vertex 0.555556 -0.555556 0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 -0.555556 0.777778
  vertex 0.555556 -0.555556 0.555556
  vertex 0.555556 -0.333333 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.555556 -0.555556 0.555556
  vertex 0.555556 -0.555556 0.777778
  vertex 0.333333 -0.555556 0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.333333 -0.555556 0.777778
  vertex 0.333333 -0.555556 0.555556
  vertex 0.555556 -0.555556 0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.555556 -0.555556 1
  vertex 0.555556 -0.333333 1
  vertex 0.333333 -0.333333 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.333333 -0.333333 1
  vertex 0.333333 -0.555556 1
  vertex 0.555556 -0.555556 1
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.777778 -1 0.333333
  vertex 0.777778 -1 0.555556
  vertex 0.555556 -1 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.555556 -1 0.555556
  vertex 0.555556 -1 0.333333
  vertex 0.777778 -1 0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.555556 -0.777778 0.555556
  vertex 0.777778 -0.777778 0.555556
  vertex 0.777778 -0.777778 0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.777778 -0.777778 0.333333
  vertex 0.555556 -0.777778 0.333333
  vertex 0.555556 -0.777778 0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.777778 -1 0.555556
  vertex 0.777778 -0.777778 0.555556
  vertex 0.555556 -0.777778 0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.555556 -0.777778 0.555556
  vertex 0.555556 -1 0.555556
  vertex 0.777778 -1 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.777778 -1 0.777778
  vertex 0.777778 -1 1
  vertex 0.555556 -1 1
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.555556 -1 1
  vertex 0.555556 -1 0.777778
  vertex 0.777778 -1 0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.555556 -0.777778 1
  vertex 0.777778 -0.777778 1
  vertex 0.777778 -0.777778 0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.777778 -0.777778 0.777778
  vertex 0.555556 -0.777778 0.777778
  vertex 0.555556 -0.777778 1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.555556 -0.777778 0.777778
  vertex 0.777778 -0.777778 0.777778
  vertex 0.777778 -1 0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.777778 -1 0.777778
  vertex 0.555556 -1 0.777778
  vertex 0.555556 -0.777778 0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.777778 -1 1
  vertex 0.777778 -0.777778 1
  vertex 0.555556 -0.777778 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.555556 -0.777778 1
  vertex 0.555556 -1 1
  vertex 0.777778 -1 1
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.777778 -0.555556 0.333333
  vertex 0.777778 -0.555556 0.555556
  vertex 0.555556 -0.555556 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.555556 -0.555556 0.555556
  vertex 0.555556 -0.555556 0.333333
  vertex 0.777778 -0.555556 0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.777778 -0.555556 0.555556
  vertex 0.777778 -0.333333 0.555556
  vertex 0.555556 -0.333333 0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.555556 -0.333333 0.555556
  vertex 0.555556 -0.555556 0.555556
  vertex 0.777778 -0.555556 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.777778 -0.555556 0.777778
  vertex 0.777778 -0.555556 1
  vertex 0.555556 -0.555556 1
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.555556 -0.555556 1
  vertex 0.555556 -0.555556 0.777778
  vertex 0.777778 -0.555556 0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.555556 -0.333333 0.777778
  vertex 0.777778 -0.333333 0.777778
  vertex 0.777778 -0.555556 0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.777778 -0.555556 0.777778
  vertex 0.555556 -0.555556 0.777778
  vertex 0.555556 -0.333333 0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.777778 -0.555556 1
  vertex 0.777778 -0.333333 1
  vertex 0.555556 -0.333333 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.555556 -0.333333 1
  vertex 0.555556 -0.555556 1
  vertex 0.777778 -0.555556 1
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.777778 0.333333
  vertex 1 -0.777778 0.555556
  vertex 1 -1 0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -1 0.555556
  vertex 1 -1 0.333333
  vertex 1 -0.777778 0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 1 -1 0.333333
  vertex 1 -1 0.555556
  vertex 0.777778 -1 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.777778 -1 0.555556
  vertex 0.777778 -1 0.333333
  vertex 1 -1 0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 -1 0.777778
  vertex 0.777778 -0.777778 0.777778
  vertex 0.777778 -0.777778 0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 -0.777778 0.555556
  vertex 0.777778 -1 0.555556
  vertex 0.777778 -1 0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.777778 0.555556
  vertex 1 -0.777778 0.777778
  vertex 1 -1 0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -1 0.777778
  vertex 1 -1 0.555556
  vertex 1 -0.777778 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 1 -1 0.555556
  vertex 1 -1 0.777778
  vertex 0.777778 -1 0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.777778 -1 0.777778
  vertex 0.777778 -1 0.555556
  vertex 1 -1 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.777778 -0.777778 0.777778
  vertex 1 -0.777778 0.777778
  vertex 1 -0.777778 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 1 -0.777778 0.555556
  vertex 0.777778 -0.777778 0.555556
  vertex 0.777778 -0.777778 0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.777778 0.777778
  vertex 1 -0.777778 1
  vertex 1 -1 1
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -1 1
  vertex 1 -1 0.777778
  vertex 1 -0.777778 0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 1 -1 0.777778
  vertex 1 -1 1
  vertex 0.777778 -1 1
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.777778 -1 1
  vertex 0.777778 -1 0.777778
  vertex 1 -1 0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 1 -1 1
  vertex 1 -0.777778 1
  vertex 0.777778 -0.777778 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.777778 -0.777778 1
  vertex 0.777778 -1 1
  vertex 1 -1 1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 -0.777778 0.555556
  vertex 0.777778 -0.555556 0.555556
  vertex 0.777778 -0.555556 0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 -0.555556 0.333333
  vertex 0.777778 -0.777778 0.333333
  vertex 0.777778 -0.777778 0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.555556 0.333333
  vertex 1 -0.555556 0.555556
  vertex 1 -0.777778 0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.777778 0.555556
  vertex 1 -0.777778 0.333333
  vertex 1 -0.555556 0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 1 -0.777778 0.555556
  vertex 1 -0.555556 0.555556
  vertex 0.777778 -0.555556 0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.777778 -0.555556 0.555556
  vertex 0.777778 -0.777778 0.555556
  vertex 1 -0.777778 0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 -0.777778 1
  vertex 0.777778 -0.555556 1
  vertex 0.777778 -0.555556 0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 -0.555556 0.777778
  vertex 0.777778 -0.777778 0.777778
  vertex 0.777778 -0.777778 1
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.555556 0.777778
  vertex 1 -0.555556 1
  vertex 1 -0.777778 1
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.777778 1
  vertex 1 -0.777778 0.777778
  vertex 1 -0.555556 0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.777778 -0.555556 0.777778
  vertex 1 -0.555556 0.777778
  vertex 1 -0.777778 0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 1 -0.777778 0.777778
  vertex 0.777778 -0.777778 0.777778
  vertex 0.777778 -0.555556 0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 1 -0.777778 1
  vertex 1 -0.555556 1
  vertex 0.777778 -0.555556 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.777778 -0.555556 1
  vertex 0.777778 -0.777778 1
  vertex 1 -0.777778 1
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.333333 0.333333
  vertex 1 -0.333333 0.555556
  vertex 1 -0.555556 0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.555556 0.555556
  vertex 1 -0.555556 0.333333
  vertex 1 -0.333333 0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 -0.555556 0.777778
  vertex 0.777778 -0.333333 0.777778
  vertex 0.777778 -0.333333 0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 -0.333333 0.555556
  vertex 0.777778 -0.555556 0.555556
  vertex 0.777778 -0.555556 0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.333333 0.555556
  vertex 1 -0.333333 0.777778
  vertex 1 -0.555556 0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.555556 0.777778
  vertex 1 -0.555556 0.555556
  vertex 1 -0.333333 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 1 -0.555556 0.555556
  vertex 1 -0.555556 0.777778
  vertex 0.777778 -0.555556 0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.777778 -0.555556 0.777778
  vertex 0.777778 -0.555556 0.555556
  vertex 1 -0.555556 0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.333333 0.777778
  vertex 1 -0.333333 1
  vertex 1 -0.555556 1
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.555556 1
  vertex 1 -0.555556 0.777778
  vertex 1 -0.333333 0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 1 -0.555556 1
  vertex 1 -0.333333 1
  vertex 0.777778 -0.333333 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.777778 -0.333333 1
  vertex 0.777778 -0.555556 1
  vertex 1 -0.555556 1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 -0.333333 -0.777778
  vertex 0.333333 -0.111111 -0.777778
  vertex 0.333333 -0.111111 -1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 -0.111111 -1
  vertex 0.333333 -0.333333 -1
  vertex 0.333333 -0.333333 -0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.333333 -0.111111 -1
  vertex 0.555556 -0.111111 -1
  vertex 0.555556 -0.333333 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.555556 -0.333333 -1
  vertex 0.333333 -0.333333 -1
  vertex 0.333333 -0.111111 -1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 -0.333333 -0.555556
  vertex 0.333333 -0.111111 -0.555556
  vertex 0.333333 -0.111111 -0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 -0.111111 -0.777778
  vertex 0.333333 -0.333333 -0.777778
  vertex 0.333333 -0.333333 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 -0.111111 -0.777778
  vertex 0.555556 -0.111111 -0.555556
  vertex 0.555556 -0.333333 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 -0.333333 -0.555556
  vertex 0.555556 -0.333333 -0.777778
  vertex 0.555556 -0.111111 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.333333 -0.111111 -0.555556
  vertex 0.555556 -0.111111 -0.555556
  vertex 0.555556 -0.111111 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.555556 -0.111111 -0.777778
  vertex 0.333333 -0.111111 -0.777778
  vertex 0.333333 -0.111111 -0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 -0.333333 -0.333333
  vertex 0.333333 -0.111111 -0.333333
  vertex 0.333333 -0.111111 -0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 -0.111111 -0.555556
  vertex 0.333333 -0.333333 -0.555556
  vertex 0.333333 -0.333333 -0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.555556 -0.333333 -0.333333
  vertex 0.555556 -0.111111 -0.333333
  vertex 0.333333 -0.111111 -0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.333333 -0.111111 -0.333333
  vertex 0.333333 -0.333333 -0.333333
  vertex 0.555556 -0.333333 -0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 -0.111111 -0.777778
  vertex 0.333333 0.111111 -0.777778
  vertex 0.333333 0.111111 -1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 0.111111 -1
  vertex 0.333333 -0.111111 -1
  vertex 0.333333 -0.111111 -0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 0.111111 -1
  vertex 0.555556 0.111111 -0.777778
  vertex 0.555556 -0.111111 -0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 -0.111111 -0.777778
  vertex 0.555556 -0.111111 -1
  vertex 0.555556 0.111111 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.333333 0.111111 -1
  vertex 0.555556 0.111111 -1
  vertex 0.555556 -0.111111 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.555556 -0.111111 -1
  vertex 0.333333 -0.111111 -1
  vertex 0.333333 0.111111 -1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.555556 -0.111111 -0.777778
  vertex 0.555556 0.111111 -0.777778
  vertex 0.333333 0.111111 -0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.333333 0.111111 -0.777778
  vertex 0.333333 -0.111111 -0.777778
  vertex 0.555556 -0.111111 -0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 -0.111111 -0.333333
  vertex 0.333333 0.111111 -0.333333
  vertex 0.333333 0.111111 -0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 0.111111 -0.555556
  vertex 0.333333 -0.111111 -0.555556
  vertex 0.333333 -0.111111 -0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 0.111111 -0.555556
  vertex 0.555556 0.111111 -0.333333
  vertex 0.555556 -0.111111 -0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 -0.111111 -0.333333
  vertex 0.555556 -0.111111 -0.555556
  vertex 0.555556 0.111111 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.333333 0.111111 -0.555556
  vertex 0.555556 0.111111 -0.555556
  vertex 0.555556 -0.111111 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.555556 -0.111111 -0.555556
  vertex 0.333333 -0.111111 -0.555556
  vertex 0.333333 0.111111 -0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.555556 -0.111111 -0.333333
  vertex 0.555556 0.111111 -0.333333
  vertex 0.333333 0.111111 -0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.333333 0.111111 -0.333333
  vertex 0.333333 -0.111111 -0.333333
  vertex 0.555556 -0.111111 -0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 0.111111 -0.777778
  vertex 0.333333 0.333333 -0.777778
  vertex 0.333333 0.333333 -1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 0.333333 -1
  vertex 0.333333 0.111111 -1
  vertex 0.333333 0.111111 -0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.333333 0.333333 -1
  vertex 0.555556 0.333333 -1
  vertex 0.555556 0.111111 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.555556 0.111111 -1
  vertex 0.333333 0.111111 -1
  vertex 0.333333 0.333333 -1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 0.111111 -0.555556
  vertex 0.333333 0.333333 -0.555556
  vertex 0.333333 0.333333 -0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 0.333333 -0.777778
  vertex 0.333333 0.111111 -0.777778
  vertex 0.333333 0.111111 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 0.333333 -0.777778
  vertex 0.555556 0.333333 -0.555556
  vertex 0.555556 0.111111 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 0.111111 -0.555556
  vertex 0.555556 0.111111 -0.777778
  vertex 0.555556 0.333333 -0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.555556 0.111111 -0.777778
  vertex 0.555556 0.111111 -0.555556
  vertex 0.333333 0.111111 -0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.333333 0.111111 -0.555556
  vertex 0.333333 0.111111 -0.777778
  vertex 0.555556 0.111111 -0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 0.111111 -0.333333
  vertex 0.333333 0.333333 -0.333333
  vertex 0.333333 0.333333 -0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 0.333333 -0.555556
  vertex 0.333333 0.111111 -0.555556
  vertex 0.333333 0.111111 -0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.555556 0.111111 -0.333333
  vertex 0.555556 0.333333 -0.333333
  vertex 0.333333 0.333333 -0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.333333 0.333333 -0.333333
  vertex 0.333333 0.111111 -0.333333
  vertex 0.555556 0.111111 -0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.555556 -0.111111 -0.777778
  vertex 0.777778 -0.111111 -0.777778
  vertex 0.777778 -0.111111 -1
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.777778 -0.111111 -1
  vertex 0.555556 -0.111111 -1
  vertex 0.555556 -0.111111 -0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.555556 -0.111111 -1
  vertex 0.777778 -0.111111 -1
  vertex 0.777778 -0.333333 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.777778 -0.333333 -1
  vertex 0.555556 -0.333333 -1
  vertex 0.555556 -0.111111 -1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.777778 -0.333333 -0.777778
  vertex 0.777778 -0.111111 -0.777778
  vertex 0.555556 -0.111111 -0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.555556 -0.111111 -0.777778
  vertex 0.555556 -0.333333 -0.777778
  vertex 0.777778 -0.333333 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.555556 -0.111111 -0.333333
  vertex 0.777778 -0.111111 -0.333333
  vertex 0.777778 -0.111111 -0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.777778 -0.111111 -0.555556
  vertex 0.555556 -0.111111 -0.555556
  vertex 0.555556 -0.111111 -0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.555556 -0.111111 -0.555556
  vertex 0.777778 -0.111111 -0.555556
  vertex 0.777778 -0.333333 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.777778 -0.333333 -0.555556
  vertex 0.555556 -0.333333 -0.555556
  vertex 0.555556 -0.111111 -0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.777778 -0.333333 -0.333333
  vertex 0.777778 -0.111111 -0.333333
  vertex 0.555556 -0.111111 -0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.555556 -0.111111 -0.333333
  vertex 0.555556 -0.333333 -0.333333
  vertex 0.777778 -0.333333 -0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.777778 0.111111 -1
  vertex 0.777778 0.111111 -0.777778
  vertex 0.555556 0.111111 -0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.555556 0.111111 -0.777778
  vertex 0.555556 0.111111 -1
  vertex 0.777778 0.111111 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.555556 0.333333 -1
  vertex 0.777778 0.333333 -1
  vertex 0.777778 0.111111 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.777778 0.111111 -1
  vertex 0.555556 0.111111 -1
  vertex 0.555556 0.333333 -1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.777778 0.111111 -0.777778
  vertex 0.777778 0.333333 -0.777778
  vertex 0.555556 0.333333 -0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.555556 0.333333 -0.777778
  vertex 0.555556 0.111111 -0.777778
  vertex 0.777778 0.111111 -0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.777778 0.111111 -0.555556
  vertex 0.777778 0.111111 -0.333333
  vertex 0.555556 0.111111 -0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.555556 0.111111 -0.333333
  vertex 0.555556 0.111111 -0.555556
  vertex 0.777778 0.111111 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.555556 0.333333 -0.555556
  vertex 0.777778 0.333333 -0.555556
  vertex 0.777778 0.111111 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.777778 0.111111 -0.555556
  vertex 0.555556 0.111111 -0.555556
  vertex 0.555556 0.333333 -0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.777778 0.111111 -0.333333
  vertex 0.777778 0.333333 -0.333333
  vertex 0.555556 0.333333 -0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.555556 0.333333 -0.333333
  vertex 0.555556 0.111111 -0.333333
  vertex 0.777778 0.111111 -0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.111111 -1
  vertex 1 -0.111111 -0.777778
  vertex 1 -0.333333 -0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.333333 -0.777778
  vertex 1 -0.333333 -1
  vertex 1 -0.111111 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.777778 -0.111111 -1
  vertex 1 -0.111111 -1
  vertex 1 -0.333333 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 1 -0.333333 -1
  vertex 0.777778 -0.333333 -1
  vertex 0.777778 -0.111111 -1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 -0.333333 -0.555556
  vertex 0.777778 -0.111111 -0.555556
  vertex 0.777778 -0.111111 -0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 -0.111111 -0.777778
  vertex 0.777778 -0.333333 -0.777778
  vertex 0.777778 -0.333333 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.111111 -0.777778
  vertex 1 -0.111111 -0.555556
  vertex 1 -0.333333 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.333333 -0.555556
  vertex 1 -0.333333 -0.777778
  vertex 1 -0.111111 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.777778 -0.111111 -0.555556
  vertex 1 -0.111111 -0.555556
  vertex 1 -0.111111 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 1 -0.111111 -0.777778
  vertex 0.777778 -0.111111 -0.777778
  vertex 0.777778 -0.111111 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.111111 -0.555556
  vertex 1 -0.111111 -0.333333
  vertex 1 -0.333333 -0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.333333 -0.333333
  vertex 1 -0.333333 -0.555556
  vertex 1 -0.111111 -0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 1 -0.333333 -0.333333
  vertex 1 -0.111111 -0.333333
  vertex 0.777778 -0.111111 -0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.777778 -0.111111 -0.333333
  vertex 0.777778 -0.333333 -0.333333
  vertex 1 -0.333333 -0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 -0.111111 -0.777778
  vertex 0.777778 0.111111 -0.777778
  vertex 0.777778 0.111111 -1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 0.111111 -1
  vertex 0.777778 -0.111111 -1
  vertex 0.777778 -0.111111 -0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.111111 -1
  vertex 1 0.111111 -0.777778
  vertex 1 -0.111111 -0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.111111 -0.777778
  vertex 1 -0.111111 -1
  vertex 1 0.111111 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.777778 0.111111 -1
  vertex 1 0.111111 -1
  vertex 1 -0.111111 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 1 -0.111111 -1
  vertex 0.777778 -0.111111 -1
  vertex 0.777778 0.111111 -1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 1 -0.111111 -0.777778
  vertex 1 0.111111 -0.777778
  vertex 0.777778 0.111111 -0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.777778 0.111111 -0.777778
  vertex 0.777778 -0.111111 -0.777778
  vertex 1 -0.111111 -0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 -0.111111 -0.333333
  vertex 0.777778 0.111111 -0.333333
  vertex 0.777778 0.111111 -0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 0.111111 -0.555556
  vertex 0.777778 -0.111111 -0.555556
  vertex 0.777778 -0.111111 -0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.111111 -0.555556
  vertex 1 0.111111 -0.333333
  vertex 1 -0.111111 -0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.111111 -0.333333
  vertex 1 -0.111111 -0.555556
  vertex 1 0.111111 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.777778 0.111111 -0.555556
  vertex 1 0.111111 -0.555556
  vertex 1 -0.111111 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 1 -0.111111 -0.555556
  vertex 0.777778 -0.111111 -0.555556
  vertex 0.777778 0.111111 -0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 1 -0.111111 -0.333333
  vertex 1 0.111111 -0.333333
  vertex 0.777778 0.111111 -0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.777778 0.111111 -0.333333
  vertex 0.777778 -0.111111 -0.333333
  vertex 1 -0.111111 -0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.333333 -1
  vertex 1 0.333333 -0.777778
  vertex 1 0.111111 -0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.111111 -0.777778
  vertex 1 0.111111 -1
  vertex 1 0.333333 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.777778 0.333333 -1
  vertex 1 0.333333 -1
  vertex 1 0.111111 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 1 0.111111 -1
  vertex 0.777778 0.111111 -1
  vertex 0.777778 0.333333 -1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 0.111111 -0.555556
  vertex 0.777778 0.333333 -0.555556
  vertex 0.777778 0.333333 -0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 0.333333 -0.777778
  vertex 0.777778 0.111111 -0.777778
  vertex 0.777778 0.111111 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.333333 -0.777778
  vertex 1 0.333333 -0.555556
  vertex 1 0.111111 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.111111 -0.555556
  vertex 1 0.111111 -0.777778
  vertex 1 0.333333 -0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 1 0.111111 -0.777778
  vertex 1 0.111111 -0.555556
  vertex 0.777778 0.111111 -0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.777778 0.111111 -0.555556
  vertex 0.777778 0.111111 -0.777778
  vertex 1 0.111111 -0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.333333 -0.555556
  vertex 1 0.333333 -0.333333
  vertex 1 0.111111 -0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.111111 -0.333333
  vertex 1 0.111111 -0.555556
  vertex 1 0.333333 -0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 1 0.111111 -0.333333
  vertex 1 0.333333 -0.333333
  vertex 0.777778 0.333333 -0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.777778 0.333333 -0.333333
  vertex 0.777778 0.111111 -0.333333
  vertex 1 0.111111 -0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 -0.333333 0.555556
  vertex 0.333333 -0.111111 0.555556
  vertex 0.333333 -0.111111 0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 -0.111111 0.333333
  vertex 0.333333 -0.333333 0.333333
  vertex 0.333333 -0.333333 0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.333333 -0.111111 0.333333
  vertex 0.555556 -0.111111 0.333333
  vertex 0.555556 -0.333333 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.555556 -0.333333 0.333333
  vertex 0.333333 -0.333333 0.333333
  vertex 0.333333 -0.111111 0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 -0.333333 0.777778
  vertex 0.333333 -0.111111 0.777778
  vertex 0.333333 -0.111111 0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 -0.111111 0.555556
  vertex 0.333333 -0.333333 0.555556
  vertex 0.333333 -0.333333 0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 -0.111111 0.555556
  vertex 0.555556 -0.111111 0.777778
  vertex 0.555556 -0.333333 0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 -0.333333 0.777778
  vertex 0.555556 -0.333333 0.555556
  vertex 0.555556 -0.111111 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.333333 -0.111111 0.777778
  vertex 0.555556 -0.111111 0.777778
  vertex 0.555556 -0.111111 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.555556 -0.111111 0.555556
  vertex 0.333333 -0.111111 0.555556
  vertex 0.333333 -0.111111 0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 -0.333333 1
  vertex 0.333333 -0.111111 1
  vertex 0.333333 -0.111111 0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 -0.111111 0.777778
  vertex 0.333333 -0.333333 0.777778
  vertex 0.333333 -0.333333 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.555556 -0.333333 1
  vertex 0.555556 -0.111111 1
  vertex 0.333333 -0.111111 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.333333 -0.111111 1
  vertex 0.333333 -0.333333 1
  vertex 0.555556 -0.333333 1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 -0.111111 0.555556
  vertex 0.333333 0.111111 0.555556
  vertex 0.333333 0.111111 0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 0.111111 0.333333
  vertex 0.333333 -0.111111 0.333333
  vertex 0.333333 -0.111111 0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 0.111111 0.333333
  vertex 0.555556 0.111111 0.555556
  vertex 0.555556 -0.111111 0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 -0.111111 0.555556
  vertex 0.555556 -0.111111 0.333333
  vertex 0.555556 0.111111 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.333333 0.111111 0.333333
  vertex 0.555556 0.111111 0.333333
  vertex 0.555556 -0.111111 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.555556 -0.111111 0.333333
  vertex 0.333333 -0.111111 0.333333
  vertex 0.333333 0.111111 0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.555556 -0.111111 0.555556
  vertex 0.555556 0.111111 0.555556
  vertex 0.333333 0.111111 0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.333333 0.111111 0.555556
  vertex 0.333333 -0.111111 0.555556
  vertex 0.555556 -0.111111 0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 -0.111111 1
  vertex 0.333333 0.111111 1
  vertex 0.333333 0.111111 0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 0.111111 0.777778
  vertex 0.333333 -0.111111 0.777778
  vertex 0.333333 -0.111111 1
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 0.111111 0.777778
  vertex 0.555556 0.111111 1
  vertex 0.555556 -0.111111 1
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 -0.111111 1
  vertex 0.555556 -0.111111 0.777778
  vertex 0.555556 0.111111 0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.333333 0.111111 0.777778
  vertex 0.555556 0.111111 0.777778
  vertex 0.555556 -0.111111 0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.555556 -0.111111 0.777778
  vertex 0.333333 -0.111111 0.777778
  vertex 0.333333 0.111111 0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.555556 -0.111111 1
  vertex 0.555556 0.111111 1
  vertex 0.333333 0.111111 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.333333 0.111111 1
  vertex 0.333333 -0.111111 1
  vertex 0.555556 -0.111111 1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 0.111111 0.555556
  vertex 0.333333 0.333333 0.555556
  vertex 0.333333 0.333333 0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 0.333333 0.333333
  vertex 0.333333 0.111111 0.333333
  vertex 0.333333 0.111111 0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.333333 0.333333 0.333333
  vertex 0.555556 0.333333 0.333333
  vertex 0.555556 0.111111 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.555556 0.111111 0.333333
  vertex 0.333333 0.111111 0.333333
  vertex 0.333333 0.333333 0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 0.111111 0.777778
  vertex 0.333333 0.333333 0.777778
  vertex 0.333333 0.333333 0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 0.333333 0.555556
  vertex 0.333333 0.111111 0.555556
  vertex 0.333333 0.111111 0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 0.333333 0.555556
  vertex 0.555556 0.333333 0.777778
  vertex 0.555556 0.111111 0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 0.111111 0.777778
  vertex 0.555556 0.111111 0.555556
  vertex 0.555556 0.333333 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.555556 0.111111 0.555556
  vertex 0.555556 0.111111 0.777778
  vertex 0.333333 0.111111 0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.333333 0.111111 0.777778
  vertex 0.333333 0.111111 0.555556
  vertex 0.555556 0.111111 0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 0.111111 1
  vertex 0.333333 0.333333 1
  vertex 0.333333 0.333333 0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 0.333333 0.777778
  vertex 0.333333 0.111111 0.777778
  vertex 0.333333 0.111111 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.555556 0.111111 1
  vertex 0.555556 0.333333 1
  vertex 0.333333 0.333333 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.333333 0.333333 1
  vertex 0.333333 0.111111 1
  vertex 0.555556 0.111111 1
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.555556 -0.111111 0.555556
  vertex 0.777778 -0.111111 0.555556
  vertex 0.777778 -0.111111 0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.777778 -0.111111 0.333333
  vertex 0.555556 -0.111111 0.333333
  vertex 0.555556 -0.111111 0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.555556 -0.111111 0.333333
  vertex 0.777778 -0.111111 0.333333
  vertex 0.777778 -0.333333 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.777778 -0.333333 0.333333
  vertex 0.555556 -0.333333 0.333333
  vertex 0.555556 -0.111111 0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.777778 -0.333333 0.555556
  vertex 0.777778 -0.111111 0.555556
  vertex 0.555556 -0.111111 0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.555556 -0.111111 0.555556
  vertex 0.555556 -0.333333 0.555556
  vertex 0.777778 -0.333333 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.555556 -0.111111 1
  vertex 0.777778 -0.111111 1
  vertex 0.777778 -0.111111 0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.777778 -0.111111 0.777778
  vertex 0.555556 -0.111111 0.777778
  vertex 0.555556 -0.111111 1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.555556 -0.111111 0.777778
  vertex 0.777778 -0.111111 0.777778
  vertex 0.777778 -0.333333 0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.777778 -0.333333 0.777778
  vertex 0.555556 -0.333333 0.777778
  vertex 0.555556 -0.111111 0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.777778 -0.333333 1
  vertex 0.777778 -0.111111 1
  vertex 0.555556 -0.111111 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.555556 -0.111111 1
  vertex 0.555556 -0.333333 1
  vertex 0.777778 -0.333333 1
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.777778 0.111111 0.333333
  vertex 0.777778 0.111111 0.555556
  vertex 0.555556 0.111111 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.555556 0.111111 0.555556
  vertex 0.555556 0.111111 0.333333
  vertex 0.777778 0.111111 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.555556 0.333333 0.333333
  vertex 0.777778 0.333333 0.333333
  vertex 0.777778 0.111111 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.777778 0.111111 0.333333
  vertex 0.555556 0.111111 0.333333
  vertex 0.555556 0.333333 0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.777778 0.111111 0.555556
  vertex 0.777778 0.333333 0.555556
  vertex 0.555556 0.333333 0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.555556 0.333333 0.555556
  vertex 0.555556 0.111111 0.555556
  vertex 0.777778 0.111111 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.777778 0.111111 0.777778
  vertex 0.777778 0.111111 1
  vertex 0.555556 0.111111 1
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.555556 0.111111 1
  vertex 0.555556 0.111111 0.777778
  vertex 0.777778 0.111111 0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.555556 0.333333 0.777778
  vertex 0.777778 0.333333 0.777778
  vertex 0.777778 0.111111 0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.777778 0.111111 0.777778
  vertex 0.555556 0.111111 0.777778
  vertex 0.555556 0.333333 0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.777778 0.111111 1
  vertex 0.777778 0.333333 1
  vertex 0.555556 0.333333 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.555556 0.333333 1
  vertex 0.555556 0.111111 1
  vertex 0.777778 0.111111 1
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.111111 0.333333
  vertex 1 -0.111111 0.555556
  vertex 1 -0.333333 0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.333333 0.555556
  vertex 1 -0.333333 0.333333
  vertex 1 -0.111111 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.777778 -0.111111 0.333333
  vertex 1 -0.111111 0.333333
  vertex 1 -0.333333 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 1 -0.333333 0.333333
  vertex 0.777778 -0.333333 0.333333
  vertex 0.777778 -0.111111 0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 -0.333333 0.777778
  vertex 0.777778 -0.111111 0.777778
  vertex 0.777778 -0.111111 0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 -0.111111 0.555556
  vertex 0.777778 -0.333333 0.555556
  vertex 0.777778 -0.333333 0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.111111 0.555556
  vertex 1 -0.111111 0.777778
  vertex 1 -0.333333 0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.333333 0.777778
  vertex 1 -0.333333 0.555556
  vertex 1 -0.111111 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.777778 -0.111111 0.777778
  vertex 1 -0.111111 0.777778
  vertex 1 -0.111111 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 1 -0.111111 0.555556
  vertex 0.777778 -0.111111 0.555556
  vertex 0.777778 -0.111111 0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.111111 0.777778
  vertex 1 -0.111111 1
  vertex 1 -0.333333 1
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.333333 1
  vertex 1 -0.333333 0.777778
  vertex 1 -0.111111 0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 1 -0.333333 1
  vertex 1 -0.111111 1
  vertex 0.777778 -0.111111 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.777778 -0.111111 1
  vertex 0.777778 -0.333333 1
  vertex 1 -0.333333 1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 -0.111111 0.555556
  vertex 0.777778 0.111111 0.555556
  vertex 0.777778 0.111111 0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 0.111111 0.333333
  vertex 0.777778 -0.111111 0.333333
  vertex 0.777778 -0.111111 0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.111111 0.333333
  vertex 1 0.111111 0.555556
  vertex 1 -0.111111 0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.111111 0.555556
  vertex 1 -0.111111 0.333333
  vertex 1 0.111111 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.777778 0.111111 0.333333
  vertex 1 0.111111 0.333333
  vertex 1 -0.111111 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 1 -0.111111 0.333333
  vertex 0.777778 -0.111111 0.333333
  vertex 0.777778 0.111111 0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 1 -0.111111 0.555556
  vertex 1 0.111111 0.555556
  vertex 0.777778 0.111111 0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.777778 0.111111 0.555556
  vertex 0.777778 -0.111111 0.555556
  vertex 1 -0.111111 0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 -0.111111 1
  vertex 0.777778 0.111111 1
  vertex 0.777778 0.111111 0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 0.111111 0.777778
  vertex 0.777778 -0.111111 0.777778
  vertex 0.777778 -0.111111 1
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.111111 0.777778
  vertex 1 0.111111 1
  vertex 1 -0.111111 1
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 -0.111111 1
  vertex 1 -0.111111 0.777778
  vertex 1 0.111111 0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.777778 0.111111 0.777778
  vertex 1 0.111111 0.777778
  vertex 1 -0.111111 0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 1 -0.111111 0.777778
  vertex 0.777778 -0.111111 0.777778
  vertex 0.777778 0.111111 0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 1 -0.111111 1
  vertex 1 0.111111 1
  vertex 0.777778 0.111111 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.777778 0.111111 1
  vertex 0.777778 -0.111111 1
  vertex 1 -0.111111 1
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.333333 0.333333
  vertex 1 0.333333 0.555556
  vertex 1 0.111111 0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.111111 0.555556
  vertex 1 0.111111 0.333333
  vertex 1 0.333333 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.777778 0.333333 0.333333
  vertex 1 0.333333 0.333333
  vertex 1 0.111111 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 1 0.111111 0.333333
  vertex 0.777778 0.111111 0.333333
  vertex 0.777778 0.333333 0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 0.111111 0.777778
  vertex 0.777778 0.333333 0.777778
  vertex 0.777778 0.333333 0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 0.333333 0.555556
  vertex 0.777778 0.111111 0.555556
  vertex 0.777778 0.111111 0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.333333 0.555556
  vertex 1 0.333333 0.777778
  vertex 1 0.111111 0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.111111 0.777778
  vertex 1 0.111111 0.555556
  vertex 1 0.333333 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 1 0.111111 0.555556
  vertex 1 0.111111 0.777778
  vertex 0.777778 0.111111 0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.777778 0.111111 0.777778
  vertex 0.777778 0.111111 0.555556
  vertex 1 0.111111 0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.333333 0.777778
  vertex 1 0.333333 1
  vertex 1 0.111111 1
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.111111 1
  vertex 1 0.111111 0.777778
  vertex 1 0.333333 0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 1 0.111111 1
  vertex 1 0.333333 1
  vertex 0.777778 0.333333 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.777778 0.333333 1
  vertex 0.777778 0.111111 1
  vertex 1 0.111111 1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.333333 0.555556 -1
  vertex 0.555556 0.555556 -1
  vertex 0.555556 0.333333 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.555556 0.333333 -1
  vertex 0.333333 0.333333 -1
  vertex 0.333333 0.555556 -1
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 0.555556 -0.777778
  vertex 0.555556 0.555556 -0.555556
  vertex 0.555556 0.333333 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 0.333333 -0.555556
  vertex 0.555556 0.333333 -0.777778
  vertex 0.555556 0.555556 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.333333 0.555556 -0.555556
  vertex 0.555556 0.555556 -0.555556
  vertex 0.555556 0.555556 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.555556 0.555556 -0.777778
  vertex 0.333333 0.555556 -0.777778
  vertex 0.333333 0.555556 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 0.777778 -1
  vertex 0.555556 0.777778 -0.777778
  vertex 0.555556 0.555556 -0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 0.555556 -0.777778
  vertex 0.555556 0.555556 -1
  vertex 0.555556 0.777778 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.333333 0.777778 -1
  vertex 0.555556 0.777778 -1
  vertex 0.555556 0.555556 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.555556 0.555556 -1
  vertex 0.333333 0.555556 -1
  vertex 0.333333 0.777778 -1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.555556 0.555556 -0.777778
  vertex 0.555556 0.777778 -0.777778
  vertex 0.333333 0.777778 -0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.333333 0.777778 -0.777778
  vertex 0.333333 0.555556 -0.777778
  vertex 0.555556 0.555556 -0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 0.777778 -0.555556
  vertex 0.555556 0.777778 -0.333333
  vertex 0.555556 0.555556 -0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 0.555556 -0.333333
  vertex 0.555556 0.555556 -0.555556
  vertex 0.555556 0.777778 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.333333 0.777778 -0.555556
  vertex 0.555556 0.777778 -0.555556
  vertex 0.555556 0.555556 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.555556 0.555556 -0.555556
  vertex 0.333333 0.555556 -0.555556
  vertex 0.333333 0.777778 -0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.333333 1 -0.777778
  vertex 0.555556 1 -0.777778
  vertex 0.555556 1 -1
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.555556 1 -1
  vertex 0.333333 1 -1
  vertex 0.333333 1 -0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.333333 1 -1
  vertex 0.555556 1 -1
  vertex 0.555556 0.777778 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.555556 0.777778 -1
  vertex 0.333333 0.777778 -1
  vertex 0.333333 1 -1
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 1 -0.777778
  vertex 0.555556 1 -0.555556
  vertex 0.555556 0.777778 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 0.777778 -0.555556
  vertex 0.555556 0.777778 -0.777778
  vertex 0.555556 1 -0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.555556 0.777778 -0.777778
  vertex 0.555556 0.777778 -0.555556
  vertex 0.333333 0.777778 -0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.333333 0.777778 -0.555556
  vertex 0.333333 0.777778 -0.777778
  vertex 0.555556 0.777778 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.333333 1 -0.555556
  vertex 0.555556 1 -0.555556
  vertex 0.555556 1 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.555556 1 -0.777778
  vertex 0.333333 1 -0.777778
  vertex 0.333333 1 -0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.333333 1 -0.333333
  vertex 0.555556 1 -0.333333
  vertex 0.555556 1 -0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.555556 1 -0.555556
  vertex 0.333333 1 -0.555556
  vertex 0.333333 1 -0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.555556 0.555556 -0.777778
  vertex 0.777778 0.555556 -0.777778
  vertex 0.777778 0.555556 -1
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.777778 0.555556 -1
  vertex 0.555556 0.555556 -1
  vertex 0.555556 0.555556 -0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.555556 0.555556 -1
  vertex 0.777778 0.555556 -1
  vertex 0.777778 0.333333 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.777778 0.333333 -1
  vertex 0.555556 0.333333 -1
  vertex 0.555556 0.555556 -1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.777778 0.333333 -0.777778
  vertex 0.777778 0.555556 -0.777778
  vertex 0.555556 0.555556 -0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.555556 0.555556 -0.777778
  vertex 0.555556 0.333333 -0.777778
  vertex 0.777778 0.333333 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.555556 0.555556 -0.333333
  vertex 0.777778 0.555556 -0.333333
  vertex 0.777778 0.555556 -0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.777778 0.555556 -0.555556
  vertex 0.555556 0.555556 -0.555556
  vertex 0.555556 0.555556 -0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.555556 0.555556 -0.555556
  vertex 0.777778 0.555556 -0.555556
  vertex 0.777778 0.333333 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.777778 0.333333 -0.555556
  vertex 0.555556 0.333333 -0.555556
  vertex 0.555556 0.555556 -0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.777778 0.777778 -1
  vertex 0.777778 0.777778 -0.777778
  vertex 0.555556 0.777778 -0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.555556 0.777778 -0.777778
  vertex 0.555556 0.777778 -1
  vertex 0.777778 0.777778 -1
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.555556 1 -0.777778
  vertex 0.777778 1 -0.777778
  vertex 0.777778 1 -1
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.777778 1 -1
  vertex 0.555556 1 -1
  vertex 0.555556 1 -0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.555556 1 -1
  vertex 0.777778 1 -1
  vertex 0.777778 0.777778 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.777778 0.777778 -1
  vertex 0.555556 0.777778 -1
  vertex 0.555556 1 -1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.777778 0.777778 -0.777778
  vertex 0.777778 1 -0.777778
  vertex 0.555556 1 -0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.555556 1 -0.777778
  vertex 0.555556 0.777778 -0.777778
  vertex 0.777778 0.777778 -0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.777778 0.777778 -0.555556
  vertex 0.777778 0.777778 -0.333333
  vertex 0.555556 0.777778 -0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.555556 0.777778 -0.333333
  vertex 0.555556 0.777778 -0.555556
  vertex 0.777778 0.777778 -0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.555556 1 -0.333333
  vertex 0.777778 1 -0.333333
  vertex 0.777778 1 -0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.777778 1 -0.555556
  vertex 0.555556 1 -0.555556
  vertex 0.555556 1 -0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.555556 1 -0.555556
  vertex 0.777778 1 -0.555556
  vertex 0.777778 0.777778 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.777778 0.777778 -0.555556
  vertex 0.555556 0.777778 -0.555556
  vertex 0.555556 1 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.555556 -1
  vertex 1 0.555556 -0.777778
  vertex 1 0.333333 -0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.333333 -0.777778
  vertex 1 0.333333 -1
  vertex 1 0.555556 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.777778 0.555556 -1
  vertex 1 0.555556 -1
  vertex 1 0.333333 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 1 0.333333 -1
  vertex 0.777778 0.333333 -1
  vertex 0.777778 0.555556 -1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 0.333333 -0.555556
  vertex 0.777778 0.555556 -0.555556
  vertex 0.777778 0.555556 -0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 0.555556 -0.777778
  vertex 0.777778 0.333333 -0.777778
  vertex 0.777778 0.333333 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.555556 -0.777778
  vertex 1 0.555556 -0.555556
  vertex 1 0.333333 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.333333 -0.555556
  vertex 1 0.333333 -0.777778
  vertex 1 0.555556 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.777778 0.555556 -0.555556
  vertex 1 0.555556 -0.555556
  vertex 1 0.555556 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 1 0.555556 -0.777778
  vertex 0.777778 0.555556 -0.777778
  vertex 0.777778 0.555556 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.555556 -0.555556
  vertex 1 0.555556 -0.333333
  vertex 1 0.333333 -0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.333333 -0.333333
  vertex 1 0.333333 -0.555556
  vertex 1 0.555556 -0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 0.555556 -0.777778
  vertex 0.777778 0.777778 -0.777778
  vertex 0.777778 0.777778 -1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 0.777778 -1
  vertex 0.777778 0.555556 -1
  vertex 0.777778 0.555556 -0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.777778 -1
  vertex 1 0.777778 -0.777778
  vertex 1 0.555556 -0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.555556 -0.777778
  vertex 1 0.555556 -1
  vertex 1 0.777778 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.777778 0.777778 -1
  vertex 1 0.777778 -1
  vertex 1 0.555556 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 1 0.555556 -1
  vertex 0.777778 0.555556 -1
  vertex 0.777778 0.777778 -1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 1 0.555556 -0.777778
  vertex 1 0.777778 -0.777778
  vertex 0.777778 0.777778 -0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.777778 0.777778 -0.777778
  vertex 0.777778 0.555556 -0.777778
  vertex 1 0.555556 -0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 0.555556 -0.333333
  vertex 0.777778 0.777778 -0.333333
  vertex 0.777778 0.777778 -0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 0.777778 -0.555556
  vertex 0.777778 0.555556 -0.555556
  vertex 0.777778 0.555556 -0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.777778 -0.555556
  vertex 1 0.777778 -0.333333
  vertex 1 0.555556 -0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.555556 -0.333333
  vertex 1 0.555556 -0.555556
  vertex 1 0.777778 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.777778 0.777778 -0.555556
  vertex 1 0.777778 -0.555556
  vertex 1 0.555556 -0.555556
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 1 0.555556 -0.555556
  vertex 0.777778 0.555556 -0.555556
  vertex 0.777778 0.777778 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 1 -1
  vertex 1 1 -0.777778
  vertex 1 0.777778 -0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.777778 -0.777778
  vertex 1 0.777778 -1
  vertex 1 1 -1
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.777778 1 -0.777778
  vertex 1 1 -0.777778
  vertex 1 1 -1
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 1 1 -1
  vertex 0.777778 1 -1
  vertex 0.777778 1 -0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.777778 1 -1
  vertex 1 1 -1
  vertex 1 0.777778 -1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 1 0.777778 -1
  vertex 0.777778 0.777778 -1
  vertex 0.777778 1 -1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 0.777778 -0.555556
  vertex 0.777778 1 -0.555556
  vertex 0.777778 1 -0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 1 -0.777778
  vertex 0.777778 0.777778 -0.777778
  vertex 0.777778 0.777778 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 1 -0.777778
  vertex 1 1 -0.555556
  vertex 1 0.777778 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.777778 -0.555556
  vertex 1 0.777778 -0.777778
  vertex 1 1 -0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 1 0.777778 -0.777778
  vertex 1 0.777778 -0.555556
  vertex 0.777778 0.777778 -0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.777778 0.777778 -0.555556
  vertex 0.777778 0.777778 -0.777778
  vertex 1 0.777778 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.777778 1 -0.555556
  vertex 1 1 -0.555556
  vertex 1 1 -0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 1 1 -0.777778
  vertex 0.777778 1 -0.777778
  vertex 0.777778 1 -0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 1 -0.555556
  vertex 1 1 -0.333333
  vertex 1 0.777778 -0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.777778 -0.333333
  vertex 1 0.777778 -0.555556
  vertex 1 1 -0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.777778 1 -0.333333
  vertex 1 1 -0.333333
  vertex 1 1 -0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 1 1 -0.555556
  vertex 0.777778 1 -0.555556
  vertex 0.777778 1 -0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 0.333333 -0.111111
  vertex 0.333333 0.555556 -0.111111
  vertex 0.333333 0.555556 -0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 0.555556 -0.333333
  vertex 0.333333 0.333333 -0.333333
  vertex 0.333333 0.333333 -0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.555556 0.333333 -0.333333
  vertex 0.555556 0.333333 -0.111111
  vertex 0.333333 0.333333 -0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.333333 0.333333 -0.111111
  vertex 0.333333 0.333333 -0.333333
  vertex 0.555556 0.333333 -0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 0.333333 0.111111
  vertex 0.333333 0.555556 0.111111
  vertex 0.333333 0.555556 -0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 0.555556 -0.111111
  vertex 0.333333 0.333333 -0.111111
  vertex 0.333333 0.333333 0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 0.555556 -0.111111
  vertex 0.555556 0.555556 0.111111
  vertex 0.555556 0.333333 0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 0.333333 0.111111
  vertex 0.555556 0.333333 -0.111111
  vertex 0.555556 0.555556 -0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.555556 0.333333 -0.111111
  vertex 0.555556 0.333333 0.111111
  vertex 0.333333 0.333333 0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.333333 0.333333 0.111111
  vertex 0.333333 0.333333 -0.111111
  vertex 0.555556 0.333333 -0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.333333 0.555556 0.111111
  vertex 0.555556 0.555556 0.111111
  vertex 0.555556 0.555556 -0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.555556 0.555556 -0.111111
  vertex 0.333333 0.555556 -0.111111
  vertex 0.333333 0.555556 0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 0.333333 0.333333
  vertex 0.333333 0.555556 0.333333
  vertex 0.333333 0.555556 0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 0.555556 0.111111
  vertex 0.333333 0.333333 0.111111
  vertex 0.333333 0.333333 0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.555556 0.333333 0.111111
  vertex 0.555556 0.333333 0.333333
  vertex 0.333333 0.333333 0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.333333 0.333333 0.333333
  vertex 0.333333 0.333333 0.111111
  vertex 0.555556 0.333333 0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 0.555556 -0.111111
  vertex 0.333333 0.777778 -0.111111
  vertex 0.333333 0.777778 -0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 0.777778 -0.333333
  vertex 0.333333 0.555556 -0.333333
  vertex 0.333333 0.555556 -0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 0.777778 -0.333333
  vertex 0.555556 0.777778 -0.111111
  vertex 0.555556 0.555556 -0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 0.555556 -0.111111
  vertex 0.555556 0.555556 -0.333333
  vertex 0.555556 0.777778 -0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.555556 0.555556 -0.111111
  vertex 0.555556 0.777778 -0.111111
  vertex 0.333333 0.777778 -0.111111
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.333333 0.777778 -0.111111
  vertex 0.333333 0.555556 -0.111111
  vertex 0.555556 0.555556 -0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 0.555556 0.333333
  vertex 0.333333 0.777778 0.333333
  vertex 0.333333 0.777778 0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 0.777778 0.111111
  vertex 0.333333 0.555556 0.111111
  vertex 0.333333 0.555556 0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 0.777778 0.111111
  vertex 0.555556 0.777778 0.333333
  vertex 0.555556 0.555556 0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 0.555556 0.333333
  vertex 0.555556 0.555556 0.111111
  vertex 0.555556 0.777778 0.111111
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.333333 0.777778 0.111111
  vertex 0.555556 0.777778 0.111111
  vertex 0.555556 0.555556 0.111111
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.555556 0.555556 0.111111
  vertex 0.333333 0.555556 0.111111
  vertex 0.333333 0.777778 0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 0.777778 -0.111111
  vertex 0.333333 1 -0.111111
  vertex 0.333333 1 -0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 1 -0.333333
  vertex 0.333333 0.777778 -0.333333
  vertex 0.333333 0.777778 -0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.333333 1 -0.111111
  vertex 0.555556 1 -0.111111
  vertex 0.555556 1 -0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.555556 1 -0.333333
  vertex 0.333333 1 -0.333333
  vertex 0.333333 1 -0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 0.777778 0.111111
  vertex 0.333333 1 0.111111
  vertex 0.333333 1 -0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 1 -0.111111
  vertex 0.333333 0.777778 -0.111111
  vertex 0.333333 0.777778 0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 1 -0.111111
  vertex 0.555556 1 0.111111
  vertex 0.555556 0.777778 0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 0.777778 0.111111
  vertex 0.555556 0.777778 -0.111111
  vertex 0.555556 1 -0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.555556 0.777778 -0.111111
  vertex 0.555556 0.777778 0.111111
  vertex 0.333333 0.777778 0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.333333 0.777778 0.111111
  vertex 0.333333 0.777778 -0.111111
  vertex 0.555556 0.777778 -0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.333333 1 0.111111
  vertex 0.555556 1 0.111111
  vertex 0.555556 1 -0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.555556 1 -0.111111
  vertex 0.333333 1 -0.111111
  vertex 0.333333 1 0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 0.777778 0.333333
  vertex 0.333333 1 0.333333
  vertex 0.333333 1 0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.333333 1 0.111111
  vertex 0.333333 0.777778 0.111111
  vertex 0.333333 0.777778 0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.333333 1 0.333333
  vertex 0.555556 1 0.333333
  vertex 0.555556 1 0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.555556 1 0.111111
  vertex 0.333333 1 0.111111
  vertex 0.333333 1 0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.777778 0.333333 -0.333333
  vertex 0.777778 0.333333 -0.111111
  vertex 0.555556 0.333333 -0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.555556 0.333333 -0.111111
  vertex 0.555556 0.333333 -0.333333
  vertex 0.777778 0.333333 -0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.555556 0.555556 -0.111111
  vertex 0.777778 0.555556 -0.111111
  vertex 0.777778 0.555556 -0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.777778 0.555556 -0.333333
  vertex 0.555556 0.555556 -0.333333
  vertex 0.555556 0.555556 -0.111111
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.777778 0.333333 -0.111111
  vertex 0.777778 0.555556 -0.111111
  vertex 0.555556 0.555556 -0.111111
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.555556 0.555556 -0.111111
  vertex 0.555556 0.333333 -0.111111
  vertex 0.777778 0.333333 -0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.777778 0.333333 0.111111
  vertex 0.777778 0.333333 0.333333
  vertex 0.555556 0.333333 0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.555556 0.333333 0.333333
  vertex 0.555556 0.333333 0.111111
  vertex 0.777778 0.333333 0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.555556 0.555556 0.333333
  vertex 0.777778 0.555556 0.333333
  vertex 0.777778 0.555556 0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.777778 0.555556 0.111111
  vertex 0.555556 0.555556 0.111111
  vertex 0.555556 0.555556 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.555556 0.555556 0.111111
  vertex 0.777778 0.555556 0.111111
  vertex 0.777778 0.333333 0.111111
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.777778 0.333333 0.111111
  vertex 0.555556 0.333333 0.111111
  vertex 0.555556 0.555556 0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.777778 0.777778 -0.333333
  vertex 0.777778 0.777778 -0.111111
  vertex 0.555556 0.777778 -0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.555556 0.777778 -0.111111
  vertex 0.555556 0.777778 -0.333333
  vertex 0.777778 0.777778 -0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.555556 1 -0.111111
  vertex 0.777778 1 -0.111111
  vertex 0.777778 1 -0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.777778 1 -0.333333
  vertex 0.555556 1 -0.333333
  vertex 0.555556 1 -0.111111
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.777778 0.777778 -0.111111
  vertex 0.777778 1 -0.111111
  vertex 0.555556 1 -0.111111
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.555556 1 -0.111111
  vertex 0.555556 0.777778 -0.111111
  vertex 0.777778 0.777778 -0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.777778 0.777778 0.111111
  vertex 0.777778 0.777778 0.333333
  vertex 0.555556 0.777778 0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.555556 0.777778 0.333333
  vertex 0.555556 0.777778 0.111111
  vertex 0.777778 0.777778 0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.555556 1 0.333333
  vertex 0.777778 1 0.333333
  vertex 0.777778 1 0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.777778 1 0.111111
  vertex 0.555556 1 0.111111
  vertex 0.555556 1 0.333333
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.555556 1 0.111111
  vertex 0.777778 1 0.111111
  vertex 0.777778 0.777778 0.111111
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.777778 0.777778 0.111111
  vertex 0.555556 0.777778 0.111111
  vertex 0.555556 1 0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.555556 -0.333333
  vertex 1 0.555556 -0.111111
  vertex 1 0.333333 -0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.333333 -0.111111
  vertex 1 0.333333 -0.333333
  vertex 1 0.555556 -0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 1 0.333333 -0.333333
  vertex 1 0.333333 -0.111111
  vertex 0.777778 0.333333 -0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.777778 0.333333 -0.111111
  vertex 0.777778 0.333333 -0.333333
  vertex 1 0.333333 -0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 0.333333 0.111111
  vertex 0.777778 0.555556 0.111111
  vertex 0.777778 0.555556 -0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 0.555556 -0.111111
  vertex 0.777778 0.333333 -0.111111
  vertex 0.777778 0.333333 0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.555556 -0.111111
  vertex 1 0.555556 0.111111
  vertex 1 0.333333 0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.333333 0.111111
  vertex 1 0.333333 -0.111111
  vertex 1 0.555556 -0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 1 0.333333 -0.111111
  vertex 1 0.333333 0.111111
  vertex 0.777778 0.333333 0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.777778 0.333333 0.111111
  vertex 0.777778 0.333333 -0.111111
  vertex 1 0.333333 -0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.777778 0.555556 0.111111
  vertex 1 0.555556 0.111111
  vertex 1 0.555556 -0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 1 0.555556 -0.111111
  vertex 0.777778 0.555556 -0.111111
  vertex 0.777778 0.555556 0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.555556 0.111111
  vertex 1 0.555556 0.333333
  vertex 1 0.333333 0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.333333 0.333333
  vertex 1 0.333333 0.111111
  vertex 1 0.555556 0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 1 0.333333 0.111111
  vertex 1 0.333333 0.333333
  vertex 0.777778 0.333333 0.333333
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.777778 0.333333 0.333333
  vertex 0.777778 0.333333 0.111111
  vertex 1 0.333333 0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 0.555556 -0.111111
  vertex 0.777778 0.777778 -0.111111
  vertex 0.777778 0.777778 -0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 0.777778 -0.333333
  vertex 0.777778 0.555556 -0.333333
  vertex 0.777778 0.555556 -0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.777778 -0.333333
  vertex 1 0.777778 -0.111111
  vertex 1 0.555556 -0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.555556 -0.111111
  vertex 1 0.555556 -0.333333
  vertex 1 0.777778 -0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 1 0.555556 -0.111111
  vertex 1 0.777778 -0.111111
  vertex 0.777778 0.777778 -0.111111
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.777778 0.777778 -0.111111
  vertex 0.777778 0.555556 -0.111111
  vertex 1 0.555556 -0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 0.555556 0.333333
  vertex 0.777778 0.777778 0.333333
  vertex 0.777778 0.777778 0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 0.777778 0.111111
  vertex 0.777778 0.555556 0.111111
  vertex 0.777778 0.555556 0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.777778 0.111111
  vertex 1 0.777778 0.333333
  vertex 1 0.555556 0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.555556 0.333333
  vertex 1 0.555556 0.111111
  vertex 1 0.777778 0.111111
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.777778 0.777778 0.111111
  vertex 1 0.777778 0.111111
  vertex 1 0.555556 0.111111
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 1 0.555556 0.111111
  vertex 0.777778 0.555556 0.111111
  vertex 0.777778 0.777778 0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 1 -0.333333
  vertex 1 1 -0.111111
  vertex 1 0.777778 -0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.777778 -0.111111
  vertex 1 0.777778 -0.333333
  vertex 1 1 -0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.777778 1 -0.111111
  vertex 1 1 -0.111111
  vertex 1 1 -0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 1 1 -0.333333
  vertex 0.777778 1 -0.333333
  vertex 0.777778 1 -0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 0.777778 0.111111
  vertex 0.777778 1 0.111111
  vertex 0.777778 1 -0.111111
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 1 -0.111111
  vertex 0.777778 0.777778 -0.111111
  vertex 0.777778 0.777778 0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 1 -0.111111
  vertex 1 1 0.111111
  vertex 1 0.777778 0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.777778 0.111111
  vertex 1 0.777778 -0.111111
  vertex 1 1 -0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 1 0.777778 -0.111111
  vertex 1 0.777778 0.111111
  vertex 0.777778 0.777778 0.111111
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.777778 0.777778 0.111111
  vertex 0.777778 0.777778 -0.111111
  vertex 1 0.777778 -0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.777778 1 0.111111
  vertex 1 1 0.111111
  vertex 1 1 -0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 1 1 -0.111111
  vertex 0.777778 1 -0.111111
  vertex 0.777778 1 0.111111
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 1 0.111111
  vertex 1 1 0.333333
  vertex 1 0.777778 0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.777778 0.333333
  vertex 1 0.777778 0.111111
  vertex 1 1 0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.777778 1 0.333333
  vertex 1 1 0.333333
  vertex 1 1 0.111111
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 1 1 0.111111
  vertex 0.777778 1 0.111111
  vertex 0.777778 1 0.333333
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 0.555556 0.555556
  vertex 0.555556 0.555556 0.777778
  vertex 0.555556 0.333333 0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 0.333333 0.777778
  vertex 0.555556 0.333333 0.555556
  vertex 0.555556 0.555556 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.333333 0.555556 0.777778
  vertex 0.555556 0.555556 0.777778
  vertex 0.555556 0.555556 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.555556 0.555556 0.555556
  vertex 0.333333 0.555556 0.555556
  vertex 0.333333 0.555556 0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.555556 0.333333 1
  vertex 0.555556 0.555556 1
  vertex 0.333333 0.555556 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.333333 0.555556 1
  vertex 0.333333 0.333333 1
  vertex 0.555556 0.333333 1
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 0.777778 0.333333
  vertex 0.555556 0.777778 0.555556
  vertex 0.555556 0.555556 0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 0.555556 0.555556
  vertex 0.555556 0.555556 0.333333
  vertex 0.555556 0.777778 0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.555556 0.555556 0.555556
  vertex 0.555556 0.777778 0.555556
  vertex 0.333333 0.777778 0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.333333 0.777778 0.555556
  vertex 0.333333 0.555556 0.555556
  vertex 0.555556 0.555556 0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 0.777778 0.777778
  vertex 0.555556 0.777778 1
  vertex 0.555556 0.555556 1
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 0.555556 1
  vertex 0.555556 0.555556 0.777778
  vertex 0.555556 0.777778 0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.333333 0.777778 0.777778
  vertex 0.555556 0.777778 0.777778
  vertex 0.555556 0.555556 0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.555556 0.555556 0.777778
  vertex 0.333333 0.555556 0.777778
  vertex 0.333333 0.777778 0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.555556 0.555556 1
  vertex 0.555556 0.777778 1
  vertex 0.333333 0.777778 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.333333 0.777778 1
  vertex 0.333333 0.555556 1
  vertex 0.555556 0.555556 1
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.333333 1 0.555556
  vertex 0.555556 1 0.555556
  vertex 0.555556 1 0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.555556 1 0.333333
  vertex 0.333333 1 0.333333
  vertex 0.333333 1 0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 1 0.555556
  vertex 0.555556 1 0.777778
  vertex 0.555556 0.777778 0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 0.555556 0.777778 0.777778
  vertex 0.555556 0.777778 0.555556
  vertex 0.555556 1 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.555556 0.777778 0.555556
  vertex 0.555556 0.777778 0.777778
  vertex 0.333333 0.777778 0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.333333 0.777778 0.777778
  vertex 0.333333 0.777778 0.555556
  vertex 0.555556 0.777778 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.333333 1 0.777778
  vertex 0.555556 1 0.777778
  vertex 0.555556 1 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.555556 1 0.555556
  vertex 0.333333 1 0.555556
  vertex 0.333333 1 0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.333333 1 1
  vertex 0.555556 1 1
  vertex 0.555556 1 0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.555556 1 0.777778
  vertex 0.333333 1 0.777778
  vertex 0.333333 1 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.555556 0.777778 1
  vertex 0.555556 1 1
  vertex 0.333333 1 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.333333 1 1
  vertex 0.333333 0.777778 1
  vertex 0.555556 0.777778 1
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.555556 0.555556 0.555556
  vertex 0.777778 0.555556 0.555556
  vertex 0.777778 0.555556 0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.777778 0.555556 0.333333
  vertex 0.555556 0.555556 0.333333
  vertex 0.555556 0.555556 0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.777778 0.333333 0.555556
  vertex 0.777778 0.555556 0.555556
  vertex 0.555556 0.555556 0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.555556 0.555556 0.555556
  vertex 0.555556 0.333333 0.555556
  vertex 0.777778 0.333333 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.555556 0.555556 1
  vertex 0.777778 0.555556 1
  vertex 0.777778 0.555556 0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.777778 0.555556 0.777778
  vertex 0.555556 0.555556 0.777778
  vertex 0.555556 0.555556 1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.555556 0.555556 0.777778
  vertex 0.777778 0.555556 0.777778
  vertex 0.777778 0.333333 0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.777778 0.333333 0.777778
  vertex 0.555556 0.333333 0.777778
  vertex 0.555556 0.555556 0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.777778 0.333333 1
  vertex 0.777778 0.555556 1
  vertex 0.555556 0.555556 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.555556 0.555556 1
  vertex 0.555556 0.333333 1
  vertex 0.777778 0.333333 1
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.777778 0.777778 0.333333
  vertex 0.777778 0.777778 0.555556
  vertex 0.555556 0.777778 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.555556 0.777778 0.555556
  vertex 0.555556 0.777778 0.333333
  vertex 0.777778 0.777778 0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.555556 1 0.555556
  vertex 0.777778 1 0.555556
  vertex 0.777778 1 0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.777778 1 0.333333
  vertex 0.555556 1 0.333333
  vertex 0.555556 1 0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.777778 0.777778 0.555556
  vertex 0.777778 1 0.555556
  vertex 0.555556 1 0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.555556 1 0.555556
  vertex 0.555556 0.777778 0.555556
  vertex 0.777778 0.777778 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.777778 0.777778 0.777778
  vertex 0.777778 0.777778 1
  vertex 0.555556 0.777778 1
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.555556 0.777778 1
  vertex 0.555556 0.777778 0.777778
  vertex 0.777778 0.777778 0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.555556 1 1
  vertex 0.777778 1 1
  vertex 0.777778 1 0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.777778 1 0.777778
  vertex 0.555556 1 0.777778
  vertex 0.555556 1 1
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.555556 1 0.777778
  vertex 0.777778 1 0.777778
  vertex 0.777778 0.777778 0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.777778 0.777778 0.777778
  vertex 0.555556 0.777778 0.777778
  vertex 0.555556 1 0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.777778 0.777778 1
  vertex 0.777778 1 1
  vertex 0.555556 1 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.555556 1 1
  vertex 0.555556 0.777778 1
  vertex 0.777778 0.777778 1
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.555556 0.333333
  vertex 1 0.555556 0.555556
  vertex 1 0.333333 0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.333333 0.555556
  vertex 1 0.333333 0.333333
  vertex 1 0.555556 0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 0.333333 0.777778
  vertex 0.777778 0.555556 0.777778
  vertex 0.777778 0.555556 0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 0.555556 0.555556
  vertex 0.777778 0.333333 0.555556
  vertex 0.777778 0.333333 0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.555556 0.555556
  vertex 1 0.555556 0.777778
  vertex 1 0.333333 0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.333333 0.777778
  vertex 1 0.333333 0.555556
  vertex 1 0.555556 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.777778 0.555556 0.777778
  vertex 1 0.555556 0.777778
  vertex 1 0.555556 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 1 0.555556 0.555556
  vertex 0.777778 0.555556 0.555556
  vertex 0.777778 0.555556 0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.555556 0.777778
  vertex 1 0.555556 1
  vertex 1 0.333333 1
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.333333 1
  vertex 1 0.333333 0.777778
  vertex 1 0.555556 0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 1 0.333333 1
  vertex 1 0.555556 1
  vertex 0.777778 0.555556 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.777778 0.555556 1
  vertex 0.777778 0.333333 1
  vertex 1 0.333333 1
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 0.555556 0.555556
  vertex 0.777778 0.777778 0.555556
  vertex 0.777778 0.777778 0.333333
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 0.777778 0.333333
  vertex 0.777778 0.555556 0.333333
  vertex 0.777778 0.555556 0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.777778 0.333333
  vertex 1 0.777778 0.555556
  vertex 1 0.555556 0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.555556 0.555556
  vertex 1 0.555556 0.333333
  vertex 1 0.777778 0.333333
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 1 0.555556 0.555556
  vertex 1 0.777778 0.555556
  vertex 0.777778 0.777778 0.555556
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.777778 0.777778 0.555556
  vertex 0.777778 0.555556 0.555556
  vertex 1 0.555556 0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 0.555556 1
  vertex 0.777778 0.777778 1
  vertex 0.777778 0.777778 0.777778
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 0.777778 0.777778
  vertex 0.777778 0.555556 0.777778
  vertex 0.777778 0.555556 1
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.777778 0.777778
  vertex 1 0.777778 1
  vertex 1 0.555556 1
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.555556 1
  vertex 1 0.555556 0.777778
  vertex 1 0.777778 0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 0.777778 0.777778 0.777778
  vertex 1 0.777778 0.777778
  vertex 1 0.555556 0.777778
  endloop
 endfacet

 facet normal 0 0 -1
  outer loop
  vertex 1 0.555556 0.777778
  vertex 0.777778 0.555556 0.777778
  vertex 0.777778 0.777778 0.777778
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 1 0.555556 1
  vertex 1 0.777778 1
  vertex 0.777778 0.777778 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.777778 0.777778 1
  vertex 0.777778 0.555556 1
  vertex 1 0.555556 1
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 1 0.333333
  vertex 1 1 0.555556
  vertex 1 0.777778 0.555556
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.777778 0.555556
  vertex 1 0.777778 0.333333
  vertex 1 1 0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.777778 1 0.555556
  vertex 1 1 0.555556
  vertex 1 1 0.333333
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 1 1 0.333333
  vertex 0.777778 1 0.333333
  vertex 0.777778 1 0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 0.777778 0.777778
  vertex 0.777778 1 0.777778
  vertex 0.777778 1 0.555556
  endloop
 endfacet

 facet normal -1 0 0
  outer loop
  vertex 0.777778 1 0.555556
  vertex 0.777778 0.777778 0.555556
  vertex 0.777778 0.777778 0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 1 0.555556
  vertex 1 1 0.777778
  vertex 1 0.777778 0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.777778 0.777778
  vertex 1 0.777778 0.555556
  vertex 1 1 0.555556
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 1 0.777778 0.555556
  vertex 1 0.777778 0.777778
  vertex 0.777778 0.777778 0.777778
  endloop
 endfacet

 facet normal 0 -1 0
  outer loop
  vertex 0.777778 0.777778 0.777778
  vertex 0.777778 0.777778 0.555556
  vertex 1 0.777778 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.777778 1 0.777778
  vertex 1 1 0.777778
  vertex 1 1 0.555556
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 1 1 0.555556
  vertex 0.777778 1 0.555556
  vertex 0.777778 1 0.777778
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 1 0.777778
  vertex 1 1 1
  vertex 1 0.777778 1
  endloop
 endfacet

 facet normal 1 0 0
  outer loop
  vertex 1 0.777778 1
  vertex 1 0.777778 0.777778
  vertex 1 1 0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 0.777778 1 1
  vertex 1 1 1
  vertex 1 1 0.777778
  endloop
 endfacet

 facet normal 0 1 0
  outer loop
  vertex 1 1 0.777778
  vertex 0.777778 1 0.777778
  vertex 0.777778 1 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 1 0.777778 1
  vertex 1 1 1
  vertex 0.777778 1 1
  endloop
 endfacet

 facet normal 0 0 1
  outer loop
  vertex 0.777778 1 1
  vertex 0.777778 0.777778 1
  vertex 1 0.777778 1
  endloop
 endfacet

endsolid AssimpScene
```




<br><br>






<br><br><!--END OF PAGE PADDING -->
<hr><!-- BOTTOM LINE (END OF PAGE) -->
<a name="idend"></a><!-- END OF PAGE IDENTIFIER -->