# Introduction #

Add your content here.


# Details #

Add your content here.  Format your content with:
  * Text in **bold** or _italic_
  * Headings, paragraphs, and lists
  * Automatic links to other wiki pages
Navigate to the android-studio/bin directory

you need to edit  idea.properties script to skip the initial set up page

so run nano idea.properties
and add this line at the end of the script

disable.android.first.run=true

save the script and the run
> ./studio.sh

> On the window that appears go to configaration>http proxy  then set your proxy.

Exit and then edit idea.properties file and remove the line you added, then run

./studio.sh

You are good to go now.

Happy coding.