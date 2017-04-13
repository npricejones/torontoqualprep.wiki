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

This is where you put your responses to and notes on the question. Although it is recorded in the editing record, please also make a note of your name so people can ask you for clarification and follow up. All material referenced here should also be listed in [Reference Material](#reference-material).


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

For Earth (radius 6731 km, d = 1 AU, F = 1367 W/m^2, albedo of about 0.3), this is about 255 K. Obviously, the average surface temperature of Earth is not -18 C (it's 288 K, or about 15 C), so we know this is not the whole story.

As a more general case, we can suppose that planets might not be perfect blackbodies, and instead have some emissivity, determined by atmospheric effects. We can also note that they rotate with a range of speeds, so the radiating area might also be different. For a fast-rotating planet like Earth, the ratio of areas is 1/4; for tidally-locked planets it's 1/2, and the substellar point of a tidally-locked planet(which can be approximated as a flat plane normal to the incident light) has a ratio of 1. Then the more general expression for the effective temperature is

![<Teff_gen>](<http://mathurl.com/m4wxmkb.png>)

For Earth, assuming an emissivity of 0.96 (decent assumption, most surfaces are between 0.9 and 1), this gives an effective temperature of 258 K. For Venus, it's 227 K.  

Additional complications: note that only part of the surface is used in the absorption calculation, so the average incident flux at the top of the atmosphere, taking into account Earth's spherical geometry, is about 342 W/m^2. Throw in albedo effects, and about 240 W/m^2 on average is available for warming the surface.

So what gives? While we've neglected internal heating like radioactive decay and tidal forces, those are minor contributions. The answer: **the greenhouse effect**. Various atmospheric chemical species, like water vapor, CO2, methane, ozone, etc can be more opaque in infrared than visible wavelengths. Therefore, incident light reaches the surface unimpeded, but when the planet re-radiates that energy in the infrared, the atmosphere reflects it back to the surface. For the Earth, this effect is equivalent to if there were no atmosphere, and the incident flux were 847 W/m^2, or if the albedo-adjusted flux reaching the surface were an average of about 200 W/m^2 higher. That's a very significant effect. This also why Venus's surface temperature is 735 K--Venus has an enormous atmosphere, about 89 bars of CO2 in a 92-bar atmosphere. Earth has about 0.34-0.4 millibars of CO2, out of a 1.01325-bar atmosphere. The actual physics that determine how the surface temperature responds to changes in greenhouse gases are highly nonlinear; this is the main source of uncertainties in climate models.

**Factors that affect the nonlinearity of the climate's response:**

* Ocean heating--the Earth's oceans circulate and transport heat, absorb CO2, and absorb and hold heat.
* The amount of sea ice is very sensitive to temperature, and is the primary source of variability in Earth's albedo--this results in the sea ice/albedo feedback effect, where melting sea ice reduce the albedo, further increasing the surface temperature, leading to more melting, etc, and the reverse, where increasing sea ice increases the albedo, reducing the temperature more, etc.
* Clouds both absorb and reflect radiation, contributing both to the Earth's albedo and its greenhouse effect, and the amount of cloud coverage is sensitive to temperature, as it's driven by both evaporation rates and condensation rates at given temperatures.
* At low instellations and high CO2 partial pressures, CO2 can condense into clouds, which similarly both absorb and reflect radiation.

Therefore, the only way to reliably estimate the extent of the habitable zone is with numerical climate models. Conventionally, then, the definition of the habitable zone as used in planetary climate is thus:

**The region in which liquid water can exist at the surface, defined at the inner edge by the point where numerical models find a runaway greenhouse effect leading to Venusian conditions, and defined at the outer edge as the point at which numerical models find that reflectance by CO2 clouds means that increasing the amount of greenhouse gases does not lead to increased warming, and the greenhouse effect is therefore unable to prevent total glaciation.**

This will obviously be different for every planet, as it varies with planetary mass, land fraction and distribution, ocean size and characteristics, atmospheric depth and composition, etc. Conventionally, for exoplanetary systems, we use estimates for Earth analogs.  

Factors that further complicate this:

Climates may or may not be unstable, depending on the stability of the atmospheric state. An atmosphere high in CO2 may, for example, be unstable in that state if silicate weathering is allowed to draw down CO2 faster than volcanic outgassing is able to replenish it. This is somewhat uncertain, but could reduce the size of the habitable zone (on the outer edge) by as much as a factor of 1/2 for Earth's outgassing rate. Silicate weathering is in general a temperature-dependent effect that requires liquid water and rain. The specific interaction between mantle outgassing and CO2 deposition is highly uncertain and probably nonlinear. 

### Complications for M Dwarfs:

There are few things that make Earth calculations poorly-applicable for planets around M Dwarfs:

* Because these stars are dim, the habitable zone tends to be a small fraction of an AU from the parent star. This means that tidal interactions between planet and star become significant, and most rocky planets become tidally-locked on short timescales. This means that only one side of the planet ever receives radiation from the star, and heat is generally only inefficiently transported to the night side. This means that the possibility of the atmosphere "freezing out" onto the night side and collapsing is significant. Therefore, the planet must have sufficient atmosphere and oceans to drive heat transport to the night side to prevent this. 

* M dwarfs emit much more toward the infrared than the visible. Liquid water and water ice have similar albedos in the infrared, as opposed to the visible where their albedos are wildly different. This means the sea ice/albedo feedback is much less pronounced. Water vapor clouds also have a different response--and since the substellar point is stationary, an ocean-covered planet will have permanent cloud and storm formations on the day-side where the incident heat drives evaporation.

* M dwarfs tend to be much more active, with frequent and extremely powerful flares and storms and high UV emission. This can be bad for two reasons:

  * Without a strong magnetic field, the planet could be subject to atmospheric stripping due to strong and often supersonic winds from the parent star.

  * Ozone, which will already be produced at lower rates due to reduced incident visible light, will be destroyed by the UV radiation. With barely any protection from UV radiation, the surface could be irradiated and uninhabitable. 

### Tl;dr

* Heavy atmospheres with stronger greenhouse effects (mainly driven by water vapor, CO2, and methane) result in higher surface temperatures. Such planets have habitable zones further from their stars. There's an outer limit to this, as beyond a certain point greenhouse gases condense and stop warming the surface.

* Rocky planets around M dwarfs are typically tidally-locked, so half the planet never sees any light, and the other half always sees light.

* M dwarfs emit in the infrared, as opposed to G dwarfs which emit in the visible, so planetary albedo responses are different.

* M dwarfs are very active and give off strong flares and UV flux.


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