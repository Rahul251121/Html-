# HTML Interview Questions & Answers (Fresher Level, 2026)

**How this file is organised**

- **Part A**: The questions you gave (92 questions), divided topic-wise. Repeated questions are merged (for example, Q9 & Q69 are the same). The original question numbers are shown in brackets.
1. A1 Fundamentals and Document Structure
2. A2 Text, Headings and Formatting
3. A3 Lists
4. A4 Links and Anchors
5. A5 Images, Media and Graphics
6. A6 Tables
7. A7 Forms and Inputs
8. A8 Block, Inline, Attributes and CSS-related Basics
9. A9 Semantics
10. A10 Style Sheets
11. A11 Scripts and Embedding
12. A12 Others (marquee, responsive design, SEO)
- **Part B**: The extra questions suggested (web basics, modern HTML5, forms, accessibility, SEO, security and practical tasks).
1. B1 How the Web Works
2. B2 HTML5 and Modern Elements
3. B3 Forms (Beyond Basics)
4. B4 Accessibility
5. B5 SEO and Metadata
6. B6 Tables, Lists and Text Details
7. B7 Best Practices, Security and Performance
8. B8 Scenario and Practical Tasks (10 coding tasks with code)

---

# PART A: Your Questions (Topic-wise)

## A1. HTML Fundamentals and Document Structure

**Q. Write a basic HTML template. [Q4]**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My Page</title>
</head>
<body>
  <h1>Hello World</h1>
  <p>This is my first page.</p>
</body>
</html>
```

**Q. Explain the layout (structure) of an HTML page / What is HTML Layout? [Q13, Q49]**

An HTML page has two main parts inside `<html>`: `<head>` (metadata such as title, charset, links to CSS, not shown on the page) and `<body>` (visible content). Page layout is the arrangement of the visible parts: header, navigation, main content, sidebar and footer. Modern layouts use semantic tags (`<header>`, `<nav>`, `<main>`, `<aside>`, `<footer>`) and are styled with CSS.

**Q. Why do we need to use DOCTYPE in HTML? [Q22]**

`<!DOCTYPE html>` tells the browser to render the page in **standards mode** using the HTML5 rules. Without it, the browser may use **quirks mode**, which imitates old browser behaviour and can make the layout inconsistent.

**Q. Is `<!DOCTYPE html>` an HTML tag? [Q72]**

No. It is a *declaration* (instruction) to the browser, not an HTML element. It has no closing tag and is not case-sensitive.

**Q. If I do not put `<!DOCTYPE html>`, will HTML5 work? [Q81]**

Most HTML5 tags will still be parsed and displayed, but the browser switches to quirks mode, so layout and CSS may behave unpredictably. Always include it.

**Q. What tags can be used inside the `<head>` tag? [Q47]**

`<title>`, `<meta>`, `<link>`, `<style>`, `<script>`, `<base>` and `<noscript>`.

**Q. What are meta tags? Why are they important? What is their purpose? [Q48, Q84]**

Meta tags give *metadata* about the page. They are not displayed but are read by browsers, search engines and social media sites. Uses: character encoding (`<meta charset="UTF-8">`), viewport for responsive design, page description for SEO, author, robots instructions and social sharing (Open Graph).

```html
<meta name="description" content="Learn HTML step by step">
```

**Q. What is the `lang` attribute used for? [Q37]**

It declares the language of the page or element (`<html lang="en">`). It helps screen readers choose the right pronunciation, helps search engines, and lets browsers offer correct translation and spell-check.

**Q. How are comments added in HTML? [Q41]**

```html
<!-- This is a comment -->
```

Comments are ignored by the browser but visible in the page source.

**Q. Is there any need to change web browsers to support HTML5? [Q75]**

No. All modern browsers (Chrome, Edge, Firefox, Safari) support HTML5. Very old browsers (like IE8 and below) needed polyfills such as html5shiv.

**Q. What are tags and attributes in HTML? What is an attribute? [Q19, Q38, Q60]**

A **tag** marks the start or end of an element, for example `<p>`. An **attribute** gives extra information about an element and is written in the opening tag as `name="value"`.

```html
<a href="https://example.com" target="_blank">Visit</a>
```

Here `href` and `target` are attributes.

**Q. What is the difference between HTML elements and tags? [Q68]**

A tag is just the markup (`<p>` or `</p>`). An element is the full thing: opening tag + content + closing tag, for example `<p>Hello</p>`.

**Q. Do all HTML tags have an end tag? [Q66]**

No. *Container* tags have an end tag (`<p>...</p>`). *Void/empty* tags do not (`<br>`, `<img>`, `<hr>`, `<input>`).

**Q. Define void elements / What are empty elements? [Q30, Q53, Q71]**

Void (empty) elements cannot have child content and have no closing tag. Examples: `<br>`, `<hr>`, `<img>`, `<input>`, `<meta>`, `<link>`, `<area>`, `<col>`, `<source>`, `<track>`, `<wbr>`.

**Q. How is a container tag different from an empty tag? [Q54]**

A container tag has an opening tag, content and a closing tag (`<h1>Title</h1>`). An empty tag has no content and no closing tag (`<br>`).

**Q. Explain about "tag". [Q87]**

A tag is a keyword inside angle brackets (`< >`) that tells the browser how to treat content. Most tags come in pairs (opening and closing); the closing tag has a `/`. Tags can be nested and carry attributes.

---

## A2. Text, Headings and Formatting

**Q. How do you underline text in HTML? [Q3]**

Best way is CSS: `<span style="text-decoration: underline;">text</span>`. HTML also has the `<u>` tag, which in HTML5 means "text with an unarticulated annotation" (like a misspelling mark), so avoid using it only for decoration.

**Q. What are the various heading tags and their importance? How many types of headings are there? [Q35, Q67]**

Six: `<h1>` (most important) to `<h6>` (least). They create a document outline, help SEO and help screen-reader users navigate. Use one `<h1>` per page and do not skip levels.

**Q. Are `<b>` and `<strong>` the same? [Q39]**

Both look bold, but `<b>` is only visual styling, while `<strong>` means the text has **strong importance**, and screen readers may emphasise it.

**Q. What is the difference between `<em>` and `<i>`? [Q40]**

Both look italic. `<em>` means **emphasis** (changes the meaning or stress of a sentence). `<i>` is for alternate voice, technical terms, foreign words or thoughts, with no emphasis.

**Q. What are formatting tags in HTML? [Q86]**

`<b>`, `<strong>`, `<i>`, `<em>`, `<u>`, `<mark>`, `<small>`, `<sub>`, `<sup>`, `<del>`, `<ins>`.

**Q. What tags are used to separate a section of text? [Q55]**

`<p>` (paragraph), `<br>` (line break), `<hr>` (horizontal rule/thematic break), `<div>`, `<section>`, and heading tags.

**Q. How does one insert a copyright sign? [Q20]**

Use `&copy;` or `&#169;`.

