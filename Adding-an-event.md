## 1. Fork the repo

[Fork][fork] the [Async website repo][repo] and clone the forked repo:

    git clone git@github.com:USERNAME/asyncjs.github.com.git
    cd asyncjs.github.com


## 2. Create a new event post

Copy the blank event template file at [/_posts/0000-01-01-_blank.md][blank-raw] and rename it using the event's date (YYYY-MM-DD) and a representative URL "slug". The slug will be used as the path on the Async website - e.g. http://asyncjs.com/myapp/

    cp _posts/0000-01-01-_blank.md _posts/2013-04-14-myapp.md


## 3. Edit the meta data

Edit the new file and change the following meta data:

* title: The title for the event
* summary: A short one-line summary of the event.
* date: YYYY-MM-DDT19:15+00:00 (only change the YYYY-MM-DD)
* speakers:
 * name: John Doe
 * link: http://example.com/johndoe

## 4. (optional) Add a photo

If you're feeling adventurous, then you can go ahead and search for an inspirational [Creative Commons][cc] photo on Flickr to beautify the post, e.g. [flickr.com/search/?l=cc&ss=0&ct=6&mt=all&adv=1&s=int&q=light](http://www.flickr.com/search/?l=cc&ss=0&ct=6&mt=all&adv=1&s=int&q=light)

Enter the image src, photo page URL, photo title and author in the "image" meta data.


## 5. Describe the event

Add some content to the page about the event. For example:

* What is the talk about?
* Who is it for?
* Why is it useful / what will people gain?
* Who is John Doe (the speaker)

Remember to include relevant URLs to libraries, concepts, people, etc. [Markdown][markdown] can be used to add links and formatting.


## 6. Push the changes

Push your changes to your forked repo:

    git add _posts
    git commit -m "Add new event"
    git push origin master


## 7. Send a pull request

To notify us that we can merge in your changes, send a [pull request][pr] through the GitHub site.

[repo]: https://github.com/asyncjs/asyncjs.github.com
[fork]: https://github.com/asyncjs/asyncjs.github.com/fork_select
[blank]: https://github.com/asyncjs/asyncjs.github.com/blob/master/_posts/0000-01-01-_blank.md
[blank-raw]: https://raw.github.com/asyncjs/asyncjs.github.com/master/_posts/0000-01-01-_blank.md
[markdown]: http://daringfireball.net/projects/markdown/syntax
[cc]: http://creativecommons.org
[pr]: https://help.github.com/articles/using-pull-requests