## Instructions

1. In your _cse322_ workspace, create a folder named _ajax_.  Place all the work you do for this assignment in this folder.
2. Read steps 1 and 2 of the [Mozilla tutorial on Ajax](https://developer.mozilla.org/en-US/docs/AJAX/Getting_Started).
3. Do step 3 of the [Mozilla tutorial on Ajax](https://developer.mozilla.org/en-US/docs/AJAX/Getting_Started).  Place your code in files named _step3.html_ and _test.html_.
4. Do step 4 of the [Mozilla tutorial on Ajax](https://developer.mozilla.org/en-US/docs/AJAX/Getting_Started).  Place your code in files named _step4.html_ and _test.xml_.
5. Read about [the JSON data representation format](http://json.org/).
6. Do step 5 of the [Mozilla tutorial on Ajax](https://developer.mozilla.org/en-US/docs/AJAX/Getting_Started).  Place your code in files named _step5.html_ and _test.php_. You can use the following code for the contents of test.php.
<pre>
&lt;?php 
    $array = [
        "userData"       => $_POST['userName'], 
        "computedString" => "Hello, " . $_POST['userName']
    ];
    echo json_encode($array); 
?>
</pre>
4. Send me an email before the assignment deadline with a link to your workspace.  Write _ajax assignment_ in the subject line of the email.
