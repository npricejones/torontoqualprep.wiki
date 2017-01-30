This is a page for responses and reference material for the nineteenth question in the [[Math and General Physics|Math and General Physics]] section.

# Table of Contents
1. [Question](#question)
2. [Responses](#responses)
3. [Sample Answer](#sample-answer)
4. [Follow Up Questions](#follow-up-questions)
5. [Reference Material](#reference-material)

## Question
[(top)](#table-of-contents)

What’s the field of view of a 2K × 2K CCD camera on a 5-m telescope with f/16 focal ratio. The pixel size is 20 microns. If you bring this to a 10-m telescope with the same focal ratio, what will be the field of view? Give your answer using the étendue conservation rule.

## Responses
[(top)](#table-of-contents)

This is where you put your responses to and notes on the question. Although it is recorded in the editing record, please also make a note of your name so people can ask you for clarification and follow up. All material referenced here should also be listed in [Reference Material](#reference-material).

### Natalie

Simple solution using the **plate scale** (no étendue required):

* 80 m focal length
* plate scale 2.6″/mm
* 40.96 mm detector → **Answer**: 106″ = 0.03°

In the above, the derived expression for the field of view (FOV) is

  ![1](http://mathurl.com/hxv99yk.png)

where _N_ is the number of pixels, Δ_x_ is the pixel size, _f_/_#_ is the f-number (focal ratio), and _D_ is the diameter of the primary.

### Jason

Solution using **étendue**:

* Étendue conservation implies that

  ![2](http://mathurl.com/zzkt8z8.png)

* Area of detector:  (_N_Δ_x_)<sup>2</sup>, area of primary:  π(_D_/2)<sup>2</sup>
* Solid angle subtended by the primary as seen from the detector:  Ω(primary) = A(primary)/_r_<sup>2</sup>
    * _r_ is the distance to the object, which in this case is the focal length _f_ = _f_/_#_ × _D_
    * Equation is valid for small solid angles (or object is far away)
* Solid angle subtended by the detector as seen from the primary:  Ω(detector) = Ω(FOV)
    * Because angle of incidence = angle of reflection
* Putting everything together:

  ![3](http://mathurl.com/zhavoor.png)

* This merely repeats that

  ![4](http://mathurl.com/hxv99yk.png)

**Answer:** (_D_ = 5 m) 106″, (_D_ = 10 m) 52″

## Sample Answer 
[(top)](#table-of-contents)

## Follow Up Questions 
[(top)](#table-of-contents)

This is where you list potential follow up questions and responses. All material referenced here should also be listed in [Reference Material](#reference-material).

* What kind of telescopes has these parameters?
    * Hale 5-m telescope
* What if we add an eyepiece (or a second mirror) to the system?

  ![5](http://mathurl.com/gph9xkx.png)

    * Magnification = _f_<sub>objective</sub>/_f_<sub>eyepiece</sub>

## Reference Material 
[(top)](#table-of-contents)

Add a link like this:
`[[Text|URL]]`

This will look like this: [[Text|URL]].

For books, please make note of where the book is available (Astronomy Library, Physics Library etc).