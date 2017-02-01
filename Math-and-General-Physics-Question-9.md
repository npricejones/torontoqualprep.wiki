This is a page for responses and reference material for the ninth question in the [[Math and General Physics|Math and General Physics]] section.

# Table of Contents
1. [Question](#question)
2. [Responses](#responses)
3. [Sample Answer](#sample-answer)
4. [Follow Up Questions](#follow-up-questions)
5. [Reference Material](#reference-material)

## Question
[(top)](#table-of-contents)

What was the solar neutrino problem and how was it resolved?

## Responses
[(top)](#table-of-contents)

This is where you put your responses to and notes on the question. Although it is recorded in the editing record, please also make a note of your name so people can ask you for clarification and follow up. All material referenced here should also be listed in [Reference Material](#reference-material).

### Jason
* Weak (“flavour”) and mass eigenstates are related by the 3 × 3 unitary Pontecorvo–Maki–Nakagawa–Sakata (PMNS) matrix,

    ![1](http://mathurl.com/jnng6kc.png)

* Neutrinos propagate as coherent linear superpositions of the mass eigenstates, for example

    ![2](http://mathurl.com/zqggwzp.png)

* Oscillation probabilities depend, among other things, on difference in masses Δ_m<sub>ij</sub>_ and propagation distance _L_. For example

    ![3](http://mathurl.com/jcqmgow.png)

### Natalie

[[PDF Response|https://github.com/NatalieP-J/torontoqualprep/blob/master/answers/price-jones/quals_mgp_q9.pdf]]

## Sample Answer 
Nuclear fusion in the Sun produces roughly 2 × 10<sup>38</sup> electron neutrinos per second. Yet the detected flux in various experiments (e.g., Homestake, Super-Kamiokande, SNO) was consistently ~1/3 of what was expected, and became known as the solar neutrino problem.

Neutrinos propagate as eigenstates of the free-particle Hamiltonian. However, there is no reason to believe that these so-called “mass eigenstates” (ν<sub>1</sub>, ν<sub>2</sub>, ν<sub>3</sub>) should correspond to the eigenstates that participate in weak interactions (ν<sub>e</sub>, ν<sub>μ</sub>, ν<sub>τ</sub>). These two bases are related by the Pontecorvo–Maki–Nakagawa–Sakata (PMNS) matrix, and so the state participating in a weak interaction is a linear superposition of the three mass eigenstates, e.g.,

ν<sub>e</sub> = _a_ ν<sub>1</sub> exp(–_ip_<sub>1</sub>⋅_x_<sub>1</sub>) + _b_ ν<sub>2</sub> exp(–_ip_<sub>2</sub>⋅_x_<sub>2</sub>) + _c_ ν<sub>3</sub> exp(–_ip_<sub>3</sub>⋅_x_<sub>3</sub>),

where _p<sub>i</sub>_ and _x<sub>i</sub>_ are the momentum and position four-vectors associated with each mass eigenstate.

Since each mass eigenstate has its own propagation speed depending on its mass, this leads to interference between the ν<sub>1</sub>, ν<sub>2</sub>, and ν<sub>3</sub> components as the neutrino propagates. The effect of this, in short, is that there are oscillating ν<sub>e</sub>, ν<sub>μ</sub>, and ν<sub>τ</sub> components in a neutrino state at any given time,

_ψ_(**x**,_t_) = _U_<sub>e</sub>(_p<sub>i</sub>_, _x<sub>i</sub>_) ν<sub>e</sub> + _U_<sub>μ</sub>(_p<sub>i</sub>_, _x<sub>i</sub>_) ν<sub>μ</sub> + _U_<sub>τ</sub>(_p<sub>i</sub>_, _x<sub>i</sub>_) ν<sub>τ</sub>.

Hence, the missing solar electron neutrinos are understood to have changed flavour over their journey from the Sun, thus accounting for the solar neutrino problem. It is important to note that these oscillations only occur if neutrinos have non-zero mass. Otherwise, the three mass eigenstates would all propagate at the same speed (i.e., the speed of light), and there would be no oscillation of probabilities. The discovery of neutrino oscillations, and hence neutrino mass, won Takaaki Kajita (Japan) and Arthur McDonald (Canada) the 2015 Nobel Prize in Physics.

[(top)](#table-of-contents)

## Follow Up Questions 
[(top)](#table-of-contents)

This is where you list potential follow up questions and responses. All material referenced here should also be listed in [Reference Material](#reference-material).

* How do we detect neutrinos?
  * In a tank of heavy water (D<sub>2</sub>O), three deuteron–neutrino interactions can occur:
  * 1. Charged current interaction (ν<sub>e</sub> + D(pn) → e + p + p), sensitive to ν<sub>e</sub> only
  * 2. Neutral current interaction (ν<sub>_l_</sub> + D(pn) → ν<sub>_l_</sub> + p + n), sensitive to all three flavours equally
  * 3. Elastic scattering via CC and NC interactions (ν<sub>_l_</sub> + _l_ → ν<sub>_l_</sub> + _l_), preferentially sensitive to ν<sub>e</sub> because it participates in both CC and NC, and CC has larger cross section
  * Each of the above processes produces Čerenkov radiation (i.e., photons) which is picked up by a detector

## Reference Material 
[(top)](#table-of-contents)
* Chapter 13 (Neutrinos and neutrino oscillations) of “Thomson, Mark. _Modern Particle Physics_. Cambridge, UK: Cambridge University Press, 2013.” available in the Physics Library, QC793.2 .T46 2013.

* [[Solar Neutrinos, Bahcall| https://www.sns.ias.edu/~jnb/Papers/Popular/Wiley/paper.pdf]]

* [[Lecture on Solar Neutrinos | http://jila.colorado.edu/~pja/astr3730/lecture21.pdf]]

Add a link like this:
`[[Text|URL]]`

This will look like this: [[Text|URL]].

For books, please make note of where the book is available (Astronomy Library, Physics Library etc).