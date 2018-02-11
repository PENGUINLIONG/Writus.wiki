# Templates

Writus use a simple but versatile template language for you to customize the appearance of your website.

## Syntax

Writus templates are written in HTML with two extra processing instructions: `<?frag?>` and `<?var?>`.

`<?frag?>` will insert (literally) the content of another template fragment file to the current one. For example, `<?frag F:/blog/templates/header fields.html?>` will insert the content of `F:/blog/templates/header fields.html`. The use of whitespaces in file path is allowed but not recommended, the feature might be discarded in the future.

`<?var?>` will introduce a variable at runtime. It can be a metadata field of an article, or extra data provided by a certain template user, like the `PostView`. Article metadata is used in prior to extra data.

## Template Details

Templates are searched in `template_dir` set in `Writus.toml`. Currently the names of templates are fixed.

During rendering, different Templates are provided with different sets of extra data. Here is a collection of the data provided by Writus v1.

There are two types of templates: *page template* and *fragment template*. Page templates are used to render the entire page; while fragment templates are used to render a part of the page.

### `post.html`

`post.html` is the page template used to render post pages.

|Key|Description|
|-|-|
|`link`|Absolute link to the article presented.|
|`id`|ID of the article presented.|
|`title`|Title of the article.|
|`content`|Content of the article.|

### `digest.html`

`digest.html` is the fragment template used to render post digests. It has the same set of values in `post.html`. However, the content only contains the first paragraph (first group of non-empty lines after the title).

### `index.html`

`index.html` is the page template used to render index pages.

|Key|Description|
|-|-|
|`digests`|Rendered digests. Number of digests used depends on `entries_per_request`.|
|`current`|The current page number.|
|`previous`|The page number of the previous page. If this is the first page, it will be empty.|
|`previous_link`|The link to the previous page. If this is the first page, it will be empty.|
|`next`|The page number of the next page. If this is the last page, it will be empty.|
|`next_link`|The link to the next page. If this is the last page, it will be empty.|

