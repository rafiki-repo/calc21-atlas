---
type: resource
status: draft
updated: 2026-12-19
last_checked: 2026-12-19
cost: mostly free; one commercial book
tags: [programming, julia, python, jupyter, sympy, computation]
sources: [jverzani.github.io, github.com, mth229.github.io, sean-fitzpatrick.github.io, raymondtana.github.io, nostarch.com, csi.cuny.edu]
---

# Calculus with Code

**Hook:** A limit is a number you creep up on. Type a loop that creeps up on it and watch the digits settle. These resources teach calculus with a programming language open beside the textbook.

## Why do it this way

Code makes the **numerical and graphical** sides of calculus hands-on: shrink *h* in a difference quotient and watch the slope converge, add more rectangles to a Riemann sum, step through Euler's method one line at a time. A symbolic library (SymPy in Python, Symbolics.jl in Julia) handles the algebra, so the question shifts from "can I compute it?" to "do I believe it?" See [[Graphing and Computer Algebra Tools]] for point-and-click alternatives.

## The shelf

| Resource | Language | What it is | Cost / license |
|---|---|---|---|
| **[Calculus with Julia](https://jverzani.github.io/CalculusWithJuliaNotes.jl)** | Julia | Covers the most ground of the free options here: from "calculator to computer" through limits, derivatives, integrals, ODEs, and vector calculus (Green's, Stokes', divergence theorem). Self-graded questions end each section; PDF available | Free; source code under the MIT license on [GitHub](https://github.com/jverzani/CalculusWithJuliaNotes.jl) |
| **[MTH229 with Julia](https://mth229.github.io)** | Julia | Lab notes for the College of Staten Island's computing companion to first-semester calculus: zeros, limits, Newton's method, extrema, numeric integration, plus WeBWorK questions and projects | Free; no license stated |
| **[Jupyter Labs for Lethbridge Calculus](https://sean-fitzpatrick.github.io/CalcLabs/intro.html)** | Python | University of Lethbridge lab manual by Sean Fitzpatrick (with Raheem Mir), © 2024: Calc 1 labs on limits, derivatives, Riemann sums, Taylor polynomials; Calc 2 on partial fractions, arc length, differential equations, polar curves. The author cheerfully admits to "no background in coding" | Free; no license stated |
| **[Calculus-with-Jupyter](https://raymondtana.github.io/projects/pages/Calculus_with_Jupyter.html)** (Penn State) | Python | Jupyter Book [companion site](https://28left.github.io/110jupyter/intro.html) for MATH 110, Techniques of Calculus I (business-style calculus), with regenerating question banks; piloted in multiple sections since fall 2021, per developer Raymond Tana | Free to read; "not licensed for resale" |
| ***Learn Calculus with Python*** by Nick McIntyre (No Starch Press, Nov 2026) | Python | A 400-page book that starts with turtle graphics and runs through the Fundamental Theorem to chaos, neural networks, and Fourier transforms; 200+ exercises. The publisher says its notebooks run in the browser with no install | Commercial ($49.99 print, $39.99 ebook) |

**Who wrote Calculus with Julia:** John Verzani, a professor of mathematics at CUNY's College of Staten Island (per the CSI directory). The notes are a Quarto book, version 0.27 as of August 2026.

## Good for / not good for

- **Good for:** students who already code (or want to), instructors building a lab section, and anyone who learns by poking at numbers.
- **Not good for:** learning to code from scratch *and* calculus at once without support. Several of these are course companions that assume a classroom around them. Most also don't state an open license, so reuse terms are unclear.

## Next stop

- [[Graphing and Computer Algebra Tools]]: the no-code route (Desmos, GeoGebra, Wolfram|Alpha, and SymPy itself)
- [[Discrete Calculus]]: the calculus of sums, natural territory for a loop
- [[Free Calculus Textbooks]]: a text to read alongside the code
- [[Backpropagation and the Chain Rule]]: where coded derivatives went big
- [[Resources]]

## Sources (checked 2026-12-19)

- Verzani, *Calculus with Julia* (site and GitHub repository); CSI campus directory entry for John Verzani
- MTH229 with Julia (CSI Math department)
- Fitzpatrick, *Jupyter Labs for Lethbridge Calculus*
- Tana, "Calculus-with-Jupyter" project page; Penn State Math 110 companion site
- No Starch Press, *Learn Calculus with Python* book page
