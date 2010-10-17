# Tumblr Post Map

## Using

To include the map in your blog you can either create a custom page or customize your template to include the map together with the post list. Here I will only show how to create a custom page with the map and how posts are displayed there. Basically you just need to follow these steps:

1. Create a custom page and paste the map Javascript code into it.
2. Copy your main template HTML code into a new custom page.
3. Change the custom page to include the map area, tracks area, and header includes.
4. Write a post with geo position and tagged geo.
5. Profit! :-)

This will take around 20min (depending on the amount of tweaking you do in the custom page) and you can start by just using the map page as it is provided here. It's a very dull page but it will work. How to do each part is shown next.

### Create custom page and paste the map Javascript code into it

You can create extra pages in your Tumblr blog. You can used this for fixed pages with content like a post but if you don't show a link to the page you can also use it to store scripts or extra CSS. In this case, as the Javascript we used is a bit big, we place it in a separate page. So you have to add a new page and do 3 things:

1. Choose the Page URL `/script/map.js`. This is required for the rest to work with your having to change the HTML code.
2. Change the page type to "Custom Layout" so you can paste anything to it.
3. Copy the content of [[map.js|http://github.com/m4ktub/TumblrPostMap/raw/master/map.js]] into the page's content box.

### Copy you main template HTML code into a new custom page

Now we will create a map page with the same layout as the main post page. To do this we need to add a new standard page by customizing the blog, going to pages and create a page with

1. Page URL of `/map` (or any other url)
2. Page Layout of "Standard Layout"
3. Page Title of "Map" (or your title for the page)
4. "Show a link to this page" checked.

In the body you need to use the HTML button, in the editor. This will open a window to enter some HTML code. You just need to replace anything there with.

```html
<!-- still working on this, do not copy this -->
```

The previous code will add the map with all the geo tagged posts. If you also want the post tracks below the map, so that you can click the posts buttons and jump to a particular post, then you need to use the following code instead.

```html
<!-- still working on this, do not copy this -->
```

After you created the page and saved the customization you should see a button, in your blog, with the page title you choose. Clicking on it will take you to your map page. Now you just need to write some posts.

### Write a post

Currently, video posts are not shown but in any other post you need two do 2 things:

1. Tag the post with "geo".
2. Add the coordinates in a separate paragraph.

Only posts tagged with "geo" are considered in the map. This allows to retrieve the posts more efficiently in the map and allows you to add regular (not geo tagged) posts through out the blog.

To add the coordinates to your posts you will need to edit the post HTML (button in the toolbar) and add the following code:
```html
<p class="geo">Uluru, NT, Austrália: 
    <span class="latitude">-25.345</span>, <span class="longitude">131.036111</span>
</p>
```

Currently this is the only supported format. You obviously change the coordinates and the text as you like. Just note that in HTML the `<` and `>` are very important so just make sure you don't delete those while editing the coordinates. In a couple of times I've written `<span class="latitude">-25.345/span>`, or something similar, and the result is never what I want (the editor tries to correct things and make the code valid but it's not that smart).

If you are posting by email you can include the HTML and it will be included in the post. To tag the post you place `#geo` in the end of the email body (or subject if it is an photo post).

Just another example of including coordinates:

```html
<p class="geo">I love it here at the top of the Eiffel 
Tower (@<span class="latitude">48.8583</span>, 
<span class="longitude">2.2945</span>). 
It's lovely and, with this nice weather, I will get very 
nice pictures of Paris.</p>
```

## Limitations

* Not Configurable (only allows you to choose "tracks" or "no tracks").
* Does not show movie posts.
* Requires posts to be tagged with "geo".
* Only supports the most generic version of the geo microformat.

## Live Demo

A live demo can be seen in [[http://tumblrpostmap.tumblr.com/]]. Just click in the "See Map" to jump to the map. you can also click on the coordinates to go to a specific post in the map (by default the most recent is shown open). 

Note that the blog contains more or less random locations and information from Wikipedia. There is no specific order or criteria for choosing those places other than what came to mind at the moment and me living in Lisbon, off course.