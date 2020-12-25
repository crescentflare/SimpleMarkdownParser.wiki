# Simple Markdown Parser wiki

This wiki contains more detailed information and lists important things to know when implementing or updating the library.

---

## Migration guides

### Version 0.7.0

In this version the parser has been rewritten from the ground up using more modern parsing techniques. This results in a couple of changes, like types markdown tags and different behavior while parsing text. After upgrading, make changes to your implementation according to the points below.

#### Markdown tag types

Read this if you're using a custom attributed string or span generator, or if you're subclassing the default generator. Also read this when using a more low-level approach by using the parser directly. Before version 0.7.0 there were tag types like _normal_ (for text blocks) and _paragraph_ (for lines in between). Normal has been removed and paragraph has been given a better meaning. In short, these are the type changes:

* **Normal** becomes **paragraph**
* **Paragraph** becomes **section spacer**
* **Ordered list** becomes **ordered list item**
* **Unordered list** becomes **unordered list item**

In addition to that, there are new tag types such as _list_ (to capture entire list blocks) as well as _line_ for individual lines. The paragraph, header and list types also have a convenience method to recognize them as section tags.

#### Attributed string and span generators

A new method was added to make it more easy to configure the amount of spacing between markdown sections (such as spacing between headers and paragraphs). This method provides the previous and next section tag as well as their weight. Use a different sized font or some other method to control the height of this spacer.

#### Parsing behavior changes

The old parser was handling the text separately for each line. The new parser handles it per section (header, paragraph and list) instead. This gives more flexibility in handling markdown tags over multiple lines and other things. In short, these are the changes:

* It's possible to use text styles across several lines per section
* Allow multiple lines for a single list item (keep the same text alignment on the next line, next to the list token)

#### Clickable link improvements for iOS

The class extension for the tap gesture recognizer has been replaced by a custom link tap recognizer class. This new class provides the following improvements:

* Works better when text has a different alignment
* Increases the touch area for links
* Allow for link highlighting, customize this color with the custom NSHighlightColorAttributeName attribute

#### HTML changes

Read this if you're using the parser to convert to HTML instead of using spans or attributes. The output was slightly improved to allow better spacing between markdown sections as well as supporting the HTML **del** tag for strike through text.

#### Internal changes

Read this if you use or plan to use a more low-level approach to markdown parsing. In the old parser there was a single parser class looking for markdown tags and a converter to re-arrange these tags, process the text and apply the attributes or spans. The new parser does things in the following order:

* Start by finding markdown symbols in the text (such as \# and \*)
* Based on these symbols, mark pieces of text with markdown tags
* Send the original text together with the markdown tags to the text processor (which filters out the tag symbols and rearranges text styles to remove overlaps)
* Use the processed text and markdown tags and apply spans or attributes