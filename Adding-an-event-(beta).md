## 1. Fork the repo

[Fork][fork] the [Async website repo][repo] and clone the forked repo:

```bash
$ git clone git@github.com:USERNAME/asyncjs.github.com.git
```


## 2. Create a new event post

Copy the blank event template file at [/_posts/0000-01-01-_blank.md][blank-raw] and rename it using the event's date (YYYY-MM-DD) and a representative URL "slug". The slug will be used as the path on the Async website - e.g. https://asyncjs.com/my-event/

```bash
$ cd asyncjs.github.com/_posts/
$ cp 0000-01-01-_blank.md 2017-04-14-my-event.md
```


## 3. Edit the meta data

Edit the new file and change the following meta data:

```yaml
title:      The title of the event
summary:    A short one-liner for the event (Markdown is allowed)
date:       YYYY-MM-DDT19:15:00 (only change the YYYY-MM-DD)
speakers:
  - name:   John Doe
    link:   https://example.com/@johndoe
```

## 4. Add a photo

If you're feeling adventurous, then you can go ahead and search for an inspirational [Creative Commons][cc] photo on Flickr to beautify the post, e.g. [flickr.com/search/?l=cc&ss=0&ct=6&mt=all&adv=1&s=int&q=light](https://www.flickr.com/search/?l=cc&ss=0&ct=6&mt=all&adv=1&s=int&q=light)

Enter the image src, photo page, photo title and author in the `image:` meta data, like so:

```yaml
image:
  url:      https://c1.staticflickr.com/6/5683/32494523010_b74efe5202_k.jpg
  title:    Light Painting by Paolo Lottini
  link:     https://www.flickr.com/photos/pepe50/32494523010
```


## 5. Describe the event

Add some content to the page about the event. For example:

* What is the talk about?
* Who is it for?
* Why is it useful / what will people gain?
* Who is John Doe (the speaker)

Remember to include relevant URLs to libraries, concepts, people, etc. [Markdown][markdown] can be used to add links and formatting.


## 6. Push the changes

Push your changes to your forked repo:

```bash
$ git add .
$ git commit -m "Add new event post"
$ git push origin master
```


## 7. Send a pull request

To notify us that we can merge in your changes, send a [pull request][pr] through the GitHub site.


[repo]: https://github.com/asyncjs/asyncjs.github.com
[fork]: https://github.com/asyncjs/asyncjs.github.com#fork-destination-box
[blank]: https://github.com/asyncjs/asyncjs.github.com/blob/master/_posts/0000-01-01-_blank.md
[blank-raw]: https://raw.github.com/asyncjs/asyncjs.github.com/master/_posts/0000-01-01-_blank.md
[markdown]: https://daringfireball.net/projects/markdown/syntax
[cc]: https://creativecommons.org
[pr]: https://help.github.com/articles/using-pull-requests