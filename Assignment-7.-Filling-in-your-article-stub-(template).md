##Adding new content to your article
Whenever you want to add new content or edit your existing content, you'll need to use the **Edit** mode.
* Navigate to the .xml file for your article in the `articles` directory.
* Click on the .xml file to open it.
* Click on the **pencil icon** in the top right of the file.
* Once you are in **Edit** mode, you can switch from "No wrap" to "**Soft wrap**" in the pull-down menu in the top right corner of the file area. This will wrap the text so you can see all your content in the window.
* Make any changes / additions to your .xml file.
* When you are ready, scroll down to the bottom of the page, make sure "Commit directly to the gh-pages" branch is selected, then click on the "Commit changes" button.

##Filling in the template
We are going to fill in some of your content here in class to get you started. 

####The metadata (`<teiHeader>`)
The first section is the `<teiHeader>` where we will put our metadata. (What's metadata?)
* `<titleStmt>`: this is the "title statement" where you will put the title of your article (`<title>`) and the names of the authors (`<author>`). We've already added the article title here, so let's put the authors' names right in between the opening and closing tags, like so: 
`<author>Dawn Childress</author>` _Notice how there are no spaces between the tags and the text?_ Each author should be entered on a new line surrounded by opening and closing `<author>` tags.
* `<publicationStmt>`: the publication statement contains the `<publisher>` and `<date>` tags. The publisher and date should already be filled in for you and should be "Winter 2016" with a _machine readable date_ of 2016 -- `<date when="2016">`. 
* `<relatedItem>`: the related item field is where you will put the name of the archival collection from which your materials are sourced. Make certain you put the full collection title with dates, if any. You should have collected this information during your visit with archives and special collections.

_Now, let's save our changes and check out the live page again to see the info we just added._ Remember, you may need to clear your browser's cache or try opening in a new browser to see your changes.

####Bibliography (`div type="bibliography"`)
* Next, we'll add the citation(s) for the archival objects we will be writing about. You should already have this information in your Image Worksheet from your archives and special collections visit.
* Using MLA format, add your first citation in between the opening and closing `<bibl>` tags in the `<div type="bibliography>"` section.
* Once you have more items for your bibliography, place the text of each entry in between additional opening and closing `<bibl>` tags. Be sure to put your citations in alphabetical order by author or, if no author, by title.

_Now, let's save our changes again and check out the live page again to see the info we just added._ Remember, you may need to clear your browser's cache or try opening in a new browser to see your changes.

####Images (`div type="images"`)
Now the images! If you uploaded your image(s) to the Google Drive folder by the deadline, you should see your image(s) in the `images` directory of your GitHub repository. If you don't see your image(s), let us know.
* Each image that is added to the template is encoded in its own `<figure>` element. Each `<figure>` element includes:  1) an xml:id,  2) graphic url,  3) head (title),  4) attribution statement, and  5) the figDesc for the alt-text. This is all the information you gathered before coming to class.
* If you have only one image, just leave the xml:id as "fig1". If you have more than one image, copy the entire `<figure>` element, and paste a copy just this one. You'll want to rename the xml:id to "fig2", etc.
* Since our images are in a directory inside our repository, we're going to use a "relative link" to point to the image. The relative link to our images directory is "../images/". So, if we have an image named "image1.jpg, the relative link to the image will be "../images/image1.jpg".
* In the `<note type="attribution">` section, add the creator and date, if known, the the statement "Image courtesy of UCLA Library Special Collections."

_Let's check the live page again to see the image(s) in our articles._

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