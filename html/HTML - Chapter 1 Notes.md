# HTML - Chapter 1 Notes

## 01. Shooting Star (What Is HTML?)

**Concepts:** HTML (HyperText Markup Language) creates the structure of a web page, CSS styles it, and JavaScript makes it interactive. Files use the `.html` extension.

**Code (`star.html`):**

HTML

````html
<h2>25 december 2026</h2>
<p>love!!</p>
```[cite: 1]

## 02. Elemental (Elements & Indentation)
**Concepts:** Elements have an opening tag, content, and a closing tag. The `<body>` element holds all visible content (only one per file). Use two spaces for indentation[cite: 5].

**Code (`elemental.html`):**
```html
<body>
  <p>🔥 Fire</p>
  <p>💧 Water</p>
  <p>🌏 Earth</p>
  <p>🌪️ Air</p>
</body>
```[cite: 5]

## 03. Newspaper (Headings & Line Break)
**Concepts:** Six heading levels (`<h1>` to `<h6>`; use only one `<h1>` per file)[cite: 7]. The `<br>` tag is a self-closing tag that adds a line break[cite: 8].

**Code (`newspaper.html`):**
```html
<body>
  <h1>Developer Made Wife Executor of Will</h1>
  <h3>May 9 2006</h3>
  <p>Hayley Kissel, the estranged wife of a Connecticut real estate developer found stabbed to death in his Greenwich home on April 3, has been named executor to what appears to be his last will and testament, lawyers in the case said yesterday.</p>
  <p>The police have been treating the death of the man, Andrew M. Kissel, as a homicide, and they have had endless leads to pursue:<br> Mr. Kissel, who once bought pricey cars, boats and homes with abandon, was to plead guilty to fraud charges in federal court the week that he died and again in state court later this month.</p>
</body>
````

## 04. Corporate Talk (Text Formatting)

**Concepts:** Formatting tags: `<b>` (bold), `<i>` (italic), `<u>` (underline), and `<s>` (strikethrough). (`<strong>` conveys importance as well as bolding.)

**Code (`corporate.html`):**

HTML

```html
<body>
  <p>
    <b>Cutting Down, Ramping Up:</b> We have a robust strategy for <s>low-hanging fruits</s> mission-critical objectives that move the needle <i>at all costs</i>. It's time to double down on <b>revenue growth</b> while <u>cutting costs</u>. This is a win-win initiative, a win for us and our amazing shareholders!
  </p>
  <p>
    P.S. After several strong sales months, we are printing <b>Employee Appreciation Tees</b>! Will go on sale Monday.
  </p>
</body>
```

## 05. Sous-Chef (Lists)

**Concepts:** Unordered/bulleted lists (`<ul>`), ordered/numbered lists (`<ol>`), and list items (`<li>`).

**Code (`chef.html`):**

HTML

````html
<body>
  <h1> Brownie recipe </h1>
  <p>Ingredients</p>
  <ul>
    <li>Butter</li>
    <li>Sugar</li>
    <li>Eggs</li>
    <li>Vanilla Extracts</li>
    <li>Cocoa powder</li>
    <li>All purpose flour</li>
    <li>Baking powder</li>
    <li>Choco chipis</li>
  </ul>
  <p>Instructions</p>
  <ol>
    <li>Prep</li>
    <li>Mix fat & sugar</li>
    <li>Add eggs & vanilla</li>
    <li>Fold dry ingredients</li>
    <li>Bake</li>
    <li>Cool & slice</li>
    <li>Serve and Enjoy</li>
  </ol>
</body>
```[cite: 11]

## 06. Lost Pet (Links & Images)
**Concepts:** Anchor tag (`<a>` with `href` attribute) for links, including `mailto:`, `tel:`, and `sms:`. Image tag (`<img>` with `src` attribute, self-closing)[cite: 13].

**Code (`pet.html`):**
```html
<body>
  <h1>MISSING</h1>
  <h3> saul goodman </h3>
  <p> Here he is: </p>
  <img src="https://i.pinimg.com/236x/ac/1b/7c/ac1b7ce2b15143927cc8cd001e715801.jpg">
  <p> he is like a brother to me. </p>
  <p>
    contact: <a href="tel:6969696969"> 6969696969 </a>. thanks!!!
  </p>
</body>
```[cite: 13]

## 07. Favorite Band (Chapter 1 Project)
**Concepts:** Combines elements, headings, paragraphs, text formatting, lists, links, and images[cite: 15].

**Code (`band.html`):**
```html
<body>
  <img src="https://radiohead.com/_nuxt/img/c1b.64ef633.jpg">
  <p> <b><i>Radiohead</i></b> are an English rock band formed in Abingdon, Oxfordshire, in 1985. The members are <b>Thom Yorke; brothers Jonny Greenwood and Colin Greenwood; Ed O'Brien; and Philip Selway</b>. They have worked with the producer Nigel Godrich and the cover artist Stanley Donwood since 1994. </p>
  <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTAqkM8ypEmX7i-pEL_WlNv4A6iURd987bsBWJ1P4s4Ig&s=10">
  <p><a href="https://www.radiohead.com">radiohead.com</a></p>
  <p>
    <i>The members are:</i>
    <ul>
      <li>Thom Yorke</li>
      <li>Jonny Greenwood</li>
      <li>Colin Greenwood</li>
      <li>Ed O'Brien</li>
      <li>Philip Selway</li>
    </ul>
    <p>
      <i>My top 5 favorite songs are:</i>
      <ol>
        <li><a href="https://www.youtube.com/watch?v=XFkzRNyygfk">Creep</a></li>
        <li><a href="https://www.youtube.com/watch?v=u5CVsCnxyXg">No Surprises</a></li>
        <li><a href="https://www.youtube.com/watch?v=ZVgHPSyEIqk">Let Down</a></li>
        <li><a href="https://www.youtube.com/watch?v=n5h0qHwNrHk">Fake Plastic Trees</a></li>
        <li><a href="https://www.youtube.com/watch?v=LUjGtyYEi90">Weird Fishes/Arpeggi</a></li>
      </ol>
    </p>
  </p>
</body>
````