# The Responsive jQuery Content Slider

## CONTENTS

1. [[Configuration options|Options]]
1. [[Callbacks|Callbacks]]
1. [[Public methods|Methods]]
1. Found a bug? [[Read the guidelines first|Contributing#Bugs]]!
1. Want to submit a feature request? [[Read the guidelines first|Contributing#Requests]]!
1. Do you have a question? See if it's answered in the [[FAQ|Frequently-Asked-Questions]]!
1. [[Changelog|Changelog]]

## Why should I use this slider?

* Fully responsive - will adapt to any device
* Horizontal, vertical, and fade modes
* Slides can contain images, video, or HTML content
* Advanced touch / swipe support built-in
* Uses CSS transitions for slide animation (native hardware acceleration!)
* Full callback API and public methods
* Small file size, fully themed, simple to implement
* Browser support: Firefox, Chrome, Safari, iOS, Android, IE7+
* Tons of configuration options

## How to install

### Step 1: Link required files

First and most important, the jQuery library needs to be included (no need to download - link directly from Google).

Next, download the package from this site and link the bxSlider CSS file (for the theme) and the bxSlider Javascript file.

```javascript
<!-- jQuery library (served from Google) -->
<script src="//ajax.googleapis.com/ajax/libs/jquery/1.8.2/jquery.min.js"></script>
<!-- bxSlider Javascript file -->
<script src="/js/jquery.bxslider.min.js"></script>
<!-- bxSlider CSS file -->
<link href="/lib/jquery.bxslider.css" rel="stylesheet" />
```

### Step 2: Create HTML markup

Create a &lt;ul class="bxslider"&gt; element, with a &lt;li&gt; for each slide.

Slides can contain images, video, or any other HTML content!

```javascript
<ul class="bxslider">
  <li><img src="/images/pic1.jpg" /></li>
  <li><img src="/images/pic2.jpg" /></li>
  <li><img src="/images/pic3.jpg" /></li>
  <li><img src="/images/pic4.jpg" /></li>
</ul>
```

### Step 3: Call the bxSlider

Call .bxslider() on &lt;ul class="bxslider"&gt;.

Note that the call must be made inside of a $(document).ready() call, or the plugin will not work!

```javascript
$(document).ready(function(){
  $('.bxslider').bxSlider();
});
```

Check the examples and FAQs for more information on installation and customization
