This page explains the layout of a page for an individual question and provides instructions for some basic actions.

To start, to edit any page, you must first be listed as a collaborator on the repository. The current person to ask about this is Natalie. Once you are a collaborator, hit the grey edit button at the right of the page to begin editing.

Feel free to look at the Markdown for this page in edit mode, but please don't remove content here. If you have other useful tips, add them in the appropriate section and update the Table of Contents accordingly.

# Table of Contents
1. [Question](#question)
2. [Responses](#responses)
    1. [Nested Lists](#nested-lists)
    2. [Adding Equations](#adding-equations)
    3. [Adding Drawings](#adding-drawings)
3. [Sample Answer](#sample-answer)
4. [Follow Up Questions](#follow-up-questions)
5. [Reference Material](#reference-material)

## Question
[(top)](#table-of-contents)

This is where we write the question, please don't modify it.

## Responses
[(top)](#table-of-contents)

This is where you put your responses to and notes on the question. Although it is recorded in the editing record, please also make a note of your name so people can ask you for clarification and follow up. All material referenced here should also be listed in [Reference Material](#reference-material).

### Nested Lists

If you make a response to a question, please make it a bullet point and include your name so people know who to ask for clarification or follow up. If you wish to make an additional list within your response you will need to nest your list. Markdown requires four spaces for indentation, so an example response might look like this:

    * Initial statement - Author

        * Elaboration

        * Additional point

        * Citation

        * Useful website

### Adding Equations
[(top)](#table-of-contents)

This Github wiki has no native support for latex equations. You can either learn to write equations in Markdown, or you can use [[this website|http://mathurl.com/]] to generate a URL for an image of an equation of your choosing. 

To use the website 
* enter the latex for the equation you want
* click the 'make mathURL' button in the bottom left
* copy the URL and append .png to the end
* type `![<equation name>](<mathURL.png>)` in the Markdown editor

Here is an example equation - the quality is not stellar but hopefully is good enough to communicate the point.

![sample equation](http://mathurl.com/5euwuy.png)

You can also just enter raw latex in the following way: 

    `\zeta(s) = \sum_{n=1}^\infty \frac{1}{n^s}`

### Adding Drawings
[(top)](#table-of-contents)

Adding images is slightly more complicated if they are not already hosted somewhere on the web. I can suggest [[this website|https://sketch.io/sketchpad/]] for quick sketches. It allows you to download any image you make. 

To keep the wiki as compact as possible and avoid broken links, 
* fork this repository
* upload your image to your fork in the images directory
* submit a pull request for me to merge your image 
* once the merge has taken place, find the link to the raw version of the file in my repository (i.e., go to the image on the github website, right click on it and select _View Image_ or similar, then copy the URL)
* add your image in the following way:

`![<image description>](url/<filename.png>)`

Here is what image embedding looks like:

![sample drawing](https://raw.githubusercontent.com/NatalieP-J/torontoqualprep/master/images/drawing.png)

These steps apply to any local image files you wish to upload.

## Sample Answer 
[(top)](#table-of-contents)

This is where we collectively compose what we feel is an appropriate response for the 3 min initial answer period. Please don't modify it without the consensus of all wiki-users.

## Follow Up Questions 
[(top)](#table-of-contents)

This is where you list potential follow up questions and responses. All material referenced here should also be listed in [Reference Material](#reference-material). Example:

* Follow up question - Author
    * Response to follow up

## Reference Material 
[(top)](#table-of-contents)

Add a link like this:
`[[Text|URL]]`

This will look like this: [[Text|URL]].

For books, please make note of where the book is available (Astronomy Library, Physics Library etc).