**Q. What is an entity? [Q21]**

An HTML entity is a code used to display reserved or special characters. It starts with `&` and ends with `;`. Examples: `&lt;` (<), `&gt;` (>), `&amp;` (&), `&nbsp;` (non-breaking space), `&copy;` (©).

**Q. How can we add symbols in HTML? [Q51]**

Use entity names (`&hearts;`), entity numbers (`&#9829;`), or hex codes (`&#x2665;`). You can also type the character directly if the file uses UTF-8.

---

## A3. Lists

**Q. What are the different types of lists in HTML? [Q1]**

1. **Ordered list** `<ol>`: numbered items.
2. **Unordered list** `<ul>`: bulleted items.
3. **Description list** `<dl>` with `<dt>` (term) and `<dd>` (description).

```html
<ul><li>HTML</li><li>CSS</li></ul>
<ol><li>Step 1</li><li>Step 2</li></ol>
```

**Q. Differentiate between an ordered and an unordered list. [Q89]**

An ordered list (`<ol>`) shows items in a sequence with numbers or letters, and the order matters (steps, rankings). An unordered list (`<ul>`) shows bullets, and order does not matter (features, menu items).

---

## A4. Links and Anchors

**Q. Define an anchor tag / What is an anchor tag? [Q29, Q52]**

`<a>` creates a hyperlink using the `href` attribute. It can link to another page, a file, an email, a phone number or a section in the same page.

```html
<a href="https://example.com">Click here</a>
```

**Q. How do you create a link in HTML? [Q42]**

Use `<a href="URL">Link text</a>`.

**Q. Where can you use hyperlinks? [Q5]**

On text, images, buttons, headings, list items (menus), image maps; and they can point to web pages, sections of a page, files (PDF), email (`mailto:`), phone (`tel:`) and downloads.

**Q. Does a hyperlink only apply to text? [Q88]**

No. You can wrap images, icons, buttons or any inline/block content inside `<a>`.

**Q. How do you redirect to a particular section of a page? [Q36]**

Give the target an `id` and link to it with `#id`.

```html
<a href="#contact">Go to Contact</a>
...
<h2 id="contact">Contact</h2>
```

**Q. How do you open a hyperlink in another window or tab? [Q57]**

Use `target="_blank"`. For security, add `rel="noopener noreferrer"`.

```html
<a href="https://example.com" target="_blank" rel="noopener noreferrer">Open</a>
```

**Q. What is the use of the `target` attribute in the `<link>` tag? [Q43]**

This is a trick question. `<link>` does **not** support `target`. The `target` attribute belongs to `<a>`, `<form>` and `<base>`. The `<link>` tag uses `rel`, `href` and `type` to connect external resources like CSS files.

**Q. Difference between the link tag `<link>` and the anchor tag `<a>`? [Q62]**

| `<link>` | `<a>` |
|---|---|
| Goes in `<head>` | Goes in `<body>` |
| Connects external resources (CSS, icons) | Creates clickable hyperlinks |
| Not visible, void element | Visible, container element |
| Uses `rel` and `href` | Uses `href` and `target` |

**Q. What color do clicked links appear? [Q14]**

By default: unvisited link is blue, **visited link is purple**, and an active link (while being clicked) is red. This can be changed with CSS.

---

## A5. Images, Media and Graphics

**Q. How do you insert images into an HTML document? [Q6]**

```html
<img src="photo.jpg" alt="A group of students" width="300">
```

**Q. Define the purpose of "ALT" in an image. [Q7]**

`alt` gives alternative text: it is shown if the image fails to load, read by screen readers for visually impaired users, and used by search engines to understand the image.

**Q. How do you make a picture the background image of a web page? [Q70]**

Use CSS: `body { background-image: url("bg.jpg"); }`. The old `<body background="bg.jpg">` attribute is deprecated.

**Q. What is the difference between the `<figure>` tag and the `<img>` tag? [Q63]**

`<img>` just displays an image. `<figure>` is a semantic container for self-contained content (image, chart, code, video) that can have a caption via `<figcaption>`.

**Q. What is the use of the `<figure>` and `<figcaption>` tags in HTML5? [Q76, Q77]**

`<figure>` groups media or content with its caption. `<figcaption>` provides the caption or legend for it.

