Do the [Mozilla tutorial on Ajax](https://developer.mozilla.org/en-US/docs/AJAX/Getting_Started).  

Place your work in a folder named _ajax_ inside your Cloud9 workspace.

Send me a link to the Web page with your solution.

<pre>
&lt;?php 
    $array = [
        "userData"       => $_POST['userName'], 
        "computedString" => "Hello, " . $_POST['userName']
    ];
    echo json_encode($array); 
?>
</pre>
