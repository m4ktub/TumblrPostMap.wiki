To include the map in your blog you can either create a custom page or make a post with the same content. For a custom page you just need to follow these steps:

1. Create the custom page `/scripts/map.js` and paste the [[map.js|http://github.com/m4ktub/TumblrPostMap/raw/master/map.js]] Javascript code into it.
2. Create the custom page `/scripts/options.js` and paste the [[options.js|http://github.com/m4ktub/TumblrPostMap/raw/master/options.js]] Javascript code into it.
3. Create a new standard page and paste this [[HTML|http://github.com/m4ktub/TumblrPostMap/raw/master/page.html.txt]] snippet into it.
4. Write a post with gps coordinates and tagged "geo".
5. Profit! :-)

This will take around 10 minutes. More detailed instructions follow.

### Create custom map.js page and paste Javascript code into it

You can create extra pages in your Tumblr blog. You can used this for fixed pages with content like a post but if you don't show a link to the page you can also use it to store scripts or extra CSS. In this case, as the Javascript we use is a bit big, we place it in a separate page. Also, there is no way to add javascript to you Tumblr blog without customizing the template. This way we avoid having to do that. So you have to add a new page and do 3 things:

1. Choose the Page URL `/scripts/map.js`. If you change the URL you will have to change the reference to it in the next steps.
2. Change the page type to "Custom Layout" so you can paste anything to it.
3. Copy the content of [[map.js|http://github.com/m4ktub/TumblrPostMap/raw/master/map.js]] into the page's content box.

### Create custom options.js page and paste Javascript code into it

We need another custom page to contain another bit of Javascript. This is what starts the map generation and where you can configure options like the type of map displayed (terrain, hybrid, etc). Do the same steps as for the previous page butc hoose the Page URL `/scripts/options.js`. If you change the URL you will have to change the reference to it in the next steps.

Then copy the content of [[options.js|http://github.com/m4ktub/TumblrPostMap/raw/master/options.js]] (shown bellow) into the page's content box.

```js
$('span.tumblrpostmap').tumblrPostMap({
  // options
});
```

By default an hybrid google maps is shown in the post area and occupies the entire width and some height. You can specify some options to control part of that behavior: 

**mapSize**  (`{ width: string, height: string }`)
Controls the size of the generated map. By default the map occupies the width available and has an height in proportion to the width. You can specify a new width and height. The values are the css values so you need to include the unit like "px" (ex: `{ width: '100%', height: '200px'}`).

**mapOptions** (`{ ... }`)
Options passed to the Google Maps API. You can specify the options described in the [[api|http://code.google.com/intl/en/apis/maps/documentation/javascript/reference.html#MapOptions]]. The default options are `{ zoom: 8, mapTypeId: google.maps.MapTypeId.HYBRID }`.

### Create a custom page to include the map with the posts

Now that we have the code available in the blog we can create the map page. Create a new custom page, with the standard layout, for that. This page will use the blog's template so you just need to paste some HTML into it. You need to use the HTML button, in the editor. This will open a window to enter the HTML code directly. You just need to replace anything there with the following:

```html
<p><span class="tumblrpostmap">
<script type="text/javascript" src="http://maps.google.com/maps/api/js?sensor=false"></script>
<script type="text/javascript" src="http://ajax.googleapis.com/ajax/libs/jquery/1.4/jquery.min.js"></script>
<script type="text/javascript" src="/scripts/map.js"></script>
<script type="text/javascript" src="/scripts/options.js"></script>
</span></p>
```

Don't forget to check "Show Link on Page" to display a link to your page in the blog. Clicking on it will take you to your map page. Now you just need to write some posts.

### Write a post

Currently, video posts are not shown but in any other post you need to do 2 things:

1. Tag the post with "geo".
2. Add the coordinates in a separate paragraph.

Only posts tagged with "geo" are considered in the map. This allows to retrieve the posts more efficiently and allows you to add regular (not geo tagged) posts through out the blog.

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

* Not very configurable
* Does not show movie posts.
* Requires posts to be tagged with "geo".
* Only supports the most generic version of the geo microformat.

## Presentation problems

Some Tumblr templates change the style of all images in the blog. This will affect the images used by google maps and it won't appear as expected. If that happens try to insert some Custom CSS in the blog in the advanced settings. Add the CSS shown bellow:

```css
#tumblrpostmap img {
	margin: 0;
	padding: 0;
	border: 0;
	outline: 0;
	vertical-align: baseline;
	background: none;
	max-width: none;
	min-width: none;
	-moz-box-shadow: none;
	-moz-border-radius: 0px;
}
```

## Live Demo

A live demo can be seen in [[http://tumblrpostmap.tumblr.com/]]. Just click in the "View Post Map" to jump to the map.

Note that the blog contains more or less random locations and information from Wikipedia. There is no specific order or criteria for choosing those places other than what came to mind at the moment and me living in Lisbon, off course.