```html
<figure>
  <img src="map.png" alt="City map">
  <figcaption>Fig 1: City map</figcaption>
</figure>
```

**Q. How do you add a video to an HTML page? [Q16]**

```html
<video width="640" controls>
  <source src="movie.mp4" type="video/mp4">
  <source src="movie.webm" type="video/webm">
  Your browser does not support video.
</video>
```

**Q. What media formats are supported by HTML? [Q17]**

Video: MP4 (H.264), WebM, Ogg. Audio: MP3, WAV, Ogg. Images: JPEG, PNG, GIF, SVG, WebP, AVIF.

**Q. What are the media element tags introduced by HTML5? [Q58]**

`<audio>`, `<video>`, `<source>`, `<track>`, `<embed>`, plus `<canvas>` and inline `<svg>` for graphics.

**Q. What is SVG? [Q74]**

Scalable Vector Graphics: an XML-based format that draws shapes with math instead of pixels, so it never loses quality when zoomed. It can be used inline in HTML or as an image file, and is ideal for logos and icons.

**Q. Define what a Canvas is / What is the canvas element in HTML5? [Q25, Q73]**

`<canvas>` is a rectangular area where you draw graphics (shapes, charts, animations, games) using JavaScript. It is pixel-based (raster), unlike SVG.

```html
<canvas id="c" width="200" height="100"></canvas>
```

---

## A6. Tables

**Q. List the tags used to display data in tabular form. [Q12]**

`<table>`, `<tr>` (row), `<th>` (header cell), `<td>` (data cell), `<caption>`, `<thead>`, `<tbody>`, `<tfoot>`, `<colgroup>`, `<col>`.

**Q. Difference between cell padding and cell spacing? [Q59]**

**Cellpadding** = space between a cell's content and its border (inside the cell). **Cellspacing** = space between two cells. Both HTML attributes are deprecated; use CSS `padding` and `border-spacing`.

---

## A7. Forms and Inputs

**Q. What is an HTML form? [Q27]**

A `<form>` collects user input (text, choices, files) and sends it to a server. It has `action` (where to send) and `method` (GET/POST) attributes.

**Q. How do you add a button in HTML? What is the button tag? [Q10, Q78]**

```html
<button type="button">Click Me</button>
```

`<button>` can contain text, images and HTML. Its `type` can be `submit` (default inside a form), `reset` or `button`.

**Q. Create a drop-down list example. [Q31]**

```html
<select name="course">
  <option value="html">HTML</option>
  <option value="css" selected>CSS</option>
  <option value="js">JavaScript</option>
</select>
```

**Q. What is the `<datalist>` tag? Is it the same as `<select>`? [Q64, Q80]**

`<datalist>` provides *suggestions* for an `<input>`; the user can still type any value. `<select>` forces the user to pick only from the listed options. So no, they are not the same.

```html
<input list="browsers">
<datalist id="browsers"><option value="Chrome"><option value="Firefox"></datalist>
```

**Q. Explain the new input types provided by HTML5 for forms. What are the new `<input>` types for form validation? [Q65, Q83]**

`email`, `url`, `number`, `range`, `date`, `time`, `datetime-local`, `month`, `week`, `color`, `search`, `tel`. Browsers validate some of them automatically (such as `email`, `url`, `number`) and show proper keyboards on mobile.

**Q. What is the use of the `required` attribute in HTML5? [Q82]**

It makes a field mandatory. The browser blocks form submission and shows a message if the field is empty.

**Q. How can you perform form validation using HTML? [Q90]**

Use built-in attributes: `required`, `type="email"`, `pattern`, `min`, `max`, `minlength`, `maxlength`.

```html
<input type="text" pattern="[A-Za-z]{3,}" required>
```

---

## A8. Block, Inline, Attributes and CSS-related Basics

**Q. What is a span tag used for? [Q11]**

`<span>` is a generic inline container used to style or target part of a text with CSS or JavaScript.

**Q. Differentiate between inline and block elements. [Q23]**

Block elements start on a new line and take the full available width (`<div>`, `<p>`, `<h1>`, `<ul>`). Inline elements stay in the flow of text and take only the width they need (`<span>`, `<a>`, `<b>`, `<img>`).

**Q. Can you change an inline element to a block element? [Q32]**

Yes, with CSS: `display: block;` (and the reverse with `display: inline;`).

**Q. Are `<div>` and `<span>` similar? What are the differences? [Q44, Q45]**

Both are generic, non-semantic containers with no default look. Differences:

| `<div>` | `<span>` |
|---|---|
| Block-level | Inline |
| Groups large sections or layouts | Styles small pieces of text |
| Starts on a new line | Stays in the same line |

**Q. What is the `class` attribute in HTML? [Q33]**

It gives an element one or more class names so CSS or JavaScript can select many elements at once: `<p class="note big">`.

**Q. What is the difference between `id` and `class`? [Q34]**

`id` is **unique** in a page (one element only) and is also used for link targets (`#id`). `class` can be reused on many elements and one element can have multiple classes.

**Q. Define what a Box Model is. [Q28]**

Every element is a rectangular box made of: **content**, **padding**, **border** and **margin** (from inside to outside).

**Q. Difference between `display: none` and `visibility: hidden`? [Q61]**

`display: none` removes the element completely from the layout (no space is kept). `visibility: hidden` hides it but keeps its space.

---

## A9. Semantics

**Q. What is semantics in HTML? [Q2]**

Semantics means using tags that describe the *meaning* of content (`<nav>`, `<article>`, `<footer>`) instead of generic ones (`<div>`). It improves accessibility, SEO and code readability.

