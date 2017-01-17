This is a page for responses and reference material for the second question in the [[Math and General Physics|Math and General Physics]] section.

# Table of Contents
1. [Question](#question)
2. [Responses](#responses)
3. [Sample Answer](#sample-answer)
4. [Follow Up Questions](#follow-up-questions)
5. [Reference Material](#reference-material)

## Question
[(top)](#table-of-contents)

A two-element interferometer consists of two telescopes whose light is combined and interfered. Sketch the response of such an interferometer to a nearby red giant star, as a function of the (projected) separation between the two telescopes. The red giants subtends one-fiftieth of an arcsecond on the sky, and the telescope operates at a wavelength of 2 microns.

## Responses
[(top)](#table-of-contents)

Simplest interference example is Young's double-slit experiment. A source at a far away distance can be observed through two telescopes separated by vector B. If s is the unit vector pointing toward the source, the path delay between receiving signal from the source at the telescopes is B.s and the phase delay is k(B.s) where k is the wave number ![<rstar>](<http://mathurl.com/hb5o53m.png>).
Figure below shows a diagram of the configuration.
![Extended source interference diagram](http://www.cita.utoronto.ca/~bahmanya/qual_images/Screen%20Shot%202017-01-17%20at%2011.58.55%20AM.png)

If the electric field received at the first telescope is E, then the electric field received by the second telescope would be ![<rstar>](<http://mathurl.com/hlflb5t.png>). Then, since we have an extended source we can add the fringe patterns to obtain a response function of the form below:
![<rstar>](<http://mathurl.com/hxpv4mk.png>)

where ![<rstar>](<http://mathurl.com/jjbtyfp.png>) is the vector in the direction of a specific part of the source.
Since b which is the projection of B is parallel to ![<rstar>](<http://mathurl.com/zn58trn.png>), we can write the response function as:

![<rstar>](<http://mathurl.com/zebjhcs.png>)
where the first exponent is taken out of integral as it only depends on the geometry.
Then, we can move to (u,v) coordinates. We can assume ![<rstar>](<http://mathurl.com/z2qv352.png>) and ![<rstar>](<http://mathurl.com/hsgzewq.png>) and then we will have ![<rstar>](<http://mathurl.com/gn39rlk.png>). This will make the response function as below:

![<rstar>](<http://mathurl.com/hjw5ghd.png>)

(Anita)

We can solve this for our case by making following assumptions. 
The star is a gaussian, so ![<rstar>](<http://mathurl.com/hf2ehyl.png>). Here, the ![<rstar>](http://mathurl.com/gshxqww.png) and ![<rstar>](http://mathurl.com/hhm85hy.png). s straight up so B.s term goes away. This also makes b = B. So now we have, (look at Charles' note. Too long to type it here.)

(Ayushi)

## Sample Answer 
[(top)](#table-of-contents)

## Follow Up Questions 
[(top)](#table-of-contents)

How does this equation is different if you are dealing with finite frequency range?

Now you have a delta(nu) term centred at nu_c. (see the attached link.)

How does the rotation of the earth represnted in uv plane?

(upload the images). Higher the latitude, more circular the path on (u,v) plane. At 0 latitude, path on (u,v) place is vertical lines.

Why is interferometry useful?

It gives the high resolution images of the sky by providing you with the larger baseline. So the effective resolution is theta ~ lamba/baseline.

What are some common interferometer?

In the radio, there is VLA, Giant Metre-wave Radio Telescope (GMRT), Low Frequency Array (LOFAR), and
the Atacama Large Millimetre Array (ALMA) (the Square-Kilometre Array (SKA) will be built in the next few
decades). In the optical, there are the CHARA (Center for High Angular Resolution Astronomy) Array and the
COAST (Cambridge Optical Aperture Synthesis Telescope) array, which also works in the near-IR. (Copied this from Charles')


(Ayushi)

## Reference Material 
[(top)](#table-of-contents)

[[Principles of Interferometry|http://www.jb.man.ac.uk/~njj/int.pdf]]

Read the following link if you don't understand how to deal with extended objects. It explains how to get the correlated signal of a point source. 
[[Introduction to Interferometry|http://www.cv.nrao.edu/course/astr534/Interferometers1.html]]


For books, please make note of where the book is available (Astronomy Library, Physics Library etc).