---
type: puzzle
status: draft
updated: 2026-12-22
last_checked: 2026-12-22
tags: [differential-equations, curves, spiral, recreational, geometry]
sources: [mathworld.wolfram.com (Mice Problem), en.wikipedia.org (Mice problem, Pursuit curve, Radiodrome), blogs.mathworks.com (Steve Eddins)]
---

# Pursuit Curves

**Hook:** Four mice sit at the corners of a square, 1 metre apart. Each runs straight at the mouse to its left, always turning to face it. They spiral into the centre and collide. How far does each one run? **Exactly 1 metre**, and you don't need to know the curve to see why.

## The four mice

By symmetry the mice always form a square, only smaller and rotated. So each mouse runs at a **right angle** to the one chasing it. Its motion never helps or hurts its pursuer. The gap closes at exactly the pursuer's running speed, so each mouse covers the original gap: one side of the square.

The path itself is a **[[Glossary#Logarithmic spiral|logarithmic spiral]]**: it meets the line to the centre at the same angle (here 45°) at every moment. On paper, each mouse circles the centre **infinitely many times** in that single metre, because each full turn shrinks the picture by the same factor (about 535).

**Other polygons.** With *n* mice on a regular polygon of side 1, the target's own motion matters, and each mouse runs

$$\frac{1}{1 - \cos(2\pi/n)}$$

That gives 2/3 for a triangle, 1 for a square, and 2 for a hexagon.

## The dog and the hare

One chaser, one runner on a straight line: this is the older problem. Pierre Bouguer studied it in **1732**, for one ship chasing another. The chaser's path satisfies a [[Glossary#Differential equation|differential equation]], because its tangent line always points at the target.

## Try it

A hare is 100 metres due east of a dog and runs due north. The dog always runs straight at the hare. How far does the hare get if the dog is **twice as fast**? What if they are **equally fast**?

<details><summary>Answer</summary>

**Twice as fast:** the hare gets 66⅔ metres. In general, if the hare's speed is a fraction *k* of the dog's, it gets 100 × *k*/(1 − *k*²).

**Equally fast:** the dog never catches it. It swings in behind, and the gap shrinks towards **50 metres**, half the starting distance, without ever closing further. Slick reason: at equal speeds, the gap plus the dog's northward lag behind the hare never changes. It starts at 100 + 0 and ends with the two equal.
</details>

## A little history

- **Not Leonardo.** Leonardo da Vinci is often credited with the idea. Paul Nahin traced the stories to the late 19th century and called them unfounded, per Wikipedia.
- **Dogs before mice.** An 1871 Cambridge exam question already had three chasers. In 1877 Édouard Lucas posed a "problem of the three dogs," and Henri Brocard answered it the same year.
- **Fame.** Martin Gardner put the puzzle in his 1959 *Scientific American* collection.

## Go deeper (checked 2026-12-22)

- [Mice Problem](https://mathworld.wolfram.com/MiceProblem.html), MathWorld: the formula, the variants, and a long reference list
- [Pursuit Curves](https://blogs.mathworks.com/steve/2019/02/14/pursuit-curves/), Steve Eddins, MathWorks (2019): short code that draws the spirals for squares, triangles, and hexagons
- [Radiodrome](https://en.wikipedia.org/wiki/Radiodrome) and [Pursuit curve](https://en.wikipedia.org/wiki/Pursuit_curve), Wikipedia: the dog-and-hare equation solved

## Next stop

- [[Snowplow Problem]]: another chase, with one plow behind another
- [[Ant on a Rubber Rope]]: another race that looks hopeless
- [[Marginal Value Theorem]]: how a hungry animal decides when to move on
- [[Puzzles]]