**Q. What are semantic elements? [Q50]**

Tags with meaning: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`, `<figure>`, `<figcaption>`, `<time>`, `<mark>`, `<details>`, `<summary>`.

**Q. What are non-semantic elements? [Q85]**

Tags that say nothing about their content: `<div>` and `<span>` (also presentational tags like `<b>` and `<i>` in old usage).

**Q. What is the use of the `<details>` and `<summary>` tags? [Q79]**

They create a built-in collapsible widget with no JavaScript. `<summary>` is the visible heading and `<details>` holds the hidden content that opens on click.

```html
<details>
  <summary>What is HTML?</summary>
  <p>HyperText Markup Language.</p>
</details>
```

---

## A10. Style Sheets

**Q. What is a style sheet? [Q9, Q69]**

A style sheet (CSS) is a set of rules that controls how HTML looks: colors, fonts, spacing and layout. It separates content (HTML) from design (CSS).

**Q. In how many ways can you apply CSS to your HTML file? [Q56]**

Three: **Inline** (`style` attribute), **Internal** (`<style>` in `<head>`) and **External** (`<link rel="stylesheet" href="style.css">`).

**Q. What is the hierarchy of style sheets? [Q15]**

Priority from highest to lowest: **inline style** > **internal and external style sheets** (when equal, the one that comes *last* wins) > **browser default style**.

---

## A11. Scripts and Embedding

**Q. What are the ways to insert JavaScript into your document? [Q24]**

Inline (event attributes like `onclick`), internal (`<script>...</script>`) and external (`<script src="app.js"></script>`).

**Q. What is a script tag used for? [Q26]**

`<script>` embeds or links JavaScript code in the page. Attributes `defer` and `async` control loading.

**Q. What is the iframe tag used for? [Q18]**

`<iframe>` embeds another web page inside the current page (YouTube video, Google Map, ads).

```html
<iframe src="https://example.com" width="600" height="400" title="Example"></iframe>
```

**Q. How can we create a nested webpage in HTML? [Q46]**

Using `<iframe>`, which places one page inside another.

---

## A12. Others

**Q. What is a marquee? [Q8]**

`<marquee>` scrolled text or images across the page. It is **deprecated** and should not be used; use CSS animations instead.

**Q. What is responsive design in HTML? [Q91]**

A design that adapts to every screen size (mobile, tablet, desktop). In HTML, use the viewport meta tag (`<meta name="viewport" content="width=device-width, initial-scale=1">`), flexible images (`<img srcset>` or `<picture>`) and CSS media queries.

**Q. How can you optimise a website for search engines? [Q92]**

Use a good `<title>` and meta description, proper heading order, semantic tags, `alt` text for images, descriptive link text, clean URLs, mobile-friendly viewport, fast loading, sitemap and `robots.txt`.

---

# PART B: Extra Suggested Questions (Topic-wise)

## B1. How the Web Works (Basics)

**Q1. What is the internet, and how is it different from the World Wide Web?**

The internet is the global network of connected computers and cables (the infrastructure). The World Wide Web is a service that runs on the internet: a collection of web pages accessed using HTTP and browsers. Email and file transfer are other internet services.

**Q2. What happens when you type a URL in the browser and press Enter?**

1. The browser checks its cache.
2. DNS converts the domain name into an IP address.
3. The browser opens a TCP connection to the server (and a TLS handshake for HTTPS).
4. It sends an HTTP request.
5. The server sends back a response (HTML).
6. The browser parses the HTML into the DOM, downloads CSS, JS and images, then builds the layout and paints the page.

**Q3. What is the difference between a website and a webpage?**

A webpage is a single document (one HTML file). A website is a collection of related web pages under one domain.

**Q4. What is a web server, and what is a web browser?**

A web server stores website files and sends them when requested (Apache, Nginx). A browser is the client software that requests, receives and displays them (Chrome, Firefox).

**Q5. What is the client-server model?**

The client (browser) sends requests, and the server processes them and sends responses. Many clients can use one server.

**Q6. What is HTTP, and what is the difference between HTTP and HTTPS?**

HTTP (HyperText Transfer Protocol) is the set of rules for transferring web data. HTTPS is HTTP with SSL/TLS encryption, so data is secure and the site is verified. HTTPS also gives a padlock, better SEO and user trust.

**Q7. What are HTTP methods? Which ones can an HTML form use?**

GET (fetch data), POST (send or create data), PUT (update/replace), DELETE (remove). An HTML form can use only **GET and POST**.

**Q8. What are HTTP status codes?**

- **200** OK
- **301** Moved permanently (redirect)
- **404** Not found
- **500** Internal server error
Groups: 1xx info, 2xx success, 3xx redirect, 4xx client error, 5xx server error.

**Q9. What is DNS, and why do we need it?**

The Domain Name System works like a phonebook: it converts human-readable domain names (google.com) into IP addresses (like 142.250.x.x) that computers use.

**Q10. What is an IP address, and what is a domain name?**

An IP address is the numeric address of a device on a network. A domain name is the easy-to-remember name mapped to that address.

**Q11. What are the parts of a URL?**

`https://www.example.com:443/products/shoes?id=5&color=red#reviews`
- Protocol: `https`
- Domain: `www.example.com`
- Port: `443`
- Path: `/products/shoes`
- Query string: `?id=5&color=red`
- Fragment: `#reviews`

**Q12. What is the difference between an absolute URL and a relative URL?**

Absolute URL has the full address (`https://site.com/img/a.png`). Relative URL is based on the current page's location (`img/a.png` or `../a.png`).

