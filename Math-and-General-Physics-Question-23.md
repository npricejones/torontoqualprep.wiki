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

### Adiv

This is actually a problematic question, and Charles's answer doesn't actually answer the question. We are asked not "is this consistent?" but rather "what is the likelihood that this is consistent?" So really, we are being asked _given the results of the earlier survey, how likely are you to observe 20 binaries?_ And therein lies the problem. We are not given the results of the earlier survey. We are only given the mean from the other survey, but not the variance. If larger surveys _always_ find a binary fraction of exactly 50%, i.e. zero variance, then no matter how you do your statistics, given those larger surveys, our results are extremely unlikely and suggest an error or a bias. Instead, we should be asking, "if we find 20 binary systems in a sample of 50, how likely is a model with a binary fraction of 50%?" Which really means, if our data says it's 20/50, how likely are you to observe a number of binaries that differs from that by 5 or more? Then the answer is that the model deviates by about 1.45 sigma (using a Bernoulli distribution), which means that you have a roughly 15% probability of deviating by 5 binary systems or more. That's generally considered insufficiently improbable to rule out that model, suggesting that a 50% binary fraction is at least not ruled out by our data. Another way to consider this question: "How likely is it that 50% is not the real binary fraction for your sampled population?" To which the answer is "85%." I think. Framing it in this way (at least as far I understand it) brings you closer to a Bayesian worldview.

## Sample Answer 
[(top)](#table-of-contents)

## Follow Up Questions 
[(top)](#table-of-contents)

Literally anything sampling-related.

## Reference Material 
[(top)](#table-of-contents)

Add a link like this:
`[[Text|URL]]`

This will look like this: [[Text|URL]].

For books, please make note of where the book is available (Astronomy Library, Physics Library etc).