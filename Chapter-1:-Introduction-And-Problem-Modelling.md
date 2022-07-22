This tutorial offers a gentle introduction into the usage and algorithms of LogicNG. We accompany Beatrice, the founder of a bike shop, by facing different incidents.

Along this, we proceed from modelling a real-world problem into a configuration problem that can be solved with LogicNG to using the efficient SAT- and MaxSAT-solvers in LogicNG.

In the tutorial, you will see applications for the following content:

- Formulate a real-world problem into LogicNG-syntax in this chapter
- Different operations that you can perform on formulas, such as substituting the formulas or restricting the ruleset in [[chapter 2|Chapter-2:-Formulas]]
- An example for formula functions for analyzing the rule set in [[chapter 3|Chapter-3:-Formula-Functions]]
- Propositions, what they are and how to use them in [[chapter 4|Chapter-4:-Propositions]]
- SAT Solving, including backbones, explanations and model enumeration and counting in [[chapter 5|Chapter-5:-SAT-Solving]]
- MaxSAT Solving in [[chapter 6|Chapter-6:-MaxSAT-Solving]]

The code for this can be found under [doc/tutorial/BicycleShopTutorial.java](https://github.com/logic-ng/LogicNG/blob/master/doc/tutorial/BicycleShopTutorial.java). Have fun!


## Configuring a Bike

The brand-new shop *Build 'n Bike* pursues a new business idea: It is the first shop in *Boolea* which offers customers to build their bike completely from scratch.

The customers can configure their bike with the following components:

| Component    | Feature Class | Features                                                                                     |
|--------------|---------------|----------------------------------------------------------------------------------------------|
| Frame        | `frame`       | `f1` (carbon), `f2` (aluminium), `f3` (steel)                                                |
| Handlebar    | `handlebar`   | `h1` (cruiser bar),  `h2`  (drop bar), `h3` (touring  bar), `h4` (flat bar), `h5` (aero bar) |
| Saddle       | `saddle`      | `s1` (touring), `s2` (comfort), `s3` (triathlon), `s4` (pro)                                 |
| Front wheel  | `frontWheel`  | `wf1` (24 inch), `wf2` (26 inch), `wf3` (27.5 inch), `wf4` (29 inch), `wf5` (32 inch)        |
| Back wheel   | `backWheel`   | `wb1` (24 inch), `wb2` (26 inch), `wb3` (27.5 inch), `wb4` (29 inch), `wb5` (32 inch)        |
| Bike bell    | `bell`        | `b1` (classic), `b2` (metal strip), `b3` (ladybug)                                           |
| Luggage rack | `luggageRack` | `r1` (aluminium), `r2` (titanium), `r3` (steel), `r4` (minimalistic)                         |
| Color        | `color`       | `c1` (blue), `c2` (red), `c3` (white), `c4` (silver)                                         |

Beatrice, the founder of *Build 'n Bike*, did a course in propositional logic at university. She knows that for the configuration to result in a working bike, there are a couple of rules which have to be fulfilled.  Firstly, every bike needs:

- exactly one frame
- exactly one handlebar
- exactly one saddle
- exactly one front wheel
- exactly one back wheel
- exactly one color
- at most one bike bell
- at most one luggage rack

She writes the rules down concisely:

```
f <=> f1 | f2 | f3
f1 + f2 + f3 = 1

h <=> h1 | h2 | h3 | h4 | h5
h1 + h2 + h3 + h4 + h5= 1

s <=> s1 | s2 | s3 | s4
s1 + s2 + s3 + s4 = 1

wf <=> wf1 | wf2 | wf3 | wf4 | wf5
wf1 + wf2 + wf3 + wf4 + wf5 = 1

wb <=> wb1 | wb2 | wb3 | wb4 | wb5
wb1 + wb2 + wb3 + wb4 + wb5 = 1

b <=> b1 | b2 | b3
b1 + b2 + b3 <= 1

r <=> r1 | r2 | r3 | r4
r1 + r2 + r3 + r4 <= 1

c <=> c1 | c2 | c3 | c4
c1 + c2 + c3 + c4 = 1
```

The first type of formulas, e.g. `f <=> f1 | f2 | f3` is called an equivalence and can be read as an `if and only if` statement: A frame `f` is contained in the bike if and only if one of the frames `f1`, `f2` or `f3` are contained.

The second type of formulas is called *cardinality constraints*. For example, `f1 + f2 + f3 = 1` is read as: Exactly one of the features `f1`, `f2` and `f3` has to be contained in the bike.  For more information check out the [[relevant section|Cardinality-constraints]] in the documentation.

Further, with an intuitive understanding for bikes, Beatrice knows the following rules:

- if you take the carbon frame, you cannot take the touring saddle and you cannot take the touring bar: `f1 => ~s1 & ~h3`
- if you take the carbon frame, you can either take no luggage rack or the minimalistic luggage rack: `f1 => ~r | r4`
- if you take the steel frame, you may not take the aero bar: `f3 => ~h5`
- if you take the aero bar, you may not take a bike bell: `h5 => ~b`
- if you take the minimalistic luggage rack, you may not take the bike bell with a metal strip, or you have to take the aluminium or the steel frame: `r4 => ~b2 | f2 | f3`
- front and back wheel must fit together:
  - you can take the front wheel of size 24-inch if and only if you take the back wheel of that size: `wf1 <=> wb1`
  - you can take front wheel of size 26-inch if and only if you take the back wheel of that size: `wf2 <=> wb2`
  - you can take front wheel of size 27.5-inch if and only if you take the back wheel of that size: `wf3 <=> wb3`
  - you can take front wheel of size 29-inch if and only if you take the back wheel of that size: `wf4 <=> wb4`
  - you can take front wheel of size 32-inch if and only if you take the back wheel of that size: `wf5 <=> wb5`
- all frames need wheels of size 26 - 32 inch: `f => wf2 | wf3 | wf4 | wf5`
- if you take the oversized wheels with 32-inch, you need a stable frame: You need to take the steel frame `f3`: `wf5 => f3`

Note that the last two rules can be written as concisely as they are because of the restrictions on "front and back wheel must fit together", so it suffices to make the rule for one of the wheels.  Written concisely, the rules are the following:

```
f1 => ~s1 & ~h3
f1 => ~r | r4
f3 => ~h5
h5 -> ~b
r4 => ~b2 | f2 | f3
wf1 <=> wb1
wf2 <=> wb2
wf3 <=> wb3
wf4 <=> wb4
wf5 <=> wb5
f => wf2 | wf3 | wf4 | wf5
wf5 => f3
```


## Translating the Problem into Java Code:

To use LogicNG, you always have to create a formula factory first.  The formula factory is used to create new variables, formulas, and so on, and is a very central concept in LogicNG, so after this tutorial, wie recommend reading its [[documentation|The-Formula-Factory]].

```java
final FormulaFactory f = new FormulaFactory();
```


### Specifying that each configuration contains the right components

The first step for translating the problem into Java code is to specify that each configuration contains exactly one frame, one handlebar, at most one bike bell, etc.

We show here how to specify rules that ensure that the configuration contains exactly one frame and at most one bike bell. The process is analogous for the other components.

We begin by defining the variables. A variable with name `name` in LogicNG can be created using `f.variable("name")`.

```java
// frames
final Variable frame = f.variable("frame"); // variable for the feature class 'frame'
final Variable f1 = f.variable("f1"); // variable for frame 1
final Variable f2 = f.variable("f2"); // variable for frame 2
final Variable f3 = f.variable("f3"); // variable for frame 3

// bike bells
final Variable bell = this.f.variable("bell"); // variable for the feature class 'bell'
final Variable b1 = this.f.variable("b1"); // variable for bell 1
final Variable b2 = this.f.variable("b2"); // variable for bell 2
final Variable b3 = this.f.variable("b3"); // variable for bell 3
```

Next, we define equivalence and cardinality constraints based on these variables, ensuring that *exactly one* frame and *at most one* bike bell is configured.  One way to do this is to parse the relevant formulas:

```java
final Formula f_equiv = f.parse("frame <=> f.or(f1, f2, f3)"); // a frame is configured if and only if one of f1, f2 and f3 is chosen
final Formula f_exo = f.parse("f1 + f2 + f3 = 1"); // exactly one of f1, f2 and f3 has to be chosen

final Formula b_equiv = f.parse("bell <=> f.or(b1, b2, b3)"); // a bike bell is configured if and only if one of b1, b2 and b3 is chosen
final Formula b_exo = f.parse("b1 + b2 + b3 <= 1"); // at most one of b1, b2 and b3 has to be chosen
```

Another way to do this is to use the built-in functions from the formula factory: Equivalences can be created using `f.equivalence()` and exactly-one constraints can be generated using `f.exo()`. At-most-one constraints can be created using `f.amo()`.

```java
final Formula f_equiv = f.equivalence(frame, f.or(f1, f2, f3)); // using the 'equivalence' built-in function
final Formula f_exo = f.exo(f1, f2, f3); // using the 'exo' built-in function

final Formula b_equiv = f.equivalence(bell, f.or(b1, b2, b3));
final Formula b_amo = f.amo(b1, b2, b3); // using the 'amo' built-in function
```


### Specifying inclusions, exclusions and equivalences

The second step for translating the problem into Java code is to encode the additional formulas. Again, we show how to encode formulas based on two examples, as the others are modelled analogously.

Consider the first and the 6th formula (first examples for implication and equivalence):
- If you take the carbon frame, you cannot take the touring saddle and you cannot take the touring bar: `f1 => ~s1 & ~h3`
- You can take the front wheel of size 24-inch if and only if you take the back wheel of that size: `wf1 <=> wb1`

Again, one can create these formulas either by parsing the string or by using the built-in functions from the formula factory.

Parsing the formulas can be done in the following way:

```java
final Formula formula1 = f.parse("f1 => ~s1 & ~h3"); // generate formulas by parsing a string
final Formula formula6 = f.parse("wf1 <=> wb1");
```

The relevant built-in functions are the following:

A literal is a variable and its polarity (positive/negative) and can be created directly using `f.literal("v", true)` for `v` or `f.literal("v", false)` for `~v`.  A variable `v` (or generally any formula) can be negated with `v.negate()`.  Conjunctions (an *And*) can be created using `f.and(~s1, ~h3)`, meaning the conjunction of not saddle 1 and not handlebar 3. Similarly, disjunctions (an *Or*) can be created using `f.or(s1, s2)`, meaning the disjunction of saddle 1 and saddle 2.  Implications can be created using `f.implication()`. For an exclusion the right-hand side has to be negated.

Therefore, the formulas can also be generated in the following way:

```java
final Formula formula1 = f.implication(f1, f.and(s1.negate(), h3.negate())); // generate using the built-in functions
final Formula formula6 = f.equivalence(wf1, wb1);
```

For more information on generating formulas check out the chapter on [[formula factories|The-Formula-Factory]] and for information about properties and useful methods the chapter on [[Formulas|Formulas]].

The total rules are the following, using built-in functions:

```java
final Formula formula1 = this.f.implication(this.f1, this.f.and(this.s1.negate(), this.h3.negate()));
final Formula formula2 = this.f.implication(this.f1, this.f.or(this.luggageRack.negate(), this.r4));
final Formula formula3 = this.f.implication(this.f3, this.h5.negate());
final Formula formula4 = this.f.implication(this.h5, this.bell.negate());
final Formula formula5 = this.f.implication(this.r4, this.f.or(this.b2.negate(), this.f2, this.f3));

final Formula formula6 = this.f.equivalence(this.wf1, this.wb1);
final Formula formula7 = this.f.equivalence(this.wf2, this.wb2);
final Formula formula8 = this.f.equivalence(this.wf3, this.wb3);
final Formula formula9 = this.f.equivalence(this.wf4, this.wb4);
final Formula formula10 = this.f.equivalence(this.wf5, this.wb5);

final Formula formula11 = this.f.implication(this.frame, this.f.or(this.wf2, this.wf3, this.wf4, this.wf5));
final Formula formula12 = this.f.implication(this.wf5, this.f3);
```

The set of formulas which form the base for the rest of the tutorial is the conjunction of _all_ rules; rules for each component and additional rules:

```java
final List<Formula> formulas = Arrays.asList(this.f_equiv, this.f_exo, this.h_equiv, this.h_exo, this.s_equiv, this.s_exo, this.wf_equiv, this.wf_exo, this.wb_equiv, this.wb_exo,
    this.b_equiv, this.b_amo, this.r_equiv, this.r_amo, this.c_equiv, this.c_exo, this.formula1, this.formula2, this.formula3, this.formula4,
    this.formula5, this.formula6, this.formula7, this.formula8, this.formula9, this.formula10, this.formula11, this.formula12);
```

All variables and formulas and the overall set of rules are defined as fields in the class `BicycleShopData`.

For the reminder of the tutorial, we introduce an object of this class:

```java
final BicycleShopData data = new BicycleShopData();
```

and will access fields of this class for example with `data.formulas`.

