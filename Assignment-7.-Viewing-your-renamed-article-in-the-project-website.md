####Add your article to the site index
Now that you've renamed your article `.xml` file, we have to change the name in one more place - in the `site.json` file.
* From your main `lyriclamap` repository page, navigate to the `config` directory.
* Open the file named `site.json`.
* Before we open the file to edit, scroll down to line 70. This is the section where we add the file names of new articles so the framework will index them and display on our webpage. See the `myarticle.xml` filename? We'll need to edit this to reflect the new filename.
* Study the syntax here. Do you see the articles listed there? Each new article (file name) is entered on a new line and enclosed in quotation marks. Also notice that each line ends with a comma with the exception of the last line. This syntax is important!
* Now, click on the pencil icon in the top right corner to edit your `site.json` file.
* Scroll down to the articles section and change `myarticle.xml` to your new filename. Be sure not to alter the syntax of anything else here.
* Once you've done this, scroll down to the bottom, make sure "Commit directly to the gh-pages branch" option is selected, then click on the "Commit changes" button.

##View your site with your new article
* Remember, you can view your project website from the "Settings" menu.
* Just click on "Settings" in the right column, scroll down to the GitHub Pages box, and click on the link to your published site. 
* Does your site still load?
* Now click on the "hamburger" menu near the top of the page, hover over the "Articles" menu item, and make sure your article is listed there (it will still be listed as "[Article Title]"). Go ahead and click on it so load your article stub for the next section.