####Viewing your article stub
* To view your article stub, visit the live project site for your repository.
* Once there, click on the "hamburger" menu to expand and hover over "Articles". The first articles listed should be "[Article title 1]", "[Article title 2]", etc. You can click on any one of these, but you will be working with the stub that corresponds to your group number (1-6).
* Take a look at the various sections and notice the placeholder text in "[ ]" -- these are text areas that you will complete as you work on your articles.

####Locating and renaming your article stub `.xml` file
* In your GitHub `lyricalmap` repository [githubusername / lyricalmap], navigate to the `articles` directory.
* In this directory you will find some .xml files named `group1.xml`, `group2.xml`, etc. These files serve as the templates for your articles. Click on the one that corresponds to your group number (1-6).
* We'll look at this in more detail shortly, but you might notice that the major sections of this .xml file correspond to the published article stub we just looked at. For now, we want to rename the file.
* In the top right corner of the file, look for the pencil icon. Click this to edit the file.
![](https://help.github.com/assets/images/help/repository/edit-file-edit-button.png)

* In the file name text box at the top (where it says "group1.xml" [or "group2.xml"...]), rename the file to reflect the content/title of your article. Keep it short and simple with no spaces, capitals, or other unnecessary characters, for example: `lyricalmap.xml` -- don't forget the **.xml** extension! Also, make sure you don't give your file a name that is already being used by an existing article.
![](images/edittitle.png)

* While we're in edit mode, let's give the article a proper title. Look at the file around line 9. See where is says [Article title 1] (or 2, etc.) in between the `<title>` tags? Let's replace this text _and the brackets_ with the title of your article. You can always change this later if you decide, so don't worry if it's not perfect.

<script src="https://gist.github.com/kirschbombe/1c6e373989ae9394e244.js"></script>

![](images/articletitle1.png)

![](images/articletitle2.png)

![](images/articletitle3.png)

* Scroll down to bottom of the page, make sure "**Commit directly to the `gh-pages` branch**" option is selected, then click on the "**Commit changes**" button.

####Edit your article filename in the site index
Now that you've renamed your article `.xml` file, we have to change the name in one more place - in the `site.json` file.
* From your main `lyriclamap` repository page, navigate to the `config` directory.
* Open the file named `site.json`.
* Before we open the file to edit, scroll down to around line 70. This is the section where we add the file names of new articles so the framework will index them and display on our webpage. We've already added the titles for you, but you will need to edit it since you just changed the filename to something more meaningful. See the `group1.xml` (`group2.xml`, etc.) filename? You'll need to edit the one that corresponds to your group number to reflect your new filename.
* Now, click on the pencil icon in the top right corner to edit your `site.json` file.
* Scroll down to the "articles" section that we just looked at and change `group1.xml` (or `group2.xml`, etc.) to your new filename. Be sure not to alter the syntax of anything else here.
* Once you've done this, scroll down to the bottom, make sure "Commit directly to the gh-pages branch" option is selected, then click on the "Commit changes" button.

####View your site with your new article
* Return to the live project site again. Does your site load?
* Now click on the "hamburger" menu near the top of the page, hover over the "Articles" menu item, and make sure your article is listed there (it should now be the new article title that you entered into the `<title>` element). Go ahead and click on it to make sure it displays. If you don't see the changes, you may need to clear your browser's cache or open in a new browser.