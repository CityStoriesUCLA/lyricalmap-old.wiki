####Viewing your article stub
* To view your article stub, visit the live project site for your repository.
* Once there, click on the "hamburger" menu to expand and hover over "Articles". The first article listed should be "[Article title]". Click on it.
* Take a look at the various sections and notice the placeholder text in "[ ]" -- these are text areas that you will complete as you work on your articles.

####Locating and renaming your article stub `.xml` file
* In your GitHub `lyricalmap` repository [githubusername / lyricalmap], navigate to the `articles` directory.
* In this directory you will find a file named `myarticle.xml`. This files serves as the template for your article. Click on it.
* We'll look at this in more detail shortly, but you might notice that the major sections of this .xml file correspond to the published article stub we just looked at. For now, we want to rename the file.
* In the top right corner of the file, look for the pencil icon. Click this to edit the file.
![](https://help.github.com/assets/images/help/repository/edit-file-edit-button.png)

* In the file name text box at the top (where it says "my article.xml"), rename the file to reflect the title of your article. Keep it short and simple with no spaces, capitals, or other unnecessary characters, for example: `lyricalmap.xml` -- don't forget the **.xml** extension!
![](images/edittitle.png)

* While we're in edit mode, let's give the article a title. Look at the file around line 9. See where is says [Article title] in between the `<title>` tags? Let's replace this text _and the brackets_ with the title of your article. You can always change this later if you decide, so don't worry if it's not perfect.

![](images/articletitle1.png)

![](images/articletitle2.png)

![](images/articletitle3.png)

* Scroll down to bottom of the page, make sure "**Commit directly to the `gh-pages` branch**" option is selected, then click on the "**Commit changes**" button.

####Add your article to the site index
Now that you've renamed your article `.xml` file, we have to change the name in one more place - in the `site.json` file.
* From your main `lyriclamap` repository page, navigate to the `config` directory.
* Open the file named `site.json`.
* Before we open the file to edit, scroll down to around line 70. This is the section where we add the file names of new articles so the framework will index them and display on our webpage. See the `myarticle.xml` filename? We'll need to edit this to reflect the new filename.
* Now, click on the pencil icon in the top right corner to edit your `site.json` file.
* Scroll down to the "articles" section that we just looked at and change `myarticle.xml` to your new filename. Be sure not to alter the syntax of anything else here.
* Once you've done this, scroll down to the bottom, make sure "Commit directly to the gh-pages branch" option is selected, then click on the "Commit changes" button.

####View your site with your new article
* Return to the live project site again. Does your site load?
* Now click on the "hamburger" menu near the top of the page, hover over the "Articles" menu item, and make sure your article is listed there (it should now be the new article title that entered into the `<title>` element). Go ahead and click on it to make sure it displays. If you don't see the changes, you may need to clear your browser's cache or open in a new browser.