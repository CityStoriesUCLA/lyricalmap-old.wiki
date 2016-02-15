_**Homework: Due before class on Tuesday, Feb. 23, 2016**_

##An alternative method for collaboration (Advanced)
Collaborators can commit their changes to a new branch, with each working on their own section in their own branch. You won't be able to see these changes in the live website, but it will keep everyone's work separate until you are ready to merge your work. Once you've finished your section or task, you can merge it back into the `gh-pages` branch.
* Open in Edit mode, make your changes, scroll down to the bottom of the page and select "Create a new branch for this commit and start a pull request."
* Give your new branch a name - either the collaborator's username or the name of the section on which you are working.
* Click on the "Propose file change" button.
* Now you will have a new branch that you can edit until you've completed your work.
* Now when you visit your repository, you will see the recently pushed branches at the top of the main page. 
* Once you are ready to merge your changes back into the gh-pages branch, select the "Compare & pull request" button.
* You'll see the changes highlighted in red and green near the bottom of the page.
* If everything looks OK, go ahead and "Create a pull request". From here, you can either go ahead and "Merge pull request" or save it for later (maybe you want your collaborators to look at it first).
* Anytime you want to view or merge pull requests, click on the "Pull requests" icon ![](https://cdn0.iconfinder.com/data/icons/octicons/1024/git-pull-request-48.png) in the right column.

##Continue to add content to your article
* Is the metadata complete?
* Is all the info for your map marker complete?
* Do you have all your bibliography items?
* Are all your images and their descriptions in the article stub?

_I encourage you to save the content of all sections of your .xml file, just in case you need to begin again._

####The Article body (`div type="article"`)
* The `div type="article"` section is where the text of your annotation will go. You probably haven't finished this yet, so this is something you will add later on your own.

Once you have the final draft of your annotation ready, you can add this to your article stub. Since you will be adding larger bits of text, you want to be very careful about copying and pasting your work. This can corrupt the .xml file and break your site - if this happens, you'll need to start again with a new .xml document!
* Save the text of your annotation as a plain text file (.txt).
* Open your .xml file (in GutHub) in Edit mode.
* Each paragraph of your text should be enclosed in `<p></p>` tags in the .xml file.
* First, create an opening `<p>` and closing `</p> tag within the `<div type="article">` element.
* Copy only one paragraph of text from your plain text file and paste it inbetween the opening and closing tags. 
* Repeat as necessary!

####Map marker (`note type="mapmaker"`)
* For this section, you will use the map marker information that you gathered before class.
* First, let's add the place name to the template, in between the opening and closing `<placeName>` tags.
* In this same element (tag), we'll add the "category" that best describes your topic. You'll want to place this category between the quotes in the `<placeName type="">` tag.
* On the next line, enter your geo-coordinates -- remember: longitude, then latitude!
* Finally, in between the opening and closing `<p>` tags, add your brief summary or description.

_Let's check the live page again to make sure our map marker displays on the map._