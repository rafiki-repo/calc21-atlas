---
type: glossary
status: draft
updated: 2027-01-02
sources: unverified-seed
---

# Glossary

Plain-language definitions. Link to a term from any note with `[[Glossary#Term]]`. Back to [[Home]].

*(Keep entries to 1-3 sentences. Add alphabetically. Link to a fuller note in [[Concepts]] where one exists.)*

## A

### Accumulation function
A function that gives the running total of a quantity, such as the area under a rate curve from a fixed start up to *x*. The [[Fundamental Theorem of Calculus]] says its derivative is the rate you started with. [[David Bressoud]] argues that accumulation, not limits, is the historical starting point of calculus.

### Almost everywhere
True at every point except for a set of total length zero. Such a set can still be infinite: the fractions, for example. See [[Do Fourier Series Converge]].

### Antiderivative
A function whose derivative is the one you started with. Not unique: adding a constant gives another. See [[Fundamental Theorem of Calculus]].

### Autoformalization
Using AI to translate ordinary written math into a formal language that a [[Glossary#Proof assistant|proof assistant]] can check. See [[Proof Assistants and Lean]].

### Automatic differentiation
A way for a computer to get exact derivatives of a program by applying the chain rule to each step, rather than by approximating slopes. It is how neural networks are trained. See [[Backpropagation and the Chain Rule]] and [[Physics-Informed Neural Networks]].

## B

### Benchmark
In AI, a fixed set of test problems with known answers, used to score and compare models. A model can score well by recognizing familiar problems, so newer benchmarks change the numbers and symbols to test understanding; see [[Calculus and AI]].

### Brachistochrone
The curve of fastest descent between two points under gravity: an upside-down cycloid. Finding it was Johann Bernoulli's 1696 challenge. See [[Brachistochrone]].

### Brownian motion
The random, jittery path of a small particle knocked about by molecules, and the mathematical model of it. The path is continuous but has no slope anywhere. See [[Stochastic Calculus]].

## C

### Calculus of variations
The branch of calculus that looks for the *function* (a curve, a surface, a shape) that makes some total as small or large as possible, such as the shortest path or the lowest-energy shape. Its equations are differential equations. It grew out of the [[Brachistochrone]] problem. See [[Cristiana De Filippis]].

### Cauchy horizon
In general relativity, a boundary inside some black holes past which Einstein's equations no longer fix a single future from the starting data. Whether real black holes keep one is the question of [[Strong Cosmic Censorship]].

### Cauchy sequence
A sequence whose terms get, and stay, as close to each other as you like. In the real numbers, every such sequence converges. Bolzano described the idea in 1817, Cauchy in 1821; see [[Cauchy and Bolzano]].

### Cavalieri's principle
If two solids have the same height and every matching horizontal slice has the same area, they have the same volume (and likewise for areas, with lines). Named for Bonaventura Cavalieri (1635); see [[Cavalieri and Fermat]], and the [[Napkin Ring Problem]] for a surprise it explains.

### Chain rule
The rule for differentiating a function inside another function: multiply the rates of change of each link in the chain. It is the engine of neural-network training; see [[Backpropagation and the Chain Rule]].

### Complex analysis
Calculus with complex numbers (numbers like 3 + 2*i*, where *i*² = −1). Being differentiable there is a much stronger demand than on the real line, so such functions are rigid and well behaved, which makes them powerful tools elsewhere. See [[Alex Cohen]].

### Computer algebra system (CAS)
Software that manipulates symbols, returning exact derivatives, integrals, and limits rather than decimals. Examples include SageMath, SymPy, and the engine behind Wolfram|Alpha. See [[Graphing and Computer Algebra Tools]].

### Continuity
A function is continuous if you can draw its graph without lifting your pencil: small changes in the input cause only small changes in the output.

### Convergence
A sequence or series *converges* if it settles toward a single finite value. If it doesn't, it *diverges*. See [[Basel Problem]].

### Convex integration
A way to build rough solutions of an equation: start with something that falls short, then add finer and finer ripples until, in the limit, the equation holds. It grew out of Nash's 1954 work on crumpled surfaces, and it now builds strange fluid flows. See [[Camillo De Lellis]].

### Convolution
A way of blending two functions by sliding one across the other and adding up the overlap, a kind of moving average. It explains why the [[Borwein Integrals]] pattern breaks.

### Corequisite course
A support class taken *at the same time* as the main course, instead of a prerequisite taken before it. California's community colleges pair Calculus I with one so students can skip precalculus; see [[Straight Into Calculus]].

### Counterexample
A single specific case that shows a general claim is false. One is enough. See [[Jacobian Conjecture]].

### Critical point
A point where the derivative is zero (or does not exist): a flat spot on the graph, where maxima and minima hide. How far a polynomial's critical points can be from its roots is the [[Sendov Conjecture]].

### Cycloid
The curve traced by a point on the rim of a wheel rolling along a straight line. Turned upside down, it is the fastest slide between two points, and a bead on it reaches the bottom in the same time wherever it starts. See [[Brachistochrone]].

## D

### Derivative
The instantaneous rate of change of a function; the slope of its graph at a point.

### DFW rate
The share of students in a course who earn a D, fail (F), or withdraw (W). Math departments use it as a rough gauge of a gateway course; one national study found about 25% for Calculus I at doctoral universities. See [[Leaving STEM After Calculus]].

### Differentiable
A function is differentiable at a point if it has a well-defined slope (derivative) there. Differentiable functions are always continuous, but not the reverse: see [[Weierstrass Function]], continuous everywhere and differentiable nowhere.

### Differential equation
An equation involving a function and its derivatives. Solving it means finding the function. Everyday examples: [[SIR Epidemic Model]], [[Weather Forecasting]]. See [[Navier-Stokes Smoothness Problem]] for a famous case, and a contested 2026 claim.

### Dispersive equation
A wave equation in which waves of different frequencies travel at different speeds, so a bump spreads out over time. In *nonlinear* dispersive equations the spreading competes with effects that pull waves together, which can produce solitary waves that keep their shape. See [[Carlos Kenig]].

### Divided difference
The slope of the chord between two points on a graph: (*f*(*b*) − *f*(*a*)) / (*b* − *a*). The derivative is its limit as the points merge, and the [[Glossary#Mean value theorem|mean value theorem]] says some tangent matches it. Bounding it by nearby slopes is the [[Smale Mean Value Problem]].

### Dual number
A number of the form *a* + *bε*, where *ε* is not zero but *ε*² is. Put *a* + *ε* into a polynomial and the coefficient of *ε* is the derivative at *a*. Used in [[#Automatic differentiation|automatic differentiation]]. See [[Smooth Infinitesimal Analysis]].

## E

### Early transcendentals
A textbook ordering that introduces *e*ˣ and ln *x* near the start, before integrals. "Late transcendentals" books wait, so that ln *x* can be defined as the area under 1/*t* from 1 to *x*. See [[James Stewart]].

### Effect size
How big a difference a treatment makes, often given in **standard deviations** so studies on different scales can be compared. For example, an effect of −0.37 SD on grades means the average student with the treatment landed about a third of a standard deviation below the average student without it. See [[AI Tutors in Math Class]].

### Eigenvalue
A special value of a parameter at which an equation has a nonzero solution that it otherwise lacks. In [[Euler Buckling]], the loads at which a pushed column can bend are eigenvalues; the smallest one is the critical load. For a matrix, an *eigenvector* is a nonzero vector the matrix only stretches (by the eigenvalue), without turning it; in infinite dimensions such vectors can vanish, which is where the [[Invariant Subspace Problem]] starts.

### Elastica
The curve a thin, springy rod takes when it is bent: Latin for a thin elastic strip. Jacob Bernoulli posed the problem in 1691, and Euler classified all nine shapes in 1744, getting the column-buckling load along the way. See [[Euler Buckling]].

### Elementary function
A function built from *x* and constants using arithmetic, roots, exponentials, logarithms, and trigonometric functions and their inverses, in any combination. The derivative of one is always another; the antiderivative often is not. See [[Integrals With No Formula]].

### Error function (erf)
erf(*x*) = (2/√π) ∫₀ˣ *e*^(−*t*²) d*t*: the area under a bell curve, scaled so that it approaches 1. A [[Glossary#Special function|special function]], given a name because the integral has no elementary formula. See [[Integrals With No Formula]].

### Euler's constant
The number γ ≈ 0.5772, the limit of (1 + 1/2 + ... + 1/n) − ln n. Nobody knows whether it is irrational. See [[Irrationality of Zeta Values]].

### Exponential decay
Shrinking by the same *fraction* in each equal time step, as in *y* = *y*₀*e*^(−*kt*), the solution of *dy*/*dt* = −*ky*. The time to halve, ln 2 / *k*, never changes. See [[Pharmacokinetics]].

### Extreme value theorem
If a function is [[Glossary#Continuity|continuous]] on a closed interval [a, b], it reaches a largest and a smallest value somewhere on that interval. Drop "closed" or "continuous" and it can fail. See [[AP Calculus]], whose syllabus reworded it for Fall 2026.

## F

### Feedback
Using a system's own output to adjust its input: measure the error, then correct it. A thermostat is the everyday example. See [[PID Controller]].

### Finite difference
The change in a function over a fixed step instead of an infinitely small one: *f*(*x* + 1) − *f*(*x*). It is the discrete cousin of the derivative. See [[Discrete Calculus]].

### Fluxion
Newton's word for a derivative: the rate ("speed") at which a flowing quantity, a *fluent*, changes. Written with a dot over the letter, still used in physics for time derivatives. Berkeley mocked fluxions in 1734; see [[Berkeley and The Analyst]].

### Formal proof
A proof written in a precise language in which software can check every step. See [[Proof Assistants and Lean]].

### Fourier analysis
Breaking a complicated signal or function into a sum of simple waves (sines and cosines), then studying it piece by piece. The wider field is called *harmonic analysis*. See [[Kakeya Conjecture]].

### Fourier series
Writing a periodic function as an infinite sum of sines and cosines. Whether that sum actually adds back up to the function, point by point, was a 150-year puzzle that Carleson settled in 1966 ("almost everywhere"). See [[Do Fourier Series Converge]].

### Fractional derivative
A derivative of non-whole order, such as a half derivative: do it twice and you get the ordinary derivative. Unlike the ordinary kind, it depends on the function's whole history back to a starting point. See [[Fractional Calculus]].

### Free boundary
An edge whose position is part of the unknown, such as the surface of melting ice: you solve for the temperature and for where the ice ends at the same time. See [[Alessio Figalli]] and [[Luis Caffarelli]].

## G

### Geometric probability
Probability found by comparing lengths, areas, or volumes instead of counting cases. The chance of landing in a region is its share of the whole, so integrals do the work. See [[Buffons Needle|Buffon's Needle]].

### Geodesic
The straightest possible path on a curved surface or space, like a great circle on a globe. How geodesics spread apart or bunch together shapes how waves behave on that surface. See [[Research Watch]] (Dyatlov's 2026 Bôcher Prize).

### Golden ratio
The number φ = (1 + √5)/2 ≈ 1.618, the positive solution of *x*² = *x* + 1. Its reciprocal, about 0.618, is φ − 1. It turns up in unexpected calculus answers, such as the [[Snowplow Problem]] and a 2026 [[International Mathematics Competition]] problem.

### Gradient
For a function of several variables, the vector of its partial derivatives. It points in the direction of steepest increase. See [[CalcPlot3D]] to see one.

### Gradient descent
A way to minimize a function by repeatedly taking a small step in the direction opposite the [[Glossary#Gradient|gradient]], i.e. downhill. See [[Backpropagation and the Chain Rule]].

### Green's theorem
The line integral of a [[#Vector field|vector field]] around a closed curve equals the double integral of its curl over the region inside. In short, the edge knows about the interior. The [[Planimeter]] uses it to measure area.

## H

### Harmonic series
The sum 1 + 1/2 + 1/3 + 1/4 + ..., which grows without bound, though only about as fast as the natural logarithm. Its slow divergence powers the [[Block Stacking Problem]], the [[Ant on a Rubber Rope]], and the infinite surface of [[Gabriels Horn|Gabriel's Horn]]. Remove every term containing a 9 and it converges: see [[Kempner Series]].

### Hausdorff dimension
A way to give a size-exponent to irregular sets such as fractals: a line has dimension 1, a plane 2, and some fractals land in between. The Sierpinski gasket's is about 1.585. See [[Kakeya Conjecture]] and [[Calculus on Fractals]].

### Hilbert space
A space of vectors, possibly with infinitely many coordinates, where lengths and angles still make sense and limits behave well. The standard example, ℓ², holds the sequences (*a*₁, *a*₂, ...) whose squares add up to a finite total. It is the home of Fourier series and of quantum mechanics. See [[Invariant Subspace Problem]].

## I

### Improper integral
An integral over an infinite interval, or of a function that blows up somewhere in the range. It is defined as a limit, and the limit may be finite or not: ∫₁^∞ 1/*x*² d*x* = 1, while ∫₁^∞ 1/*x* d*x* is infinite. See [[Gabriels Horn|Gabriel's Horn]] and [[Gaussian Integral]].

### Indeterminate form
A limit such as 0/0 or ∞/∞ where the pieces alone don't decide the answer: it could be anything. L'Hôpital's rule is one way to settle it. See [[LHopital and Bernoulli]].

### Infinitesimal
A quantity smaller than any positive number but not zero. Central to early calculus (see [[Newton vs Leibniz]]); modern treatments mostly replace it with limits, though [[Nonstandard Analysis]] and [[Smooth Infinitesimal Analysis]] revive it rigorously.

### Integral
The accumulated total of a changing quantity; the area under a curve. Which functions have one? See [[Riemann and the Integral]]. The *definite* integral gives a number; the *indefinite* integral gives a family of antiderivatives.

### Intermediate value theorem
If a continuous function takes two values, it takes every value in between. So a continuous curve that starts below the axis and ends above it must cross it. First proved by Bolzano in 1817; see [[Cauchy and Bolzano]]. It also steadies a [[Wobbly Table]].

### Invariant subspace
A collection of vectors, closed under adding and scaling, that a linear map never pushes vectors out of. The line through an eigenvector is the simplest example. See [[Invariant Subspace Problem]].

### Irrational number
A number that cannot be written as a fraction of whole numbers, such as √2 or π. Proving that a specific limit is irrational can be very hard. See [[Irrationality of Zeta Values]].

### Irrationality measure
A score for how closely fractions can hug a number. If the best fractions *p*/*q* miss by about 1/*q*^μ, the measure is μ. It is at least 2 for every irrational number, and exactly 2 for almost all of them. See [[Flint Hills Series]].

## J

### Jacobian
For a map with several inputs and outputs, the Jacobian is the grid (matrix) of all its partial derivatives, the multivariable version of the derivative. Its determinant measures how the map stretches or squashes volume near a point. See [[Jacobian Conjecture]].

### Jordan curve
A closed loop in the plane that never crosses itself. It can be smooth like a circle or infinitely jagged, as long as it has no breaks. See [[Inscribed Square Problem]].

### Jupyter notebook
A document that mixes text, runnable code, and its output (numbers, graphs) in one page. Widely used to teach calculus alongside Python or Julia. See [[Calculus with Code]].

## L

### Laplacian
The sum of a function's second derivatives in every direction. It measures how far the value at a point sits from the average of the values around it, and it drives the equations for heat, waves, and electric fields. See [[Calculus on Fractals]], where the "average" version is used as the definition.

### L'Hôpital's rule
For a 0/0 or ∞/∞ limit, replace the functions by their derivatives: if *f*′/*g*′ has a limit, *f*/*g* has the same one. Johann Bernoulli found it. See [[LHopital and Bernoulli]].

### Limit
The value a function approaches as its input approaches some point. The idea that makes "instantaneous" meaningful.

### Limit cycle
A closed loop that nearby solutions of a system of [[#Differential equation|differential equations]] spiral into, or away from. The mathematical picture of a self-sustaining rhythm. See [[Hilbert Sixteenth Problem]].

### Lipschitz continuous
Continuous with a speed limit: the line joining any two points on the graph is never steeper than some fixed number. Every such function is continuous, but not the other way round (√*x* gets too steep near 0). See [[Wobbly Table]].

### Local linearity
Zoom in far enough on a differentiable function's graph and it looks like a straight line: its [[#Tangent line|tangent line]]. The derivative is the slope of that line. Some courses, such as the free *Calculus in Context*, introduce the derivative this way. See [[Free Calculus Textbooks]].

### Logarithmic spiral
A spiral that crosses every line from its centre at the same angle, so it looks the same at every magnification. In polar coordinates, *r* = *ae*^(*bθ*). It is the path of the chasing mice in [[Pursuit Curves]].

## M

### Mastery grading
Grading by a checklist of skills, each marked done or not yet, with retries allowed, instead of averaging points. See [[Mastery Grading]].

### Mean value theorem
If a function is continuous on a closed interval and differentiable inside it, then at some point its instantaneous slope equals its average slope over the whole interval. Drive 120 km in 2 hours, and at some moment the speedometer read exactly 60 km/h. It links what a derivative says at one point to what a function does overall.

### Method of exhaustion
The ancient Greek way to find a curved area or volume without limits: trap it between simpler shapes from inside and outside, and show that any other answer leads to a contradiction. Archimedes used it to prove results he had first found by slicing. See [[Archimedes Palimpsest]].

### MOOC
A "massive open online course": a free or low-cost course anyone can join online, often with paid certificates. [[Robert Ghrist]]'s calculus course on Coursera dates from 2013. See [[Resources#Courses and lectures]].

### Multiple representations
Seeing one idea several ways: as a formula, a table of numbers, a graph, and (some add) a sentence in words. The 1990s calculus reform called it the "Rule of Three"; [[Deborah Hughes Hallett]] said it should have been the Rule of Four, with writing.

## O

### Open educational resource (OER)
Teaching material, such as a textbook, released under a license that lets anyone use, copy, and adapt it, often a Creative Commons license. "Free to read" is not the same thing: [[Pauls Online Notes|Paul's Online Notes]] is free but copyrighted. See [[Free Calculus Textbooks]].

### Obstacle problem
Find the shape of a stretched film or membrane that has to stay on one side of an obstacle. The hard part is the edge of the contact patch, a [[Glossary#Free boundary|free boundary]]. See [[Luis Caffarelli]].

### Operator
A linear map between spaces of vectors or functions: the infinite-dimensional cousin of a matrix. Differentiation (*f* ↦ *f*′) and integration (*f* ↦ ∫₀ˣ *f*) are operators. See [[Invariant Subspace Problem]].

### Optimal transport
The cheapest way to rearrange one pile of material into another. Gaspard Monge posed it for moving soil in the 18th century; analysts now also use it to measure how different two shapes or probability distributions are. See [[Alessio Figalli]].

## P

### p-adic numbers
For a prime *p*, the number system you get by calling a number small when it is divisible by a high power of *p*, then filling in the gaps. See [[p-adic Calculus]].

### Partial derivative
The derivative of a multivariable function with respect to one variable, holding the others fixed.

### Partial differential equation (PDE)
A [[Glossary#Differential equation|differential equation]] whose unknown function depends on several variables, such as position and time. Heat, waves, and fluids are all described by PDEs. See [[Hilbert Sixth Problem]].

### Power series
An "infinite polynomial" a₀ + a₁x + a₂x² + ..., such as the series for sine or cosine. Found for trigonometric functions in Kerala around 1400 and in Europe in the 17th century. See [[Kerala School]] and [[Glossary#Series|Series]].

### Product integral
The multiplying version of an integral: instead of adding up infinitely many tiny pieces, multiply infinitely many factors close to 1. For a positive function it equals exp(∫ ln *f*). Introduced by Volterra in 1887. See [[Multiplicative Calculus]].

### Proof assistant
Software, such as Lean, that checks proofs step by step against strict logical rules. It confirms the logic, but not whether the statement says what was intended. See [[Proof Assistants and Lean]].

## Q

### q-analog
A version of a formula with an extra number *q* that turns back into the ordinary formula when *q* = 1. The q-analog of *n* is 1 + *q* + ... + *q*ⁿ⁻¹. See [[Quantum Calculus]].

## R

### Radon transform
The collection of a function's integrals along every straight line in the plane. Johann Radon showed in 1917 how to recover the function from them, which is what a CT scanner's software does. See [[CT Scans]].

### Regularity
How smooth a solution is: whether it is continuous, has derivatives, and how many. *Regularity theory* proves that solutions of certain equations are automatically smoother than first assumed. See [[Cristiana De Filippis]] and [[Glossary#Smooth|smooth]].

### Riemann sum
An approximation of an integral made by chopping an interval into thin strips and adding up their areas. As the strips get thinner, the sum approaches the integral. Riemann used this to *define* the integral in 1854; see [[Riemann and the Integral]]. Competition problems sometimes hide one inside a limit; see [[MIT Integration Bee]].

### Riemann zeta function
ζ(*s*) = 1 + 1/2^*s* + 1/3^*s* + ..., extended by Riemann (1859) to complex numbers *s*. ζ(2) = π²/6 is the [[Basel Problem]]. Where ζ equals zero is the [[Riemann Hypothesis]].

## S

### Scattering resonance
The leaky cousin of a natural frequency. When a system can lose energy to infinity (sound escaping a room, a wave passing a black hole), it rings at a rate and fades at a rate, and the two together form a resonance. See [[Semyon Dyatlov]].

### Secant line
A straight line through two points of a curve. Its slope is the curve's average rate of change between them. Slide the two points together and the secant becomes the [[Glossary#Tangent line|tangent line]]; that limit is the [[Glossary#Derivative|derivative]].

### Series
A sum of infinitely many terms. See [[Basel Problem]].

### Signature (of a path)
The full list of a path's iterated integrals (its net change, the areas it sweeps, and so on up). It summarizes the path's shape and is used as a set of features for streaming data in machine learning. See [[Rough Paths]].

### Sinc function
sinc(*x*) = sin(*x*)/*x*, a wave that shrinks as it moves away from 0 (where its value is 1). Its integral over the whole line is π. Star of the [[Borwein Integrals]].

### Singularity
A point or moment where a solution stops making sense, usually because some quantity becomes infinite. In fluids this is called **blow-up**. A blow-up is *unstable* if the tiniest change to the starting data makes it disappear. See [[Navier-Stokes Smoothness Problem]] and [[Tristan Buckmaster]].

### Smooth
Informally: having derivatives of all orders, with no jumps or kinks. See [[Navier-Stokes Smoothness Problem]].

### Soliton
A solitary wave that keeps its shape as it travels, because the wave's tendency to spread out is exactly balanced by a nonlinear effect that pulls it together. Made famous by John Scott Russell, who chased one along a Scottish canal in 1834 (Giorgio Bidone had described one in Turin in 1826). The *soliton resolution* conjecture predicts that, for many wave equations, every solution eventually breaks up into solitons plus ripples that fade away. See [[Frank Merle]] and [[Glossary#Dispersive equation|dispersive equation]].

### Special function
A function that turns up often enough to earn a name and a page of formulas, usually because it can't be written with the ordinary ones: the error function, Bessel functions, the gamma function. See [[Integral Tables]].

### Stochastic differential equation (SDE)
A differential equation with a random term added, so its solutions are random paths rather than single curves. See [[Stochastic Calculus]] and [[Diffusion Models]].

## T

### Tangent line
The straight line that best matches a curve at one point; its slope is the derivative there. Unlike a circle's tangent, it can cross the curve elsewhere, and even at the point itself (as at an inflection point). A classic trip-up; see [[Calculus Misconceptions]].

### Time scale
Any closed set of real numbers used as the "times" a function is defined on: the whole line, the integers, or a mix with gaps. Calculus on a time scale covers derivatives and differences in one theory. See [[Time Scales Calculus]].

### Transcendental number
A number that solves no polynomial equation with whole-number coefficients. That is stronger than irrational: √2 is irrational but solves *x*² = 2, so it isn't transcendental. *e* (Hermite, 1873) and π (Lindemann, 1882) are. See [[Is Pi Plus e a Fraction|Is π + e a Fraction?]]

## U

### Ultimate ratio
Newton's phrase for the value a ratio of two vanishing quantities approaches as they shrink to nothing: in modern terms, the limit of a difference quotient, which is the derivative. Defending it against Berkeley sparked an 18th-century argument about what a limit is; see [[Berkeley and The Analyst]].

### Uncertainty principle
A function can't be tightly concentrated in both position and frequency: squeeze one and the other spreads out. In quantum physics it limits how precisely position and momentum can both be known. The *fractal* version, for hole-riddled sets, is recent. See [[Semyon Dyatlov]].

### Uniform convergence
A sequence of functions converges *uniformly* if, past some point, every function in the sequence is close to the limit **everywhere at once**, not just at each point separately. *x*ⁿ on [0, 1) tends to 0 at every point, but not uniformly: near *x* = 1 it is always close to 1. Uniform limits of continuous functions are continuous, which repaired the slip Abel caught in Cauchy's 1821 claim (see [[Cauchy and Bolzano]]).

## V

### Vector field
A rule that attaches an arrow (a vector) to every point in space, like wind speed and direction on a weather map. See [[CalcPlot3D]].

### Vis viva
Latin for "living force": Leibniz's name for *mv*², a moving body's mass times the square of its speed. Half of it is today's kinetic energy. Whether *mv* or *mv*² was the true measure of force was argued for decades; see [[Emilie du Chatelet]].

## W

### Wave equation
The [[Glossary#Partial differential equation (PDE)|PDE]] for things that ripple: sound, light, a plucked string. Its second derivative in time matches its spread in space, so disturbances travel at a fixed speed. See [[Local Smoothing Conjecture]].

### Wavelet
A short wiggle that dies out, stretched and shifted to build up a signal. Unlike the endless sines of [[Glossary#Fourier analysis|Fourier analysis]], wavelets can zoom in on a sudden edge. Used in the JPEG 2000 image standard. See [[Ingrid Daubechies]].

### Weak solution
A looser kind of solution to a differential equation. It only has to satisfy the equation "on average" (after integrating against test functions), so it may have kinks or jumps where derivatives do not exist. Weak solutions of fluid equations can be strangely non-unique; see [[Camillo De Lellis]] and [[Tristan Buckmaster]].
