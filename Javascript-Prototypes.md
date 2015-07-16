## Overview

The purpose of this assignment is to learn about Javascript's prototypal inheritance mechanism. The focus will be on using inheritance in client-side code that interacts with the document object model (DOM).

## Reading

Read [Prototypal inheritance](http://javascript.info/tutorial/inheritance) and [Understanding JavaScript Prototypes](http://javascriptweblog.wordpress.com/2010/06/07/understanding-javascript-prototypes/).

## Instructions

Place your work for this assignment in a folder named _prototype_ in your Cloud9 workspace.

Study the following code.

~~~~
<html>

<head>
  <meta charset="UTF-8">
  <title>Screen Constructor</title>
  <style>
    #login-screen, #menu-screen {
      display: none
    }
  </style>

</head>

<body>

<div id="loading-screen">
  Loading ...
</div>

<div id="login-screen">
  Username: <input id="login-username-box" type="text" size="20" /> <br>
  Password: <input id="login-password-box" type="password" size="20" /> <br>
  <button id="login-submit-btn">Login</button>
</div>

<div id="menu-screen">
  <p>This is the menu screen.
     Normally, there would be a menu of choices.
     But this is a stub, so you can only logout from here.
  </p>
  <button id="menu-logout-btn">Logout</button>
</div>

<script>
// Create one global object to hold all application data and logic.
var app = {
  screens: {},   // application screens
  Screen: null   // screen constructor
};

// Start the definition of the Screen constructor.
app.Screen = function(id) {
  this.id = id;
};

// Define a "static" variable to refer to the currently active screen.
app.Screen.currentScreen = null;

// Define a function that Screen instances inherit.
app.Screen.prototype.getDiv = function() {
  return document.getElementById(this.id);
};

// Define another function that Screen instances inherit.
app.Screen.prototype.show = function() {
  if (app.Screen.currentScreen) {
    app.Screen.currentScreen.getDiv().style.display = 'none';
  }
  this.getDiv().style.display = 'block';
  app.Screen.currentScreen = this;
};

// At this point, definition of the Screen constructor is done.

// Create the screen instances.
app.screens.loading = new app.Screen('loading-screen');
app.screens.login = new app.Screen('login-screen');
app.screens.menu = new app.Screen('menu-screen');

// Initialize the currentScreen variable.
app.Screen.currentScreen = app.screens.loading;

// Set a click event handler for the login button in the login screen.
document.getElementById('login-submit-btn').onclick = function() {
  app.screens.loading.show();
  // Simulate a login process that takes 1 second.
  // Transition to menu screen after login completes.
  setTimeout(function() { app.screens.menu.show(); }, 1000);
}

// Set a click event handler for the logout button in the menu screen.
document.getElementById('menu-logout-btn').onclick = function() {
  app.screens.login.show();
};

app.screens.login.show();
</script>

</body>
</html>
~~~~

Place the above code in a file named index.html in the assignment folder (_prototype_). Load the file in your browser and observe its behavior.

## Add a Game Play Screen

Define an additional screen in index.html named _gameplay_.

Add a "Play Game" button to the menu screen. When the user clicks the play game button, transition to the game play screen.

Include an "Exit" button in the gameplay screen. When the user clicks the exit button, transition directly to the menu screen.

## Add a Hide Method

The example Screen constructor has two methods that instances inherit: _getDiv_ and _show_. Add a third method named _hide_ that when called sets the display attribute of the screen's div to _none_.  In addition to running correctly, make sure that your code makes sense from a readability point of view.

Use the above method to simplify the show method as follows.

~~~~
app.Screen.prototype.show = function() {
  if (app.Screen.currentScreen) {
    app.Screen.currentScreen.hide();  // revised code
  }
  this.getDiv().style.display = 'block';
  app.Screen.currentScreen = this;
};
~~~~

## Publish Your Work

When you have completed work on this assignment, send me a link to the file you developed according to the instructions.

