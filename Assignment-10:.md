_**Homework: Due before class on Tuesday, Feb. 23, 2016**_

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