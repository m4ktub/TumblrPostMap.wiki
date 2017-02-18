To include the map in your blog you can either create a custom page or make a post with the same content. For a custom page you just need to follow these steps:

1. Get a Google Maps API Key.
2. Create the custom page `/map` and copy the content of [[map.html|https://github.com/m4ktub/TumblrPostMap/raw/master/map.html]] into it.
3. Add your Google Maps API key at the end.
4. Write a post with gps coordinates and tagged "geo".
5. Profit! :-)

This will take around 15 minutes. More detailed instructions follow.

### Get you Google Maps API Key

You will need a Google account and go to https://developers.google.com/maps/documentation/javascript/get-api-key#key. The "Get A Key" button allows you to create a new project and get the key quickly, if you don't have any. Otherwise you can list the existing keys in the API Console.

### Create a custom map page

You can create extra pages in your Tumblr blog. You can used this for fixed pages with content like a post. In this case, it is used to add Javascript code and a Google map to show the posts. Just create an extra page with any URL and title you like. Then click the `<html>` button to edit the HTML source and copy the content of [[map.html|https://github.com/m4ktub/TumblrPostMap/raw/master/map.html]].

### Add you Google Maps API key

Just search for `YOUR_API_KEY` and replace that with you the Google Maps API key you got earlier. It should be near the end in a like

```html
<script defer="defer" src="https://maps.googleapis.com/maps/api/js?key=YOUR_API_KEY&amp;callback=initMap" type="text/javascript">
```

When you add the Google API key you are good to go. Nevertheless you can also customize some options if you want. You can change the size of the displayed map by changing the sizes on the line. Typically only the heigh is changed.

```html
<div id="map" style="width: 100%; height: 400px;"></div>
```

Bellow the Googe map is created. Only the zoom is specified, as an option, but it accepts all the options described at https://developers.google.com/maps/documentation/javascript/3.exp/reference#MapOptions.

```js
var map = new google.maps.Map(document.getElementById('map'), {
    zoom: 8
});
```

Right bellow that line there is another line that loads the posts into the map.

```js
TumblrPostMap.update(map, { tag: "geo" });
```

You can change the tag and disable the line drawn between markers. For example, if you use `{ tag: 'map', line: false }` then your posts must be tagged with `map` to appear on the map and no line will be drawn.

### Write a post

To get a post into the map you need to do 2 things:

1. Tag the post with "geo" (or other tag you configured).
2. Add the coordinates in a separate paragraph.

Only posts tagged with correctly are considered in the map. This allows to retrieve the posts more efficiently and allows you to add regular (not geo tagged) posts through out the blog.

To add the coordinates to your posts you will need to edit the post HTML (button in the toolbar) and add the following code:
```html
<p class="geo">Uluru, NT, Austrália: 
    <span class="latitude">-25.345</span>, <span class="longitude">131.036111</span>
</p>
```

Currently this is the only supported format. You obviously change the coordinates and the text as you like. Just note that in HTML the `<` and `>` are very important so make sure you don't delete those while editing the coordinates. In a couple of times I've written `<span class="latitude">-25.345/span>`, or something similar, and the result is never what I want (the editor tries to correct things and make the code valid but it's not that smart).

If you are posting by email you can include the HTML and it will be included in the post. To tag the post you place `#geo` in the end of the email body (or subject if it is a photo post).

Just another example of including coordinates:

```html
<p class="geo">I love it here at the top of the Eiffel 
Tower (@<span class="latitude">48.8583</span>, 
<span class="longitude">2.2945</span>). 
It's lovely and, with this nice weather, I will get very 
nice pictures of Paris.</p>
```

## Limitations

* Not very configurable.
* Only supports the most generic version of the geo microformat.

## Presentation problems

Some Tumblr templates change the style of all images in the blog. This will affect the images used by google maps and it won't appear as expected. If that happens try to insert some Custom CSS in the blog in the advanced settings. Add the CSS shown bellow:

## Live Demo

A live demo can be seen in [[http://tumblrpostmap.tumblr.com/]]. Just click in the "map" link, in the last post or go to the "View Map" page.

Note that the blog contains more or less random locations and information from Wikipedia. There is no specific order or criteria for choosing those places other than what came to mind at the moment and me living in Lisbon, off course.