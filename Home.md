# Welcome to the savings-calculator-app wiki!
This page will explain how the code works for this project.

## The HTML
**code:**
[`<meta charset="UTF-8">`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/meta)
[`<meta name="viewport" content="width=device-width, initial-scale=1.0">`](https://www.w3schools.com/html/html_responsive.asp)
[`<title>Test Scores App</title>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/title)
[`<link rel="stylesheet" href="style.css">`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/link)
[`<script src></script>`](https://www.w3schools.com/tags/att_script_src.asp)
[`disabled`](https://www.w3schools.com/tags/att_input_disabled.asp)
***

 The Html document contains the HTML, link to the css for the page and script src for the JavaScript. In the head section you will find the meta elements, title element,link element and script element that brings in the JavaScript.

 Following the head element is the body element which contains the contents of the page. Within the body element there is a main element and an h1 element. After the h1 element there are label, inputs, and span elements to get the information. Notice that the span elements have a non breaking space (&nbsp;). This is there because it will create a text node that the error message will go to.

## The CSS
**code:**
[`*`](https://www.w3schools.com/cssref/sel_all.asp)
[`CSS Box Model`](https://www.w3schools.com/css/css_boxmodel.asp)
***

The CSS begins with the `*` selector, I used this to set the padding and margin of all elements to 0 so I could have more control over the style and keep it consistent among browsers. I am not too worried about the CSS just because this project is more about JavaScript so styling will be kept to a minimum.

Following the `*` selector I applied styles to the body, main element, h1 element, label element and input elements. By looking at the CSS we can see that I changed fonts, colors, backgrounds, padding, alignments and width etc.


## The JavaScript
**code**:
[`use strict`](https://www.w3schools.com/js/js_strict.asp)
[`Function Expression`](https://developer.mozilla.org/en-US/docs/web/JavaScript/Reference/Operators/function)
[`toFixed()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/toFixed)
[`parseFloat()`](https://www.w3schools.com/jsref/jsref_parsefloat.asp#:~:text=The%20parseFloat()%20function%20parses,number%2C%20not%20as%20a%20string.)
[`conditional statements`](https://www.w3schools.com/js/js_loop_for.asp)
[`Js Best Practices`](https://www.w3schools.com/js/js_best_practices.asp)
[`JS Style guide`](https://www.w3schools.com/js/js_conventions.asp)
[`indexOf()`](https://www.w3schools.com/jsref/jsref_indexof.asp)
[`substring(start, end)`](https://www.w3schools.com/jsref/jsref_substring.asp)
***

At first you will see the `use strict` directive which makes it easier to write secure JS code by throwing errors that otherwise wouldn't show. For example, with strict mode you cannot use variables that have not been declared. Following the strict directive function expression that will calculate, format, process and clear the entries. Moving on, there is a function expression that returns an element with the specified id. I used this because it is easier to type $ instead of document.getElementById() each time I wanted to get an element by their id.

After the page has loaded the window.onload event handler will set the events that will trigger the processEntries, and clearEntries functions. Then the focus will be set to the investment box.

When the calculate button is clicked the processEntries will set a set the variables that are going to be used. The investment,years, and rate values will be stored in variables and a boolean value will stored in a variable that will check the validation. Then, each value will be checked by a conditional statement to make sure that the numbers are within the validation conditions. When the condition is not met, an error message will be placed in the span element it belongs to and the isValid flag will be set to false and the program will stop until the user has fixed the errors. If all the conditions pass, the calculateFV function is called and three arguments will be passed to it for the calculations.

The calculateFV function expression will use the 3 parameters to calculate the investment value. First, a variable needs to be declared that will store the initial investment amount that will grow. The loop will add the initial investment plus the rate after a period of years. So the futureValue will keep increasing until the number of years is reached. The the value needs to be formatted 2 decimal places so the numbers are not to large. Finally, the value is returned and stored in the futureValue variable in the processEntries local scope.

Before this value is displayed on the page, it needs to be formatted with dollar signs, and commas by the formatFV function. This function takes in the futureValue as a parameter and the uses it as an argument. To format the futureValue, the place of the decimal needed to be found so that the cents, hundreds, thousands, and millions place could be found. The `indexOf method` of the string object was used to find the location of the decimal. Then to find the other values, the `substring() method` was used to extract the characters between the starting and ending indices and return the new substring. 

To get the thousands and millions place, a conditional statement had to be used that if the decimal location was less than 6 characters then the thousands place would be found and the millions place would be set to a empty string. Otherwise, if the decimal location was greater than 6 character length the thousands and millions could be extracted.

Another conditional statement was used to format the value if the decimal location was greater than or equal to 7 that would include the millions place. If not, only include the thousands place in the formattedValue. Then this value was returned and displayed on the page by the processEntries Function.

One of the interesting parts of this application is that the variables are local scoped within the function, keeping the global scope mostly clean.