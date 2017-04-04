This is a page for responses and reference material for the third question in the [[Stars and Planets|Stars and Planets]] section.

# Table of Contents
1. [Question](#question)
2. [Responses](#responses)
3. [Sample Answer](#sample-answer)
4. [Follow Up Questions](#follow-up-questions)
5. [Reference Material](#reference-material)

## Question
[(top)](#table-of-contents)

Describe the physical conditions which lead to the formation of absorption lines in stars' spectra. What leads to emission lines?

## Responses
[(top)](#table-of-contents)

This is where you put your responses to and notes on the question. Although it is recorded in the editing record, please also make a note of your name so people can ask you for clarification and follow up. All material referenced here should also be listed in [Reference Material](#reference-material).

Adiv:

Most fundamentally, we start with 3 basic concepts (adapted from Charles's notes):

* A hot, dense, or otherwise optically thick medium in internal thermal equilibrium will emit a smooth blackbody.

* A hot diffuse gas will produce emission lines due to free or bound electrons moving to lower energy states (i.e. becoming bound or transitioning down to lower bound energy levels). The gas must be diffuse for this to happen so that collisional de-excitation does not smear out the lines. This can exist in steady-state because the hot kinetic activity of the gas will re-excite atoms via collisions, and/or incident source radiation provides excitation or heating.

* A cold diffuse gas will produce absorption lines when bound electrons move up to higher energy states, following the same selection rules as for emission lines from a hot diffuse gas. Therefore, an absorption line for a cold gas can become an emission line for a hot gas. The reason this can exist in steady-state (i.e., you don't just excite all the gas and then be done with it) is that when the atoms de-excite and emit the energy back out, they do so isotropically, as opposed to the absorbed radiation, which was all in one direction--so that viewed along the original radial direction, there is a net reduction in intensity at the absorption wavelength. 

A discussion of radiative transfer follows, taken from Rybicky and Lightman:

Kirchhoff's Law for thermal radiation gives a relationship between absorption and emission:

![<eq1>](<http://mathurl.com/kmt6a2m.png>)

This states that the emission coefficient at a given frequency is equal to the absorption coefficient at that frequency multiplied by some function of wavelength and temperature, namely the Blackbody function. Put another way: the ratio of emissive power to absorptive power at a given wavelength is equal to the normalized blackbody emissivity.

We now define a coefficient which describes the probability of spontaneous emission per unit time between two energy levels, 1 and 2: ![<EinA>](<http://mathurl.com/ljerjlm.png>).

This is called the Einstein A coefficient. Now suppose the case of absorption. First we propose a _line profile function_, which is normalized to 1 and describes the effectiveness of energies near the transition wavelength at causing transitions (since you only have to be _approximately_ at the right energy):

![<lpf>](<http://mathurl.com/lzkhnok.png>).

The mean incident radiation that can cause a transition is therefore

![<minc>](<http://mathurl.com/n7xswwl.png>),

where the incident energy term is the angle-averaged intensity

![<Jnu>](<http://mathurl.com/mrzc9ov.png>).

If that is slowly-varying over the frequency range in question, then the line profile function can be approximate as a delta function centered on the transition frequency. We therefore define another Einstein coefficient, such that

![<EinB12>](<http://mathurl.com/muqqel4.png>).

Similarly, we can describe a coefficient for stimulated emission, such that

![<EinB21>](<http://mathurl.com/m8yf9k4.png>).

In thermodynamic equilibrium, the number of transitions out of level 1 must equal the number of transitions into level 1. Let n1 and n2 be the number densities of atoms in states 1 and 2, respectively. Therefore, 

![<Einrel>](<http://mathurl.com/k2eqzm9.png>).

The mean incident energy is therefore

![<Jbar>](<http://mathurl.com/kzrgxka.png>).

The ratio of number densities for atoms in states 1 and 2 in thermodynamic equilibrium is

![<g1g2>](<http://mathurl.com/mzhtlu6.png>).

We can thus rewrite the mean incident energy as

![<Jbarg1g2>](<http://mathurl.com/mgrosyp.png>).

However, because this is in the case of a thermal source, this must just be the Planck function. For that to be true at all temperatures and wavelengths, the following statements must be true:

* ![<EinsteinB>](<http://mathurl.com/kuymzaa.png>)

* ![<EinsteinA>](<http://mathurl.com/mfdm3nd.png>)

Therefore, if you know one of the three Einstein coefficients and the statistical weights for the energy levels associated with a particular transition, you can determine the other two coefficients. Note that these coefficients are sometimes derived using the radiation energy density rather than the incident energy; in that case the second statement differs by a factor of c/4pi. 

You can use these coefficients to determine the emission and absorption coefficients, and therefore predict the line depth or height:

![<emiss>](<http://mathurl.com/kyqsdf8.png>)

![<absorb>](<http://mathurl.com/l2twkta.png>),

noting that the intensity along a path is given by the basic radiative transfer equation,

![<radtransfer>](<http://mathurl.com/l5z2pbt.png>). 


## Sample Answer 
[(top)](#table-of-contents)

## Follow Up Questions 
[(top)](#table-of-contents)

This is where you list potential follow up questions and responses. All material referenced here should also be listed in [Reference Material](#reference-material).

## Reference Material 
[(top)](#table-of-contents)

Add a link like this:
`[[Text|URL]]`

This will look like this: [[Text|URL]].

For books, please make note of where the book is available (Astronomy Library, Physics Library etc).