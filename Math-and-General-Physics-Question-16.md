This is a page for responses and reference material for the sixteenth question in the [[Math and General Physics|Math and General Physics]] section.

# Table of Contents
1. [Question](#question)
2. [Responses](#responses)
3. [Sample Answer](#sample-answer)
4. [Follow Up Questions](#follow-up-questions)
5. [Reference Material](#reference-material)

## Question
[(top)](#table-of-contents)

You don't usually need to cool down the detectors for short wavelength (e.g. X-ray) observations, but it's critical to cool down the detectors in long wavelength (e.g., far-IR) observations. Why is this?

## Responses
[(top)](#table-of-contents)

###Matt

Everything emits a blackbody; thermal electromagnetic radiation in thermodynamic equilibrium.  This light has a specific spectrum that depends only on the body’s temperature, as determined by Plank’s law.

FUN FACT: The CMB is the most precisely measured blackbody in nature.

In the high-frequency limit (v>>v_max), the blackbody intensity decreases exponentially with frequency.  Long story short, a detector at room temperature will emit far more infra-red photons than X-ray photons.  Seeing as we are interested in astrophysical sources, any spuriously detected radiation from the detector (or telescope/lenses/electronics) itself is considered noise (BAD).  

Plugging in a few quick numbers (http://www.spectralcalc.com/blackbody_calculator/blackbody.php):  
- In the Far-IR (400um-700um), a detector at 300K emits 5.8e-4 photons/s/m^2  
- In X-ray (0.1nm - 100nm), a detector at 300K emits 8.2e-181 photons/s/m^2  
(This is an extremely generous band for X-rays, which should be ~ 0.01nm - 10nm.  This underflows the online calculator)  

It’s clear that for a detector at room temperature, there is a strong probability of many far-IR photons being emitted over the duration of an observation, while for X-ray the probability is near zero.

Now considering a detector cooled to liquid nitrogen temperatures:  
In the Far-IR (400-700um), a detector at 63K emits 1.4e-117 photons/s/m^2

Our cryogenically cooled far-IR detector now has close to zero probability of emitting a photon in the observation band.

### Natalie
[[PDF Response|https://github.com/NatalieP-J/torontoqualprep/blob/master/answers/price-jones/quals_mgp_q16.pdf]]

## Sample Answer 
[(top)](#table-of-contents)

## Follow Up Questions 
[(top)](#table-of-contents)

This is where you list potential follow up questions and responses. All material referenced here should also be listed in [Reference Material](#reference-material).

## Reference Material 
[(top)](#table-of-contents)

[[Wikipedia on Blackbody Radiation|https://en.wikipedia.org/wiki/Black-body_radiation]]

Add a link like this:
`[[Text|URL]]`

This will look like this: [[Text|URL]].

For books, please make note of where the book is available (Astronomy Library, Physics Library etc).