This is a page for responses and reference material for the twenty-third question in the [[Math and General Physics|Math and General Physics]] section.

# Table of Contents
1. [Question](#question)
2. [Responses](#responses)
3. [Sample Answer](#sample-answer)
4. [Follow Up Questions](#follow-up-questions)
5. [Reference Material](#reference-material)

## Question
[(top)](#table-of-contents)

Suppose you do an imaging search for binaries for a sample of 50 stars, and that you find companions in 20 cases. What binary fraction do you infer? Suppose a binary‐star fraction of 50% had been found previously for another sample (which was much larger, so you can ignore its uncertainty). Determine the likelihood that your result is consistent with that fraction. 

## Responses
[(top)](#table-of-contents)

### Matt

Charles’ notes cover a straightforward approach to this question.

We have a distribution of stars, for which we can infer a 40% binary fraction.  Given that the larger sample was found to have a 50% binary fraction, we can consider p(binary) = 0.5.

Our random sampling of 50 stars can be considered n=50 independent Bernoulli trials, distributed according to the binomial (Zhu eq. 310).  We can then perform a hypothesis test as to whether both samplings come from different distributions, with the null hypothesis being that they come from the same distribution.

This question then becomes, at what confidence level do we discard the null hypothesis (with 20 out of 50 stars being binaries)?

Following Zhu eq. 311, we find p(i=<20) = 0.1013.  This excludes the null hypothesis by ~1.3 sigma (with 1 sigma being p(i=<i_c) = 0.158)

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