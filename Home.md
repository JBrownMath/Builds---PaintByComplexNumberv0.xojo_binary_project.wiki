Welcome to the Builds---PaintByComplexNumberv0.xojo_binary_project wiki!
\Author{Jeff Brown}
\date{October 31, 2016}
\title{Paint By Complex Number}

\maketitle\begin{abstract}{The App is a multimedia intro to complex numbers, polynomials and elementary functions using sound and graphics, with minimal use of symbols.  It is so easy to use that the below need not be read, and may be unreadable unless you are a math major.  If you can get past the symbols on the screen, then you may not need to know any math at all.}\end{abstract}

The App is a graphing calculator for polynomials of degree $\leq 5$ and for elementary functions with complex numbers in the domain and the range.  The range is a color wheel.  The domain is drawn according to the rule that the color of the source point of the polynomial matches the color of the target point.  Similarly for elementary functions.  See for example \cite{hue}.

The mouse click does its own source-image matching, in magenta for the polynomial source and in cyan for the elementary function source.   A click in the target is in orange, and a click on draw polynomial or on draw function draws the preimage orange points, in the respective sources.  All these points are solved for in the lower left of the screen.  Occassionally, a solution point is ommitted, or too many are reported.  This is because they are too close together, or too large.

Recall that a complex number consists of a real amplitude $A$ and an angle between 0 and $2\pi$ in radians.  
Let $T$ be a max frequency that will be recognized.  Identify the amplitude $A$ and frequency $\nu$ of a note sound with a complex number of amplitude $A$ and phase angle $2\pi\nu/T$.  The mouse click point, considered as a complex number, is played as a note sound using QuickTime Player.

Sliders are aligned near the top of the Screen to act as ``symbolic" coefficients of the polynomial of degree $\leq 5$.  The initial monic monomial of degree one is drawn to start with.

Note:  The coefficient of ``q" needs to be clicked on an intermediate value in order for it to be then set to 0.  This is a mini bug.

The sliders, i.e., coefficients, are rescaled between 0 and 2 by clicking the Normalize slider.

There is an unrealized potential here:  Uploading a song and playing it as a graphical representation.  The code is partly here and is documented at the beginning of MainCanvas Open.  We ran out of time to learn the intricacies of uploading sound files.

There are four sliders in the lower left that act as zoom-in zoom-out controls.
\begin{thebibliography}  {100}
\bibitem{hue} Domain coloring on Wikipedia.

\end{thebibliography}