**Q13. What is a web hosting service?**

A company that stores your website files on a server connected to the internet so others can access them (examples: Netlify, GitHub Pages, shared or cloud hosting).

**Q14. What is the difference between static and dynamic websites?**

Static: fixed content, the same for everyone, made with HTML/CSS/JS. Dynamic: content is generated by server-side code and a database, and can differ per user (login, shopping cart).

**Q15. What is the role of HTML, CSS and JavaScript in a webpage?**

HTML = structure and content. CSS = style and layout. JavaScript = behaviour and interactivity.

**Q16. What is a browser engine?**

The part of the browser that reads HTML/CSS and renders the page: Blink (Chrome, Edge), Gecko (Firefox), WebKit (Safari).

**Q17. What is the DOM, and how does the browser turn HTML into it?**

The Document Object Model is a tree of objects representing the page. The browser parses HTML tags into nodes, forming the tree, which JavaScript can read and change.

**Q18. What is cross-browser compatibility?**

Making sure a website works and looks the same on different browsers and devices. Use standard HTML, test on multiple browsers and avoid deprecated tags.

**Q19. What is a favicon, and how do you add one?**

The small icon shown in the browser tab.

```html
<link rel="icon" href="favicon.ico" type="image/x-icon">
```

**Q20. What is the role of `index.html`?**

It is the default file a server returns when a folder or the home URL is requested, so `example.com/` loads `index.html`.

---

## B2. HTML5 and Modern Elements

**Q21. What is the `<picture>` element, and how does it differ from `<img>`?**

`<picture>` lets the browser choose between multiple image sources (format or screen size), with `<img>` as a fallback. `<img>` has only one source.

```html
<picture>
  <source srcset="photo.avif" type="image/avif">
  <source srcset="photo.webp" type="image/webp">
  <img src="photo.jpg" alt="Photo">
</picture>
```

**Q22. What are `srcset` and `sizes`?**

`srcset` lists different image files with their widths; `sizes` tells the browser how wide the image will be displayed, so it picks the best file for the device (saves data).

**Q23. What is lazy loading?**

`loading="lazy"` on `<img>` or `<iframe>` delays loading until it is near the viewport, which speeds up the initial page load.

**Q24. What is the `<dialog>` element?**

A native popup/modal box. It is opened with JavaScript (`dialog.showModal()`) and closed with `close()`, with built-in focus handling.

**Q25. What is the `<template>` tag?**

Holds HTML that is not rendered when the page loads. JavaScript can clone it later and insert it into the page.

**Q26. What are `<mark>`, `<time>`, `<abbr>`, `<address>`, `<cite>` used for?**

- `<mark>`: highlight text
- `<time datetime="2026-01-01">`: machine-readable date/time
- `<abbr title="HyperText Markup Language">HTML</abbr>`: abbreviation
- `<address>`: contact info
- `<cite>`: title of a creative work

**Q27. What are `<progress>` and `<meter>`? How are they different?**

`<progress>` shows the completion of a task (download, upload). `<meter>` shows a measurement within a known range (disk usage, score).

**Q28. What are the common `<audio>` and `<video>` attributes?**

`controls`, `autoplay`, `muted`, `loop`, `preload`, `poster` (video only), `width` and `height`. Autoplay usually works only when `muted`.

**Q29. What is the `<track>` tag?**

Adds text tracks (subtitles, captions) to `<video>` or `<audio>`, using WebVTT files.

**Q30. What is the `<source>` tag?**

Specifies multiple media files for `<video>`, `<audio>` or `<picture>`; the browser picks the first supported one.

**Q31. What is the `<noscript>` tag?**

Content shown only when JavaScript is disabled or not supported.

**Q32. What is `<wbr>`, and what is `<br>` vs `<hr>`?**

`<wbr>` suggests a possible line-break point in a long word. `<br>` is a forced line break. `<hr>` is a horizontal line showing a thematic break.

**Q33. What is the `<base>` tag?**

Sets the base URL (and default `target`) for all relative links in the page. Only one is allowed, in `<head>`.

**Q34. What is `<main>`, and why only once per page?**

It holds the primary, unique content of the page. It must appear only once (and not inside header/footer/nav/aside) so assistive technology can jump directly to the main content.

**Q35. What is the difference between `<section>`, `<article>`, `<aside>`, `<header>` and `<footer>`?**

- `<section>`: thematic group of content, usually with a heading
- `<article>`: self-contained content that makes sense alone (blog post, news)
- `<aside>`: side content (sidebar, ads, related links)
- `<header>`: intro or heading area of a page/section
- `<footer>`: closing info (copyright, links) of a page/section

**Q36. What are `data-*` attributes?**

Custom attributes to store extra data on an element, accessible by JavaScript: `<li data-id="25" data-role="admin">`.

**Q37. What is the `contenteditable` attribute?**

Makes an element's content editable by the user in the browser: `<p contenteditable="true">`.

**Q38. What is the `draggable` attribute?**

`draggable="true"` allows an element to be dragged (used with the Drag and Drop API).

**Q39. What are `hidden` and `inert` attributes?**

`hidden` hides the element from display and the accessibility tree. `inert` makes an element and its children non-interactive (cannot be clicked, focused or read by assistive tech), useful behind modals.

**Q40. What are `defer` and `async` on a script tag?**

Both download the script without blocking HTML parsing. `async` runs the script as soon as it is downloaded (order not guaranteed). `defer` runs it after the HTML is fully parsed, in order.

**Q41. What is the difference between `<script>` in head and at the end of body?**

