Here we limit discussions to webpages

## What's a URL?

A full URL looks something like this:

`https://www.example.com/folder/page.html?search=example#section2`

* `https://` is the protocol. (e.g., http, https, etc.)
* `www.example.com` subdivides to:
    * `www`     : subdomain (optional, allow Letters (a-z), numbers (0-9), and hyphens (-))
    * `example` : second-level domain (SLD) (allow Letters (a-z), numbers (0-9), and hyphens (-)) `www.3m.com`, `www.xn--bcher-kva.de`
    * `.com`    : top-level domain (TLD) (e.g., .com, .org, .net, .uk, etc.; usually Letters (a-z), exceptions when it comes to internationalized domain names (IDNs) that are encoded in Punycode)
* `/folder/to/page.html` is the path.
* `?search=example` is the query string.
* `#section2` is the fragment.

## How does it behave when posting on Mastodon

While `www.example.com` and `example.com` doesn't get recognize as / get transformed into [hyperlinks](https://example.com), URLs with protocol* does get picked up and made clickable as links on the client side. Which gets displayed without protocol* and shows up as HTML object in JSON data.

Both full length URL and shortened URL display the source embeddings at client side, however, shortened URL doesn't get expanded in JSON.

Long URLs `https://www.example.com/long/folder/path/to/article` gets trimmed on the client side into `example.com/long/folder/path/t...` and appear as HTML using `invisible` class to hide away the parts not shown on the client side:
```
<p><a href=\"https://www.example.com/long/folder/path/to/article" target=\"_blank\" rel=\"nofollow noopener noreferrer\" translate=\"no\"><span class=\"invisible\">https://www.</span><span class=\"ellipsis\">example.com/long/folder/path/t</span><span class=\"invisible\">o/article</span></a></p>
```
