####Map marker (`note type="mapmarker"`)
* For this section, you will use the map marker information that you gathered in the [Map Marker worksheet](https://github.com/CityStoriesUCLA/lyricalmap/wiki/Assignment-09.-The-Map-Marker-worksheet) before class.
* First, let's add the place name to the template, in between the opening and closing `<placeName>` tags.
* In this same element (tag), we'll add the "category" that best describes your topic. You'll want to place this category between the quotes in the `<placeName type="">` tag. **Make sure you add the category exactly as it appears in the worksheet list!**
* On the next line, enter your geo-coordinates -- remember: lon lat! (and no commas, just a space in between)
* Finally, in between the opening and closing `<p>` tags, add your brief summary or description.
* Scroll down and commit your changes when you've finished.

_Let's check the live page again to make sure our map marker displays on the map._

####The Article body (`div type="article"`)
The `div type="article"` section is where the text of your annotation will go. You probably haven't finished this yet, so this is something you will add later on your own. For now, you can fill in some placeholder text.

Since you will be adding larger bits of text, you want to be very careful about copying and pasting your work. This can corrupt the .xml file and break your site - if this happens, you may need to start again! You can try to find the error and fix it, or you can either [revert back to an earlier commit](https://help.github.com/desktop/guides/contributing/reverting-a-commit/) or, as a last resort, re-Fork from the main repository if you've been submitting pull requests and your work has been pulled in to the main repository. Andy and Dawn are also here to help if you run into problems. You can contact us via Slack or come to the [open lab sessions in YRL](https://github.com/CityStoriesUCLA/lyricalmap/wiki/Tips:-Getting-help).

* Save the text of your annotation as a **plain text file** (.txt). **Do not copy and paste from a Word document or other pre-formatted file!**
* Open your .xml file (in GutHub) in Edit mode.
* Each paragraph of your text should be enclosed in it's own set of `<p></p>` tags in the .xml file.
* First, create an opening `<p>` and closing `</p>` tag within the `<div type="article">` element. You should already have a few example paragraphs to get you started.
* Copy only one paragraph of text from your plain text file and paste it inbetween the opening and closing tags. 
* Repeat as necessary!
* **Beware**: special characters, like the `&`, need a special code to work in an XML document. See ["Special Formatting and Characters"](https://github.com/CityStoriesUCLA/lyricalmap/wiki/Tips:-Special-formatting-&-characters).