In `<head>` (without defer/async) it blocks parsing and slows page display. At the end of `<body>`, the page content loads first. Modern practice: put in head with `defer`.

**Q42. Why use `rel="noopener noreferrer"` with `target="_blank"`?**

Without it, the new page can access `window.opener` and potentially redirect the original page (tabnabbing). `noopener` prevents this; `noreferrer` also hides the referrer info. (Modern browsers apply noopener by default, but it is still good practice.)

**Q43. What are `preload`, `prefetch` and `preconnect`?**

- `preload`: fetch a critical resource needed *now* (font, hero image)
- `prefetch`: fetch a resource likely needed on a *future* page
- `preconnect`: open an early connection to another domain

```html
<link rel="preload" href="font.woff2" as="font" crossorigin>
```

**Q44. What are localStorage, sessionStorage and cookies? How are they different?**

| | localStorage | sessionStorage | Cookies |
|---|---|---|---|
| Lifetime | Until cleared | Until tab closes | Until expiry date |
| Size | ~5 MB | ~5 MB | ~4 KB |
| Sent to server | No | No | Yes, with every request |

**Q45. What are the Geolocation API and Web Workers (basic idea)?**

Geolocation API gets the user's location (with permission) using `navigator.geolocation`. Web Workers run JavaScript in a background thread so the page does not freeze.

---

## B3. Forms (Beyond Basics)

**Q46. What is the difference between GET and POST in forms?**

GET puts data in the URL (visible, bookmarkable, limited length), used for searching. POST sends data in the request body (hidden, no size limit), used for logins, uploads and sensitive data.

**Q47. What are the `action` and `method` attributes of a form?**

`action` is the URL that receives the form data. `method` is how it is sent (`get` or `post`).

**Q48. What is `enctype="multipart/form-data"`?**

It tells the browser how to encode form data. It is required when the form uploads files (`<input type="file">`) and must be used with `method="post"`.

**Q49. What is the difference between `name` and `id` in form fields?**

`name` is the key sent to the server with the value. `id` is a unique identifier used by CSS, JavaScript and `<label for>`.

**Q50. What are `placeholder`, `readonly`, `disabled` and `autofocus`? Difference between `readonly` and `disabled`?**

`placeholder` is a hint text, `autofocus` focuses a field on load. `readonly` field cannot be edited but **is submitted** and can be focused. `disabled` field cannot be edited or focused and is **not submitted**.

**Q51. What are `pattern`, `min`, `max`, `minlength` and `maxlength`?**

`pattern` = regex the value must match. `min`/`max` = limits for numbers and dates. `minlength`/`maxlength` = limits for text length.

**Q52. What is the `autocomplete` attribute?**

Tells the browser whether and how to autofill a field (`autocomplete="off"`, `"email"`, `"current-password"`).

**Q53. What are `<fieldset>` and `<legend>`?**

`<fieldset>` groups related form controls in a box; `<legend>` gives that group a caption.

**Q54. What is `<label>`, and why is `for` important?**

`<label for="email">` links the label to the input with `id="email"`. Clicking the label focuses the input, and screen readers announce it. This is essential for accessibility.

**Q55. Difference between `<input type="button">`, `<button>` and `<input type="submit">`?**

`<input type="button">` is a plain button with text via `value` (does nothing by itself). `<input type="submit">` submits the form. `<button>` is flexible: it can contain HTML and images, and its behaviour is set by `type`.

**Q56. How do you create radio buttons that belong to one group?**

Give them the same `name`, so only one can be selected.

```html
<input type="radio" name="gender" value="male" id="m"><label for="m">Male</label>
<input type="radio" name="gender" value="female" id="f"><label for="f">Female</label>
```

**Q57. What is the `<optgroup>` tag?**

Groups related `<option>` items in a `<select>` under a heading.

**Q58. What is `<output>`?**

Displays the result of a calculation or user action in a form (such as a slider value).

**Q59. What is `<textarea>`, and how do you control its size?**

A multi-line text input. Control size with `rows` and `cols` attributes (or CSS `width`/`height`).

**Q60. What is the `novalidate` attribute?**

Added to `<form>` to turn off the browser's built-in validation on submit.

---

## B4. Accessibility (a11y)

**Q61. What is web accessibility, and why does it matter?**

Making websites usable by everyone, including people with visual, hearing, motor or cognitive disabilities. It matters for inclusion, legal compliance, better SEO and a better experience for all users.

**Q62. What is ARIA? What are `role`, `aria-label` and `aria-hidden`?**

ARIA (Accessible Rich Internet Applications) adds extra accessibility info when HTML alone is not enough. `role` defines what an element is, `aria-label` gives it an accessible name, `aria-hidden="true"` hides it from assistive technology.

**Q63. What is the first rule of ARIA?**

Do not use ARIA if a native HTML element already does the job. Use `<button>`, not `<div role="button">`.

**Q64. How do semantic tags help screen readers?**

Screen readers announce landmarks (navigation, main, footer) and let users jump between them, instead of reading everything in order.

**Q65. Why must heading levels be in order?**

Screen-reader users navigate by headings like an outline. Skipping levels (h1 to h4) confuses the structure.

**Q66. How do you make images, forms, tables and links accessible?**

Images: meaningful `alt`. Forms: `<label>` for every field. Tables: `<th>`, `scope` and `<caption>`. Links: descriptive text.

**Q67. What is the `tabindex` attribute?**

Controls keyboard focus order. `tabindex="0"` adds an element to the natural tab order, `-1` makes it focusable only by script, and positive values are discouraged.

