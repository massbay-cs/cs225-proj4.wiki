# Important #

Many IDEs, including IntelliJ, have the ability to reformat (clean up) an entire file or project with a single click.  **Don't do that--it will break git!**  Reformatting needs to be done separate from other tasks at a time when nobody is working on the affected code, otherwise there will be merge conflicts everywhere.  Plus, it makes it difficult to track what has actually changed when real changes are mixed with formatting changes.  **Resist the temptation to clean up code that you're not working on, even when it's in the same file.**

# Configuring IntelliJ #

1. Clone the git repository using a tool with which you're comfortable.  You must use git!
2. Open the project by clicking `File -> Open...` and selecting the folder that you cloned through git.
3. After opening the project, if prompted about adding Maven or enabling auto-import for Maven, make sure you choose add/enable everything.  This only applies to any dialogs mentioning Maven or pom.xml.
4. Open the Maven tool window: `View -> Tool Windows -> Maven Projects`
5. Click the Reimport button on the toolbar.  With the dark theme, the Reimport button looks like a typical refresh button with light blue arrows.  It's the leftmost button in the window.
6. Expand the Maven project.  You should see three folders: Lifecycle, Plugins, and Dependencies.
7. Expand the Lifecycle folder.
8. Double-click the `compile` goal within the Lifecycle folder.
9. Let Maven do its thing.  If you are on the master branch, it should eventually compile successfully.  Even if it doesn't, you should now have all the necessary dependencies to work on the project.  If you're still seeing a lot of weird errors in the source code, make sure you have JDK 8 installed.
10. You can close the Maven window if you'd like.
11. To compile and run the project quickly in the future, click `Run -> Debug`.  The first time you do this, Debug will be disabled; you'll need to select the "main" class by choosing `Run -> Debug...` instead.
12. If new dependencies are added in the future, you may need to repeat this process starting at step 4.

# Troubleshooting #

* Don't import the project, add existing code, etc.  If you've done this incorrectly, you'll need to close the project, delete the folder, re-clone the project, and start again.
* If you've downloaded the repository as a ZIP/tarball rather than cloning it with git, you'll need to delete everything and clone a fresh copy.  You are missing important files.
* Do you have JDK 8 installed and configured?  Go to `File -> Project Structure...`.  Select the `Project Settings -> Project` category.  Ensure that `1.8` is selected in the Project SDK dropdown.  If 1.8 is unavailable, you'll need to install it manually and configure it using the `New...` button.