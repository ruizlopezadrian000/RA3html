# HTML Structure EN

## Basic Structure

The essential principle of HTML is the use of tags. They work as follows:

- `<xxx>` This is the opening tag.
- `</xxx>` This is the closing tag.

Everything between these two tags will be affected by them. For example, the entire HTML document must be placed between the `<HTML>` and `</HTML>` tags.

An HTML document is divided into two main sections:

- The **head**, contained between the `<HEAD>` and `</HEAD>` tags.
- The **body**, contained between the `<BODY>` and `</BODY>` tags.

The head contains information about the document that is not displayed on the main browser screen when viewing the HTML document. The main information found in the head is the title of the document, contained between the `<TITLE>` and `</TITLE>` tags.

The body contains everything we want to display on the page, such as text, images, etc.

Therefore, the structure looks like this:

```html
<HTML>
    <HEAD>
        <TITLE>Page Title</TITLE>
    </HEAD>
    <BODY>
        Here go the tags that display the webpage.
    </BODY>
</HTML>
```

## Links

The most important feature of HTML documents is links. Through HTML links, we can connect one webpage to another. By linking HTML documents together, we can create what we know as the Internet.

Links generally have the following structure:

```html
<a href="link_destination">link_text</a>
```

However, there are different types of links:

- **Email address links**

We can also add links to email addresses:

```html
<a href="mailto:email_address">Link text</a>
```

- **File download links**

Another use of HTML links is to allow users to download files. In this case, the destination specified by the `href` attribute must be the file we want to download. It is usually a good idea to compress the file before downloading it.

```html
<a href="file.zip">Download the file</a>
```

It is important to know that the browser will always try to open the file linked in the `href` attribute so that it can display it. If it cannot find a program to open the file, it will show a pop-up menu offering the option to save the file.

- **Image links**

So far, we have only seen HTML links containing text. However, we can also use images as link content.

```html
<a href="http://www.victor.com"><img src="victor.jpg" alt="Victor's photo"/></a>
```

This way, the entire image becomes a clickable link.

## Images

The structure of the tag used to insert images is:

```html
<img src="image.jpg">
```

To add an image to a webpage, we use the `<img>` element. It is an empty element (meaning it cannot contain other content or have a closing tag) that requires two attributes to be useful: `src` and `alt`.

The `src` attribute contains a URL pointing to the image you want to insert into the page. Just like the `href` attribute in `<a>` elements, the `src` attribute can be either a relative URL or an absolute URL.

Without a `src` attribute, an `img` element has no image to load.

## Backgrounds and Colours

The background can be changed in two ways:

- Using a colour.
- Using an image.

**Backgrounds with colour**

This is done by adding `BGCOLOR` to the `<body>` tag (at the beginning of the document), as follows:

```html
<body bgcolor="#XXYYZZ">
```

**Backgrounds with an image**

A webpage background can also be an image, either in JPG or GIF format. The image will be repeated across the entire page. The structure would be:

```html
<body background="image.gif/jpg">
```

## Lists

![](img/listas.jpeg)

We will often want to present information in the form of lists. We can choose between three different types:

- Unordered lists (not numbered).
- Ordered lists (numbered).
- Definition lists.

Unordered lists are used to present items that do not have a specific order and therefore do not need to be preceded by a number. Their structure is as follows:

**`<UL>`**

```html
<UL>
    <LI>One item
    <LI>Another item
    <LI>One more item
    <LI>Etc.
</UL>
```

In other words, the entire list is placed between the `<UL>` and `</UL>` tags, and each item begins with the `<LI>` tag.

It is also possible to nest one list inside another. For example:

```html
<UL>
    <LI>Mammals
    <LI>Fish
    <UL>
        <LI>Sardine
        <LI>Cod
    </UL>
    <LI>Birds
</UL>
```

Ordered lists are used to present items in a specific order. Their structure is similar to the previous one. The difference is that a consecutive number will automatically appear next to each item.

```html
<OL>
    <LI>First item
    <LI>Second item
    <LI>Third item
    <LI>Etc.
</OL>
```

The third type is definition lists. They are used to create glossaries. The entire list must be placed between the `<DL>` and `</DL>` tags.

The difference is that each entry in the list has two parts:

```html
<DL>
    <DT>Something to define
        <DD>The definition of this item
    <DT>Another thing to define
        <DD>The definition of this other item
</DL>
```

## Bibliographical References

[1: https://www.uv.es/jbosch/PDF/Curso%20de%20HTML.pdf](https://www.uv.es/jbosch/PDF/Curso%20de%20HTML.pdf)

[2: https://www.manualweb.net/html/enlaces-html/](https://www.manualweb.net/html/enlaces-html/)

## :material-tag-multiple: Most common HTML tags

| Tag | Purpose | Example |
|---|---|---|
| `<h1>` | Defines a main heading. | `<h1>My page</h1>` |
| `<p>` | Creates a paragraph. | `<p>Hello world</p>` |
| `<a>` | Adds a link. | `<a href="page.html">Go</a>` |
| `<img>` | Inserts an image. | `<img src="photo.jpg" alt="Photo">` |
| `<ul>` | Creates an unordered list. | `<ul><li>Item</li></ul>` |

!!! warning "Remember"
    Close the tags that require a closing tag and use the `alt` attribute in images to describe their content.
