This is a page for responses and reference material for the eighth question in the [[Math and General Physics|Math and General Physics]] section.

# Table of Contents
1. [Question](#question)
2. [Responses](#responses)
3. [Sample Answer](#sample-answer)
4. [Follow Up Questions](#follow-up-questions)
5. [Reference Material](#reference-material)

## Question
[(top)](#table-of-contents)

What is a polytropic equation of state? Give examples of objects for which this is a very good approximation.

## Responses
[(top)](#table-of-contents)

Polytrope is the solution of Lane-Emden equation which is shown below:

![<equation name>](<http://mathurl.com/gvxehfu.png>),

where `n` and ![<equation name>](<http://mathurl.com/pbhmxd.png>) are the polytropic index and polytropic exponent (Lane-Emden index). P refers to pressure and ![<equation name>](<http://mathurl.com/yd2uj4t.png>) is the density.

Below are a few polytropic indices cases:

* n = 1.5: Fully convective stars and gas giant planets
* n = 3:   Sun, white dwarves and main sequence stars
* n = 5:   Neutron stars

As n increases, densities become more concentrated toward centre, so it makes sense that as n increases we go from fully convective to sun-like stars.

n=1.5 refers to ![<equation name>](<http://mathurl.com/pbhmxd.png>) = 5/3 for reference. 

(Anita)

Polytropes are actually not an equation of state, in a very pedantic sense. They're a stand-in for an energy equation, since the gas pressure might very well still depend on temperature. But in some cases you can kind of roll that dependence into the density (a **barotropic EOS**), and hide the actual physics behind some math. That's a polytrope--just a shady mathematical trick to hide the physics.

For an ideal gas with adiabatic compression and expansion, ![<equation name>](<http://mathurl.com/pbhmxd.png>) = 5/3 is a fairly good approximation. This also works for planets, fully-convective stellar cores, brown dwarfs, etc. 

Main-Sequence stars like the sun and relativistic cores like white dwarfs have an index of 4/3. 
Globular clusters are decently well-approximated by n=infinity. That's an isothermal sphere.

A polytropic relation, along with the equations of mass conservation (or alternatively, the Poisson equation for gravity) and hydrostatic equilibrium, can be used to derive the Lane-Emden Equation, which describes the density structure of a polytropic fluid. You can derive this fairly quickly by starting with the poisson equation for gravity.

![<le1>](<http://mathurl.com/zgs7mvt.png>)

We can then plug in, in turn, hydrostatic equilibrium and the definition of gravitational potential for a point mass.

![<le2>](<http://mathurl.com/zjtubtf.png>)

We then subsitute the polytropic relation for P:

![le3](<http://mathurl.com/hftsaxk.png>)

A dimensionless version can also be derived in a very similar manner by replacing some of the variables with scaled quantities and adding a constant that's a mashup of other constants. It has limited utility beyond numerics. Analytical solutions of the Lane-Emden equation exist for n=0 (gamma=0), n=1 (gamma=2), and n=5 (gamma=6/5). The solution for n=5 is notable for being unbound, with nonzero density at infinity. Any other solution **must** be computed numerically. For many stars, though, the Lane-Emden equation does a very good job if you get the index right. Interestingly, one of the main flawed assumptions that make this an approximation is that the constant, K, is constant throughout the star. In reality, as the star's composition changes as a function of depth (stars are very dynamic, you know) and various other things change as a function of depth, an effective constant K would vary throughout the star. This is part of why you can't trust polytropes to be true equations of state. 

The dimensionless Lane-Emden equation can be used to compute the mass and radius of a polytropic star, knowing only the central density and a constant K. The dimensionless form can be derived by defining some new variables:

![<led1>](<http://mathurl.com/jv2bzjj.png>)

These are then substituted back into the dimensional form, yielding the dimensionless Lane-Emden equation:

![<led2>](<http://mathurl.com/jx5t49l.png>)

For n<5, w(z) goes to zero at some finite _z_, whose value depends solely on _n_. So the radius of a polytropic star is determined entirely by _K_, _n_, and that finite _z_.

The mass of a polytropic star can be trivially found by integrating the mass conservation equation over _z_, and defining the integral over the non-constant parts as some quantity ![<Thetan>](<http://mathurl.com/jb4kleu.png>), which has to be numerically evaluated. This then means that the mass and radius each only depend on polytropic constants.

Note that n=3 is a special case in which the mass is determined _entirely_ by _K_, and is independent of radius. This also happens to be the polytropic index for a degenerate electron gas.

(Adiv)

Polytropes are useful because with a simple relation between pressure and density, we can simultaneous solve hydrostatic equilibrium and mass conservation (as was done above), without also requiring solutions to the energy equations that govern a star.

(Natalie)

## Sample Answer 
[(top)](#table-of-contents)

## Follow Up Questions 
* What physical processes are lost using this approximation?
* How do we know if this is a good approximation?
* Derive the Chandrasekhar Mass limit from the polytropic relation.
* **Can you show that a radiation-dominated star still obeys a polytrope?**

We can often approximate radiation-dominated stars or stars where radiation is important as having a pressure that's the sum of the ideal gas pressure and the radiation pressure:

![<rstar>](<http://mathurl.com/j3hne83.png>)

We can define a ratio beta such that beta is the ratio between the ideal gas pressure and the total pressure. Therefore, dividing the ideal gas pressure by beta gives the total pressure.

![<rstar2>](<http://mathurl.com/jyvwgpr.png>)

Similarly, 1-beta gives the radiation pressure.

![<rstar3>](<http://mathurl.com/z9x6sbf.png>)

So we can take the radiation pressure equation and solve for T to remove it from the equation (watch again how we're hiding the physics with this trickery and deception).

![<rstar4>](<http://mathurl.com/hwhjz6a.png>)

Now we take the full pressure equation, with beta, and substitute that in for P. We'll then rearrange to get T as a function of density. 

![<rstar5>](<http://mathurl.com/j2fo2af.png>)

Now we'll take that expression for temperature, and plug it **back** into that full gas equation **again** (a sure sign of mathematical duplicitousness is plugging something into an equation, taking the result and then plugging that into the same equation again to make a variable disappear), and that will give an expression that relates only pressure, density, and a bunch of constants.

![<rstar6>](<http://mathurl.com/jst6qkn.png>)

Not only is a radiation-dominated star still a polytropic fluid, but its adiabatic index is always 4/3. Differences in the degree to which it's radiation-dominated are reflected only in the constant. This and the fact that smaller convective stars have an adiabatic index of 5/3 is part of why there are different mass-radius relationships for small stars vs big stars.

* Derive the mass-radius relation using polytropes.

Can show that mass is proportional to radius using polytropes and hydrostatic equilibrium (Natalie)

## Reference Material 
[(top)](#table-of-contents)

[["Stellar Structure and Evolution" by Onno Pols at Utrecht University|http://www.ucolick.org/~woosley/ay112-14/texts/pols11.pdf]] -- Chapter 4 (page 46) is all polytropes.

Add a link like this:
`[[Text|URL]]`

This will look like this: [[Text|URL]].

For books, please make note of where the book is available (Astronomy Library, Physics Library etc).