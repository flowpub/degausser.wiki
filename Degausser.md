The function of Degausser is to provide a browser independent way to retrieve the text content of an HTML page, bypass several quirks of the browser APIs, to normalize the content, and to provide this in both Javascript and GO.

The target Degausser aims emulate is `node.innerText`, with several exceptions:
1. Degausser does not ignore non-visible text
2. Degausser will include alt-text for images

As well, the JS implementation also provides a mapping, which can be used to map text ranges from a Degaussed string back into DOM Ranges.