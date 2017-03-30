This is a page for responses and reference material for the thirteenth question in the [[Galactic Astronomy|Galactic Astronomy]] section.

# Table of Contents
1. [Question](#question)
2. [Responses](#responses)
3. [Sample Answer](#sample-answer)
4. [Follow Up Questions](#follow-up-questions)
5. [Reference Material](#reference-material)

## Question
[(top)](#table-of-contents)

How many stars does one expect to find within 100 pc of the Sun? If all stars are distributed evenly across the galaxy, how many of these will be B spectral type or earlier? How many of these are younger than 100 Myr?

## Responses
[(top)](#table-of-contents)

This is where you put your responses to and notes on the question. Although it is recorded in the editing record, please also make a note of your name so people can ask you for clarification and follow up. All material referenced here should also be listed in [Reference Material](#reference-material).

### Jason (summary of Charles’ solution)
#### Stars within 100 pc of Sun
* Milky Way contains _N_<sub>MW</sub> = 10<sup>11</sup> stars, assume uniformly distributed
* Use _R_<sub>disk</sub> = 10 kpc, _h_<sub>disk</sub> = 1 kpc for simplicity
* Number of stars within radius _r_ (**N.B.:** must have _r_ < _h_/2):

    ![1](<http://mathurl.com/n4byem4.png>)

* _N_(100 pc) ~ 10<sup>6</sup> stars, or ~ 1 star/pc<sup>3</sup>

#### Fraction that is B-type or earlier
* i.e., O- and B-types; _M_<sub>OB</sub> > ~3 _M_<sub>Sun</sub> (Carroll and Ostlie, Appendix G)
* Fraction of O- and B-types:

    ![2](<http://mathurl.com/lgl6czh.png>)

* Denominator must be split into two terms – we don’t care about the high-mass stars that have already died:

    ![3](<http://mathurl.com/lb5bhzs.png>)

* Because star formation in MW is ongoing, use **stellar birthrate function** (Carroll and Ostlie, pg 1018)

    ![4](<http://mathurl.com/kl9hg6m.png>)

  * _m_<sub>B</sub> = 3 is the lowest mass of a B-type star (_m_ = _M_/_M_<sub>Sun</sub>)
  * _m<sub>c</sub>_ ~ 1 is the maximum mass a star that formed with the MW could have, and still be alive (i.e., still on the main sequence) today; estimate that the MW is ~10 Gyr old, and the lifespan of the Sun is also ~10 Gyr
  * _ξ_(m) is the **initial mass function** (IMF)
  * SFR(_t_) is the **star formation rate**
  * ϴ(_t_, _m_) is a step function accounting for stellar deaths
  * the integral in _t_ is over the life of the Milky way
  * we only take stars 0.1 < _m_ < 100

* If SFR is assumed constant throughout _t_, then it cancels out. Performing the integral in _t_:

  ![5](<http://mathurl.com/mky38pw.png>)

* Estimate the lifetime of stars (i.e., time spent on main sequence):

  ![6](<http://mathurl.com/l2u5m3s.png>)

  * since the lifetime of the Sun is ~10 Gyr:

  ![7](<http://mathurl.com/l83ybkf.png>)

* Using the Salpeter IMF (_ξ_(_m_) ∝ _m_<sup>–2.35</sup>) for simplicity, the expression for _f_<sub>OB</sub> reduces to:

  ![8](<http://mathurl.com/ka86nko.png>)

* Since there are ~10<sup>6</sup> stars within 100 pc of the Sun, we expect ~200 of them to be O- or B-type

#### Fraction that is 100 Myr or younger
* **N.B.:** Interpreting question to mean fraction _of all stars_ that are 100 Myr or younger
* Proceed as before:

  ![9](<http://mathurl.com/k527cp8.png>)

* Again breaking into two terms:

  ![10](<http://mathurl.com/mpwu4q4.png>)

  * _m_<sub>_c_,2</sub> ~ 6 is the maximum mass a star that formed 100 Myr ago could have, and still be alive (i.e., still on the main sequence) today
  * determine _m_<sub>_c_,2</sub> using Lifetime<sub>*</sub>(_m_) formula
* Integral works out to about _f_<sub>100–</sub> ~ 10<sup>–2</sup>, or 1 in 100 stars
  * Expect to find 10<sup>4</sup> stars younger than 100 Myr within 100 pc of the Sun
* **N.B.:** If interpreting question to mean fraction _of O- and B-type stars_ that are 100 Myr or younger, then the only thing that changes in the above expression is the lower bound in the first of the four integrals (i.e., the first integral of the numerator)
  * It would be 3 rather than 0.1, and the whole thing works out to _f_<sub>OB,100–</sub> ~ 5 × 10<sup>–5</sup>
  * Expect to find 50 O- and B-type stars that are younger than 100 Myr old lying within 100 pc of the Sun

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