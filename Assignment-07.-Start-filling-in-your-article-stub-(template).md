####Adding new content to your article
Whenever you want to add new content or edit your existing content, you'll need to use the **Edit** mode.
* Navigate to the .xml file for your article in the `articles` directory.
* Click on the .xml file to open it.
* Click on the **pencil icon** in the top right of the file.
* Once you are in **Edit** mode, you can switch from "No wrap" to "**Soft wrap**" in the pull-down menu in the top right corner of the file area. This will wrap the text so you can see all your content in the window.
* Make any changes / additions to your .xml file.
* When you are ready, scroll down to the bottom of the page, make sure "Commit directly to the gh-pages" branch is selected, then click on the "Commit changes" button.

####Filling in the template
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