**Q68. What is a "skip to content" link?**

A link at the top of the page (`<a href="#main">Skip to content</a>`) that lets keyboard and screen-reader users bypass the navigation menu.

**Q69. What is WCAG?**

Web Content Accessibility Guidelines by W3C: the international standard for web accessibility, with levels A, AA and AAA.

**Q70. Why is "click here" bad link text?**

It has no meaning out of context (screen readers list links alone) and is weak for SEO. Use descriptive text like "Download the 2026 report".

---

## B5. SEO and Metadata

**Q71. What is the importance of the `<title>` tag for SEO?**

It appears in search results and browser tabs, and is a main ranking signal. Keep it unique per page and about 50 to 60 characters.

**Q72. What is a meta description?**

A short summary (about 150 to 160 characters) shown under the title in search results. It does not directly rank but affects click-through.

**Q73. What is the viewport meta tag, and why is it needed?**

`<meta name="viewport" content="width=device-width, initial-scale=1">` tells mobile browsers to match the device width. Without it, mobile shows a zoomed-out desktop layout and responsive CSS fails.

**Q74. What is the `charset` meta tag, and what is UTF-8?**

`<meta charset="UTF-8">` sets the character encoding. UTF-8 supports almost all languages and symbols and should be the first tag in `<head>`.

**Q75. What are Open Graph tags?**

Meta tags (`og:title`, `og:image`, `og:description`) that control how a page looks when shared on Facebook, LinkedIn, WhatsApp, etc.

**Q76. What is `rel="canonical"`?**

`<link rel="canonical" href="...">` tells search engines which URL is the main version of duplicate or similar pages.

**Q77. What are `nofollow` and `noopener` link attributes?**

`nofollow` tells search engines not to pass ranking credit to the link (ads, user comments). `noopener` is a security attribute for `target="_blank"` links.

**Q78. What are sitemap.xml and robots.txt?**

`sitemap.xml` lists the URLs of a site to help search engines find pages. `robots.txt` tells crawlers which parts of the site they may or may not crawl.

**Q79. What is structured data or schema markup?**

Extra code (usually JSON-LD, using schema.org vocabulary) that tells search engines exactly what the content is (product, recipe, event), enabling rich results.

**Q80. How does the `lang` attribute affect SEO and accessibility?**

It tells search engines the page language for correct regional results, and tells screen readers which pronunciation to use.

---

## B6. Tables, Lists and Text Details

**Q81. What are `colspan` and `rowspan`?**

`colspan` merges cells across columns; `rowspan` merges cells across rows.

```html
<td colspan="2">Merged across 2 columns</td>
```

**Q82. What are `<thead>`, `<tbody>`, `<tfoot>`, `<caption>`, `<th>` and `<colgroup>`?**

`<thead>` = header rows, `<tbody>` = main rows, `<tfoot>` = footer/summary rows, `<caption>` = table title, `<th>` = header cell (bold and centered by default), `<colgroup>` = groups columns so they can be styled together.

**Q83. What is the `scope` attribute in `<th>`?**

`scope="col"` or `scope="row"` tells assistive technology whether the header applies to a column or a row.

**Q84. What is a description list?**

`<dl>` holds term (`<dt>`) and description (`<dd>`) pairs, used for glossaries and key-value data.

**Q85. How do you create nested lists?**

Put a new `<ul>` or `<ol>` *inside* an `<li>`.

```html
<ul>
  <li>Frontend
    <ul><li>HTML</li><li>CSS</li></ul>
  </li>
</ul>
```

**Q86. What are the `start` and `reversed` attributes of `<ol>`?**

`start="5"` begins numbering at 5. `reversed` counts down.

**Q87. What is the difference between `<pre>` and `<code>`?**

`<pre>` keeps whitespace and line breaks exactly as written (preformatted text). `<code>` marks inline computer code (usually monospace). Used together for code blocks: `<pre><code>...</code></pre>`.

**Q88. What are `<sub>`, `<sup>`, `<del>`, `<ins>`, `<small>` and `<blockquote>` used for?**

`<sub>` subscript (H<sub>2</sub>O), `<sup>` superscript (x<sup>2</sup>), `<del>` deleted text (strikethrough), `<ins>` inserted text (underline), `<small>` fine print, `<blockquote>` a long quotation from another source.

**Q89. What is whitespace collapsing in HTML?**

The browser collapses multiple spaces, tabs and new lines into a single space. To force extra spaces use `&nbsp;`, `<br>` or `<pre>`.

**Q90. What are `&nbsp;`, `&lt;` and `&gt;`, and why do we need them?**

`&nbsp;` = non-breaking space, `&lt;` = `<`, `&gt;` = `>`. They show reserved characters as text without the browser mistaking them for tags.

---

## B7. Best Practices, Security and Performance

**Q91. What is valid vs invalid HTML? How do you validate it?**

Valid HTML follows the W3C rules (proper nesting, required attributes, closed tags). Check it using the **W3C Markup Validator** (validator.w3.org).

**Q92. What is well-formed HTML, and what is a self-closing tag?**

Well-formed: tags properly opened, closed and nested, attribute values quoted. Self-closing tags (such as `<br />`, `<img />`) close themselves; in HTML5 the `/` is optional.

**Q93. Why avoid inline styles and deprecated tags (`<font>`, `<center>`, `<marquee>`)?**

Inline styles mix content with design and are hard to maintain. Deprecated tags are not part of the modern standard, may stop working and hurt accessibility. Use CSS instead.

**Q94. What is HTML minification?**

Removing unneeded spaces, comments and line breaks from the code to reduce file size and load faster.

