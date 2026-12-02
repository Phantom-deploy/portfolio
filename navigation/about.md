---
layout: post
title: About ME
permalink: /about/
comments: true
gallery_images:
  - IMG_2327.PNG
  - 6186cdc3-bac4-40f7-abd3-790d59576d53.jpg
  - 677b5227-5f3f-4968-ad46-4fb5f0153928.jpg
  - d0222888-8b0b-41c9-8874-75088b3cd7e1.jpg
  - IMG_7070.HEIC
  - IMG_0639.HEIC
---

## As a conversation Starter

Here are some places I have lived. Hello

<comment>
Flags are made using Wikipedia images
</comment>

<!-- OCS grammar: shared grid classes style the cards; the id connects JavaScript -->
<div class="ocs__grid ocs__grid--card" id="grid_container">
    <!-- content will be added here by JavaScript -->
</div>

<script>
    // 1. Make a connection to the HTML container defined in the HTML div
    var container = document.getElementById("grid_container"); // This container connects to the HTML div

    // 2. Define a JavaScript object for our http source and our data rows for the Living in the World grid
    var http_source = "https://upload.wikimedia.org/wikipedia/commons/";
    var living_in_the_world = [
        {"flag": "0/01/Flag_of_California.svg", "greeting": "Hey", "description": "California - forever"},
        {"flag": "4/41/Flag_of_India.svg", "greeting": "Namaste", "description": "India - 10 years"},
    ];

    // 3a. No CSS needed: ocs__grid--card adjusts its columns to the available space

    // 3b. Build grid items inside of our container for each row of data
    for (const location of living_in_the_world) {
        // OCS grammar: each location is a grid cell
        var gridItem = document.createElement("div");
        gridItem.className = "ocs__grid-cell";
        // Add "img" HTML tag for the flag
        var img = document.createElement("img");
        img.className = "ocs__image-frame ocs__image-frame--thumbnail"; // OCS grammar: framed flag thumbnail
        img.src = http_source + location.flag; // concatenate the source and flag
        img.alt = location.flag + " Flag"; // add alt text for accessibility

        // Add "p" HTML tag for the description
        var description = document.createElement("p");
        description.textContent = location.description; // extract the description

        // Add "p" HTML tag for the greeting
        var greeting = document.createElement("p");
        greeting.textContent = location.greeting;  // extract the greeting

        // Append img and p HTML tags to the grid item DIV
        gridItem.appendChild(img);
        gridItem.appendChild(description);
        gridItem.appendChild(greeting);

        // Append the grid item DIV to the container DIV
        container.appendChild(gridItem);
    }
</script>

### Journey through Life

Here is what I did at those places

<comment>
Same grid-building technique as the flags above, applied to my school journey. Icons are placeholders from Wikimedia Commons - swap them for real photos of each school whenever I get the chance.
</comment>

<div class="ocs__grid ocs__grid--card" id="grid_container_journey">
    <!-- content will be added here by JavaScript -->
</div>

<script>
    // 1. Make a connection to the HTML container defined in the HTML div
    var journeyContainer = document.getElementById("grid_container_journey"); // This container connects to the HTML div

    // 2. Define a JavaScript object for our icon source and our data rows for the Journey through Life grid
    var journey = [
        {"icon": "https://commons.wikimedia.org/wiki/Special:FilePath/School_icon.svg", "title": "🏫 Greenwood High International School", "description": "Elementary School (Private) - Bangalore, India"},
        {"icon": "https://commons.wikimedia.org/wiki/Special:FilePath/Classroom_icon.svg", "title": "🏫 Oak Valley Middle School", "description": "Middle School - San Diego, CA"},
        {"icon": "https://commons.wikimedia.org/wiki/Special:FilePath/Font_Awesome_5_solid_graduation-cap.svg", "title": "🎓 Del Norte High School", "description": "Currently a student - Class of 29, San Diego, CA"},
    ];

    // 3a. Same OCS card grid as the flags above, no extra CSS needed

    // 3b. Build grid items inside of our container for each row of data
    for (const stop of journey) {
        // OCS grammar: each school is a grid cell
        var journeyItem = document.createElement("div");
        journeyItem.className = "ocs__grid-cell";
        // Add "img" HTML tag for the school icon
        var journeyImg = document.createElement("img");
        journeyImg.className = "ocs__image-frame ocs__image-frame--thumbnail"; // OCS grammar: framed icon thumbnail
        journeyImg.src = stop.icon; // set the icon image
        journeyImg.alt = stop.title + " icon"; // add alt text for accessibility

        // Add "p" HTML tag for the school name
        var journeyTitle = document.createElement("p");
        journeyTitle.textContent = stop.title; // extract the title

        // Add "p" HTML tag for the description
        var journeyDescription = document.createElement("p");
        journeyDescription.textContent = stop.description; // extract the description

        // Append img and p HTML tags to the grid item DIV
        journeyItem.appendChild(journeyImg);
        journeyItem.appendChild(journeyTitle);
        journeyItem.appendChild(journeyDescription);

        // Append the grid item DIV to the container DIV
        journeyContainer.appendChild(journeyItem);
    }
</script>

### Culture, Family, and Fun

Everything for me, as for many others, revolves around family and faith.

- My background is pretty straightforward, I am 100% Indian and you can tell that by looking at my parents and grandparents.
- My family is what you call the strong base, we have 3 people living in the house: me, my mom, and my dad, for which I am very grateful. Soon my grandpa will come live with us.
- The gallery of pics below has some of my family, fun, culture, and faith memories.

<comment>
Gallery of Pics: the images are listed in gallery_images at the top of this page and laid out by the OCS gallery grid.
Note: browsers generally cannot display .HEIC images, so IMG_7070.HEIC and IMG_0639.HEIC should be converted to .jpg or .png and re-uploaded so they actually show up in the gallery.
</comment>
{% assign gallery_images = page.gallery_images %}
<div class="ocs__grid ocs__grid--gallery">
  {% for image in gallery_images %}
  <div class="ocs__grid-cell">
    <div class="ocs__image-frame ocs__image-frame--cover ocs__image-frame--thumbnail">
      <img src="{{site.baseurl}}/images/about/{{image}}" alt="Image {{forloop.index}}">
    </div>
  </div>
  {% endfor %}
</div>
