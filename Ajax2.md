## Instructions

1. In your _cse322_ workspace, create a folder named _ajax2_.  Place all the work you do for this assignment in this folder.
2. Use the [GitHub Markdown API](https://developer.github.com/v3/markdown/) to perform the following functionality for users.  The user types in markdown into a textarea element.  When the user clicks the transform button, Javascript submits the text to the raw mode GitHub markdown API and renders the result.  Make requests to the following url: https://api.github.com/markdown/raw. 
3. Send me an email before the assignment deadline with a link to your workspace.  Write _ajax2 assignment_ in the subject line of the email.

Hint: Suppose _result_ is the id of a div in your page. Insert the HTML returned from Github using the following.

<pre>
document.getElementById('result').innerHTML = the-result-string
</pre>
