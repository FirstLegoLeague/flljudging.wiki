# Folder structure
Since the application is modular we want to keep the files structured by their modules. Each part has its own folder in the _/app_-directory. Only the main application files to start the app are placed in the root-directory, _/app/*_. These files are:
* _index.html_ (root-file for the application)
* _app.js_ (root script file for the application)
* _routes.js_ (routing file for the application)
* _.htaccess_ (for directory permissions)
* _settings.xml_ (contains the settings)

Each part consists of controllers (_*.__ctrl__.js_) and html-templates (_*.__view__.html_). If some other files are needed, such as directives (_*.__dir__.js_) those also needs to placed in the corresponding folder. _**In a later stadium each folder can be converted into its own module, if needed.**_ 

***
# File structure
Each file should start with a comment containing the function of the file. Furthermore each function and declaration should have an description.
### TODO-comments
If a __*TODO*__ comment is added then also an issue should be linked by using #<issue_number>. If no issue for that todo yet exists, then add that issue.