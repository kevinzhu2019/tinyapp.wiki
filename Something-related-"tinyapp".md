# "tinyapp" and me
"tinyapp" is the first project we did in "Lighthouse Lab" bootcamp program. We used node-Express as back-end and EJS as front-end (We didn't involve database since we used JSON object to simulate the tables). Learning EJS was a little bit confused to me at the beginning. And after 2 days I started to like it since I believe it simplified the code structure - you can combine Javascript and HTML together, pretty cool, enh?

# The failure of my first submission
The first submission of this project was failed since validator reported severe bug - user could register the website with the same email address again and again. This was because of a "tiny" mistake of forgetting to pass second parameter - the users object - to a validating function. (And it is weird that Javascript does not report error of missing one parameter...)
