This is a page for responses and reference material for the twenty-first question in the [[Stars and Planets|Stars and Planets]] section.

# Table of Contents
1. [Question](#question)
2. [Responses](#responses)
3. [Sample Answer](#sample-answer)
4. [Follow Up Questions](#follow-up-questions)
5. [Reference Material](#reference-material)

## Question
[(top)](#table-of-contents)

Explain the effects of an atmosphere on a planet’s surface temperature and the position of the “habitable zone”. What special considerations must one make for habitability around M-type stars?

## Responses
[(top)](#table-of-contents)

First, some key, basic points:

* When we talk about "habitability", we're usually talking about conditions under which most aerobic (oxygen-breathing) Earth life could survive and reproduce. That generally means local surface temperatures above freezing (yes, organisms like humans routinely survive at -40 C, but with very few exceptions most such organisms need periods above freezing, and had to evolve adaptation to make their body temperatures warmer than the ambient environment. Warm-bloodedness is an evolutionary adaptation, and was preceded by cold-bloodedness--so it's unlikely that pre-mammalian (or even pre-dinosaur) Earth life could have survived in perpetually cold areas), with liquid water, and an oxygenated atmosphere. This is a profoundly narrow definition of 'habitable'. Even on Earth, most organisms actually thrive in conditions outside that. But the ones we commonly see and think of as Earth's inhabitants (i.e. humans, raccoons) need temperate conditions and liquid water. More importantly, we have very little idea how to identify other forms of life, so we stick to what we know. This is the basis of NASA's "follow the water" doctrine. 

* An "atmosphere" means a gaseous envelope, not necessarily composed of nitrogen, oxygen, and carbon dioxide. Bodies in our solar system with significant atmospheres include but are not limited to: Earth, Venus, Mars, Jupiter, Saturn, Uranus, Neptune, and Pluto. Many smaller bodies have very thin, tenuous atmospheres, including the Moon and Mercury (Mercury's is made of metal vapors sublimated off the surface). 

* As our experience on Earth shows, the actual surface temperatures of a planet can vary wildly. Therefore, generally, when we're talking about the surface temperature of a planet in the context of habitability, we're talking about the global annual average surface temperature--one value for the entire planet which mostly only changes as a result of changes in Earth's albedo, the amount of sunlight we get from the sun, and changes in the greenhouse effect. Smaller effects, like volcanism, changes in sea ice due to ocean circulation, tectonic drift, etc all manifest in those larger, more global effects (greenhouse effect and albedo respectively). So as we consider things that impact habitability, we need to consider those three things:

  * Greenhouse effect
  * Albedo
  * Incident stellar flux (variously, insolation, instellation, etc). The Earth currently receives about 1367 W/m^2. The flux received at a distance _d_ from the sun is thus

   ![<flux>](<http://mathurl.com/le3puyh.png>)

Now note that liquid water, at 1 bar of atmosphere (100,000 Pascals, or N/m^2), exists between 0 and 100 C, or 273.15 and 373.15 K. This is actually a little larger, since salt lowers the freezing point. Typical seawater freezes at -2.6 C, or 270.55 K. 1 atm of pressure (what Earth has) is 1.01325 bars. Therefore, as a first approximation, we can define the habitable zone as that region with surface temperatures between 270.55 and 373.15 K. Closer in, and all the water boils off the surface, leading to a thick heavy atmosphere, potentially water loss through atmospheric escape (i.e., water molecules are lighter than the background atmospheric gases, and therefore take on high kinetic energies, and a substantial part of the thermal distribution tail exceeds escape velocity), and Venusian surface conditions. Farther out, and water exists only as vapor or solid ice.

We can, as a zeroth-order approach, calculate the effective (or equilibrium) temperature of a planet with albedo a and radius R, orbiting at a distance d, subject to a flux F from a star of luminosity L. We simply assume a blackbody, and equate the energy absorbed with that emitted:

![<Teff>](<http://mathurl.com/ku7kze2.png>)

For Earth (radius 6731 km, d = 1 AU, F = 1367 W/m^2, albedo of about 0.3), this is about 255 K. Obviously, the average surface temperature of Earth is not -18 C, so we know this is not the whole story.

As a more general case, we can suppose that planets might not be perfect blackbodies, and instead have some emissivity, determined by atmospheric effects. We can also note that they rotate with a range of speeds, so the radiating area might also be different. For a fast-rotating planet like Earth, the ratio of areas is 1/4; for tidally-locked planets it's 1/2, and the substellar point of a tidally-locked planet(which can be approximated as a flat plane normal to the incident light) has a ratio of 1. Then the more general expression for the effective temperature is

![<Teff_gen>](<http://mathurl.com/kyvgzbe.png>)

For Earth, assuming an emissivity of 0.96 (decent assumption, most surfaces are between 0.9 and 1), this gives an effective temperature of 258 K. For Venus, it's 227 K.  

Additional complications: note that only part of the surface is used in the absorption calculation, so the average incident flux at the top of the atmosphere, taking into account Earth's spherical geometry, is about 342 W/m^2. Throw in albedo effects, and about 240 W/m^2 on average is available for warming the surface.

So what gives? While we've neglected internal heating like radioactive decay and tidal forces, those are minor contributions. The answer: **the greenhouse effect**. Various atmospheric chemical species, like water vapor, CO2, methane, ozone, etc can be more opaque in infrared than visible wavelengths. Therefore, incident light reaches the surface unimpeded, but when the planet re-radiates that energy in the infrared, the atmosphere reflects it back to the surface. For the Earth, the 



This is where you put your responses to and notes on the question. Although it is recorded in the editing record, please also make a note of your name so people can ask you for clarification and follow up. All material referenced here should also be listed in [Reference Material](#reference-material).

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