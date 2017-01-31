This is a page for responses and reference material for the seventeenth question in the [[Math and General Physics|Math and General Physics]] section.

# Table of Contents
1. [Question](#question)
2. [Responses](#responses)
3. [Sample Answer](#sample-answer)
4. [Follow Up Questions](#follow-up-questions)
5. [Reference Material](#reference-material)

## Question
[(top)](#table-of-contents)

Compare the S/N ratios between the following two cases where photon noise is dominant (assume an unresolved point source): [A] 1-minute exposure with a 10-m telescope; [B] 10-minute exposure with a 1-m telescopes.

## Responses
[(top)](#table-of-contents)

Can assume a flux F in energy per square meter per second.
The count rate is thus ![<counts>](<http://mathurl.com/juethdt.png>). If it's source-dominated, then we know that we're in the photon noise regime. Photon noise follows a Poisson distribution, implying a noise level of ![<sqrtN>](<http://mathurl.com/zheojvs.png>). Photons observed then is

![<photons>](<http://mathurl.com/jp2nvd6.png>)

where _D_ is the telescope diameter, and ![<deltat>](<http://mathurl.com/yyp4u8q.png>) is the integration time. Signal to noise assuming no sky noise is ![<sqrtNoN>](<http://mathurl.com/zem7lu7.png>). 

![<telescopes>](<http://mathurl.com/ham5kyc.png>)

This gives us ![<sqrt10>](<http://mathurl.com/jrdj8x7.png>) as the ratio of the SNR for telescope A vs telescope B. ![<sqrt10>](<http://mathurl.com/jrdj8x7.png>) is greater than 1, so a larger-diameter telescope is preferred.

This is where you put your responses to and notes on the question. Although it is recorded in the editing record, please also make a note of your name so people can ask you for clarification and follow up. All material referenced here should also be listed in [Reference Material](#reference-material).

## Sample Answer 
[(top)](#table-of-contents)

## Follow Up Questions 
[(top)](#table-of-contents)

This is where you list potential follow up questions and responses. All material referenced here should also be listed in [Reference Material](#reference-material).

Most general SNR equation (Charles):

![<snrcharles>](<http://mathurl.com/zxvyxt8.png>)

It may, however, also be (based on the linked CCD SNR doc)

![<snr2>](<http://mathurl.com/h2xvr55.png>)

Here, $N_\text{pix}$ is the number of pixels subtended by the source

$N_\text{sky}$ is the number of pixels used to measure the sky background

$n_\text{sky}$ is the sky background per pixel. That's effectively the intensity of the sky divided by the number of pixels. Usually done with an annulus.

$n_\text{dark}$ is dark current per pixel. Dark current is thermal electrons in the CCD (so-named because you get some current from the CCD even when it's dark and not illuminated).

$n_\text{read}$ is the readout noise per pixel. That's noise in the signal processing part of the instrument, and isn't Poisson-distributed, thus going as $n^2$. 

* Throughput? (i.e. time to get a certain SNR)

## Reference Material 
[(top)](#table-of-contents)

[[CCD SNR|http://www.astro.wisc.edu/~sheinis/ast500/AY500_lect5.ppt.pdf]]

Add a link like this:
`[[Text|URL]]`

This will look like this: [[Text|URL]].

For books, please make note of where the book is available (Astronomy Library, Physics Library etc).