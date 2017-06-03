# Setting Up
The HTML5 module included an introduction and demonstration of how to set up and use GitHub and BrowserSync. Here are some notes from going through that demo. 

## Resources
* Manual for Github: Pro Git book: https://git-scm.com/book/en/v2
* Branches chapter is highly recommended

## Issues
* Git doesn't have an "automatic page generator" as shown in the video.
* As explained in the [course FAQs](https://github.com/jhu-ep-coursera/fullstack-course4/blob/master/FAQ.md), many updates have been made to GitHub since the video was produced

## GitHub Steps
These are steps that I am following to set up GitHub for use with the course.
1. Created a new repository called **[coursera-sandbox](https://gihub.com/jpjohnsonjr/coursera-sandbox)**
2. In the settings tab, activated GitHub pages and indicated that they would be placed in the "master branch"
3. In the settings tab, received notification that the site URL will be here:
https://jpjohnsonjr.github.io/coursera-sandbox/ 
4. Note that there does not seem to be any "gh-pages" branch as suggested in the video. This is explained somewhat in the course FAQs, as noted above. 
5. Now need to bring down to local machine. Differs from video. As explained in the FAQs, look instead for green "Clone or Download" button.
6. Opened terminal and cloned coursera-sandbox repository using this command:
    >`git clone https://github.com/jpjohnsonjr/coursera-sandbox.git`
7. Created a scratch page in the sandbox called `index.html`.
8. In terminal, `git status` will show what has or has not been committed to the site.
9. Using `git add .` will mark everything in the local folder for committing to the repository.
10. Using `git commit` will commit things that have been marked to be committed. Use `-m` to add a message, i.e.:
    >`git commit -m "My first page."`
11. Using `git push` will actually upload things to the remote server.

## Browser-Sync Demo
These are notes from a test of browser-sync. Still trying to figure the best use of browser-sync, but as near as I can figure it is a tool for making Web development faster. 
1. To activate in the command line:
    >Enter `browser-sync start --server --directory --files "*"`
2. The switch `--server` turns it into a local http server
3. The switch `--directory` will give a listing of the directory currently in right now
4. Switch `--files` will tell it which files to watch for `"*"` will load all files. 
5. Video suggests this is supposed to open a browser window but it did not for me. However, making changes and then saving the file did automatically show the changes locally as expected. 

## Tips and Tricks
Here are a few shortcuts learned during this demo:
* In SublimeText, Typing `html` and then pressing `control-space` will automatically generate the basic html template.
