###Troubleshooting###

**Q.** There are no html files in my build or dist folders!

**A.** Be sure to have run the templater with ```gulp template first```, or at least create jade files in the jade folder that extends the base.jade partial with the same name as your campaign


**Q.** Config task seems to be failing... it can't find the config.json file?

**A.** Delete the node_modules folder and then run npm install again. This sometimes happens if the dependencies have not fully resolved, yet no error message may be shown.


**Q.** Getting errors about things not being found when running node

**A.** Weirdness in that the modules do not get added to dependencies so run, so delete node_modules folder then re-run installation steps.

**Q.** Error while running **distribute**

**A.** Sometimes (in Windows) node will fail to delete a folder due to Explorer keeping certain files in it's cached memory (such as thumbs.db). If you encounter this, try and close down any app that uses those files then re-run the dist task.
