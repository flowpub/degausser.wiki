The function of Degausser is to provide a browser independent way to retrieve the text content of an HTML page, while bypassing several quirks of the browser APIs, and to normalize the content.

The target Degausser aims emulate is `node.innerText`, with several exceptions:
1. Degausser does not ignore non-visible text
2. Degausser will include alt-text for images