**Q95. How do you reduce page load time using only HTML?**

Use `loading="lazy"` for images, set image `width`/`height`, use `defer`/`async` for scripts, `preload` critical files, `preconnect` to other domains, proper image formats and avoid unnecessary iframes.

**Q96. Which image format should you use when? (JPEG, PNG, WebP, AVIF, SVG)**

- **JPEG**: photos
- **PNG**: transparency, sharp graphics
- **WebP / AVIF**: modern, smaller files for both photos and graphics
- **SVG**: logos and icons (scalable)
- **GIF**: simple animations

**Q97. What is XSS, and why should user input never be inserted as raw HTML?**

Cross-Site Scripting: an attacker injects malicious script through input (comments, search box) which then runs in other users' browsers. Always escape or sanitize user input before showing it.

**Q98. What is the `sandbox` attribute on an iframe?**

It restricts what the embedded page can do (no scripts, forms, popups) unless you allow it with specific values like `allow-scripts`.

**Q99. What is `integrity` (SRI) on script and link tags?**

Subresource Integrity: a hash that the browser checks against the downloaded file. If a CDN file is tampered with, the browser refuses to run it.

```html
<script src="https://cdn.example.com/lib.js" integrity="sha384-..." crossorigin="anonymous"></script>
```

**Q100. What is the difference between HTML, XHTML and XML?**

HTML displays content and is forgiving of errors. XHTML is HTML written with strict XML rules (all tags closed, lowercase, quoted attributes). XML is a general data-storage format with custom tags and no display purpose.

---

## B8. Scenario and Practical Tasks

**1. Registration form using only HTML validation**

```html
<form action="/register" method="post">
  <label for="name">Name</label>
  <input type="text" id="name" name="name" required minlength="3">

  <label for="email">Email</label>
  <input type="email" id="email" name="email" required>

  <label for="pass">Password</label>
  <input type="password" id="pass" name="password" required minlength="8">

  <label for="age">Age</label>
  <input type="number" id="age" name="age" min="18" max="60">

  <button type="submit">Register</button>
</form>
```

**2. Page layout with semantic tags**

```html
<body>
  <header><h1>My Site</h1></header>
  <nav><a href="/">Home</a> <a href="/about">About</a></nav>
  <main>
    <article><h2>Post title</h2><p>Content...</p></article>
    <aside>Related links</aside>
  </main>
  <footer>&copy; 2026 My Site</footer>
</body>
```

**3. Table with merged cells**

```html
<table border="1">
  <caption>Timetable</caption>
  <tr><th colspan="2">Monday</th></tr>
  <tr><td rowspan="2">Morning</td><td>HTML</td></tr>
  <tr><td>CSS</td></tr>
</table>
```

**4. Navigation menu using `<ul>` and `<a>`**

```html
<nav>
  <ul>
    <li><a href="index.html">Home</a></li>
    <li><a href="about.html">About</a></li>
    <li><a href="contact.html">Contact</a></li>
  </ul>
</nav>
```

**5. Embed a YouTube video and a Google Map**

Use the *Share, then Embed* option on each site, which gives an iframe:

```html
<iframe width="560" height="315" src="https://www.youtube.com/embed/VIDEO_ID"
        title="Video" allowfullscreen loading="lazy"></iframe>
<iframe src="https://www.google.com/maps/embed?pb=..." width="600" height="450"
        title="Map" loading="lazy"></iframe>
```

**6. Clickable image and image map**

```html
<a href="page.html"><img src="banner.jpg" alt="Banner"></a>

<img src="world.jpg" alt="World map" usemap="#worldmap">
<map name="worldmap">
  <area shape="rect" coords="0,0,100,100" href="india.html" alt="India">
  <area shape="circle" coords="200,150,50" href="usa.html" alt="USA">
</map>
```

**7. "Jump to top" link and in-page table of contents**

```html
<body id="top">
  <ul>
    <li><a href="#intro">Intro</a></li>
    <li><a href="#details">Details</a></li>
  </ul>
  <h2 id="intro">Intro</h2> ...
  <h2 id="details">Details</h2> ...
  <a href="#top">Back to top</a>
</body>
```

**8. `mailto:` and `tel:` links**

```html
<a href="mailto:hello@example.com">Email us</a>
<a href="tel:+911234567890">Call us</a>
```

**9. Download link**

```html
<a href="files/resume.pdf" download>Download Resume</a>
```

**10. Find and fix the mistakes in this broken snippet**

```html
<html>
<head><title>Test</head>
<body>
  <h1>Welcome
  <p>This is <b>bold <i>text</b></i></p>
  <img src="a.jpg">
  <a href=page.html>Link
</body>
```

Mistakes and fixes:
- Missing `<!DOCTYPE html>`, `lang` and `charset`.
- `<title>` is not closed (`</title>`).
- `<h1>` is not closed.
- Wrong nesting: `<b><i>text</i></b>` (close in reverse order).
- `<img>` is missing the `alt` attribute.
- `<a>` is not closed, and the `href` value should be quoted.

---

# Quick Preparation Tips

- **Know the "why", not only the "what".** Be ready to explain why semantic tags, alt text or labels matter.
- **Practice writing code by hand.** Forms, tables and layouts are the most common tasks.
- **Master the web basics.** "What happens when you type a URL?" is one of the most common fresher questions.
- **Mention accessibility and SEO** in answers. It shows modern thinking.
- **Be careful with trick questions**, like `target` in `<link>`, `<!DOCTYPE>` being a tag, and `<b>` vs `<strong>`.

*Good luck with your interview!*
