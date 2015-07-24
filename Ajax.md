Do the [Mozilla tutorial on Ajax](https://developer.mozilla.org/en-US/docs/AJAX/Getting_Started).  

Place your work in a folder named _ajax_ inside your Cloud9 workspace.

There are 5 steps in the tutorial.  For steps 3, 4 and 5 you should create files named as follows:

* step 3: step3.html and test.html
* step 4: step4.html and test.xml
* step 5: step5.html and test.php

You can use the following code for the contents of test.php.

<pre>
&lt;?php 
    $array = [
        "userData"       => $_POST['userName'], 
        "computedString" => "Hello, " . $_POST['userName']
    ];
    echo json_encode($array); 
?>
</pre>

When you have completed the assignment, send me a link to your workspace in an email with subject line "ajax assignment".
