Welcome to the ui5tips wiki!

In this repository we keep a number of openui5/sapui5 samples to illustrate some tips that are more or less generically applicable to any ui5 app. We did not just make this up, we are using these ourselves in some of the applications we built over the past few years. 

# What's in this repo
Each tip is isolated, as much as possible, in a single, standalone app. All html, css, javascript and so one for such an app sits in a subdirectory of the root of the repository.

# Running the apps
To try out a particular sample app, simply expose the contents of any of these particular subdirectories via some webserver (like [nginx](https://www.nginx.com/)). As the apps load the ui resources dynamically from sap cdn, you cannot run the samples directly from file: your browser will block the loading of such external resources in this case.

Most webservers can expose webresources via a www or html directory, so you can also clone the ui5tips repository into that directory. This way can you easily try all sample apps whenever you feel like it.