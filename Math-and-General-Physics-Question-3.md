This is a page for responses and reference material for the third question in the [[Math and General Physics|Math and General Physics]] section.

# Table of Contents
1. [Question](#question)
2. [Responses](#responses)
3. [Sample Answer](#sample-answer)
4. [Follow Up Questions](#follow-up-questions)
5. [Reference Material](#reference-material)

## Question
[(top)](#table-of-contents)

Define and describe the 'diffraction limit' of a telescope. List at least three scientifically important telescopes which operate at the diffraction limit, and at least three which do not. For the ones which do not, explain why they do not. In both categories include at least one telescope not operating in optical/near IR wavelengths.

## Responses
[(top)](#table-of-contents)

### Matt
The ‘diffraction limit’ of a telescope is the minimum angular separation for which two sources can be distinguished.
This angle is a function of the observation wavelength and diameter of the telescope,

Theta(rad) = 1.22 x (wavelength/diameter)

For a diffraction limited telescope, the telescope’s angler resolution is equal to its diffraction limit (limited only by the optical power).  Many observations from Earth are ‘seeing-limited’ due to atmospheric effects, where the angular resolution is far lower than the diffraction limit.

A lens’/mirror’s circular aperture is analogous to a two-dimensional version of the single-slit experiment.  Light passing through the lens/mirror interferes with itself creating a ring-shape diffraction pattern, known as the Airy pattern, if the wavefront of the transmitted light is taken to be spherical or plane over the exit aperture.

Diffraction Limited:
- South Pole Telescope
- Hubble Telescope (near diffraction limited)
- Arecibo

Non-diffraction Limited:
- Subaru (distortion from atmosphere)
- Chandra (difficulties in figuring and polishing the optics of grazing incident telescopes for for short wavelengths.  i.e. X-ray scattering from surface roughness)
- VLA (interferometer, better than diffraction limit of individual dishes)

http://cnx.org/contents/9ANhisjh@5/Limits-of-Resolution-The-Rayle  
http://www.astro.cornell.edu/academics/courses/astro201/diff_limit.htm  
https://en.wikipedia.org/wiki/Angular_resolution  
https://en.wikipedia.org/wiki/Diffraction-limited_system  
http://spie.org/newsroom/0011-proposed-x-ray-telescope-offers-very-high-angular-resolution  

## Alysa

The diffraction limit is the minimum angular resolution at which a telescope with perfect optics can distinguish between two point sources. This is due to the inherent diffraction of the sources' wavefronts caused by the telescope's aperture.

The diffraction limit is wavelength-dependent and is approximately

theta(radians)=lambda/D (lambda is the wavelength and D is the aperture diameter; same units)
note: conversion between radians and arcsec is ~1 radian = 200 000"

Telescopes operating at diffraction limit:
- Hubble
- Herschel
- Aricebo (radio)

Telescopes not operating at diffraction limit:
- Chandra (X-ray telescope) 
  The diffraction limit for x-rays is extremely small e.g. theta~1e-9~.2mas for Chandra
  This is hard to achieve with the way that Chandra works (x-rays scatter off plates along the sides of the telescope)
- Kepler
  The FOV is ~12deg and plate scale is ~4"/pixel. The diffraction limit at 865nm with a 0.95m telescope is ~.2"
  For Kepler's science, having a large FOV is more important than achieving high-resolution.
  (https://kepler.nasa.gov/science/ForScientists/papersAndDocumentation/SOCpapers/fpg-copyright.pdf)
- Keck
  Without the use of adaptive optics, atmospheric distortion of wavefronts results in a seeing of ~0.2-1". With adaptive optics, the diffraction limit at 5micron for a 10m telescope is ~0.1"

Extra information:
- With perfect optics, diffraction of a point source from a circular aperture results in an Airy disk. This is done using the Fraunhofer (far field - plane waves) approximation. The resulting intensity pattern is ~(J_1)^2. The angular radius of the central spot/peak (which has 84% of the total power) is 1.22lambda/D (d is the diameter of the aperture). Thus, the definition of the diffraction limit is when a second point source falls on the first angular distance at which the pattern intensity is zero. (Observational Astronomy, Sutton)
- This is for perfect/ideal optics, which ignores any aberrations of lenses or mirrors which will distort wavefronts.
- Real sources aren't individual point sources, but stars are effectively point sources.
- Telescopes with a Cassegrain focus (or anything else blocking light at the centre of the aperture) will have a different diffraction pattern.
- Diffraction limit is defined by the aperture size and the real resolution that a telescope operates at is its plate scale. The actual science goals may not require a large, diffraction limited telescope (e.g. all-sky surveys)
- Interferometry works great for radio telescopes, but is extremely difficult at optical wavelengths. Adaptive optics is typically done at NIR wavelengths rather than optical wavelengths. For optical astronomy requiring high angular resolution (i.e. large, diffraction limited telescopes), space is best.
- I have no idea how radio telescopes work, but if you mention Aricebo someone will almost certainly ask follow up questions if they sense that you have no idea how radio telescopes work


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