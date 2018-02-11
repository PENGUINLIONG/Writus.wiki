# API Docs

This page will introduce all the API usage and prerequisites for you to make your own site based on Writus.

## Prerequisites

The use of API must follow these rules:

* Using [unsafe](https://developer.mozilla.org/en-US/docs/Glossary/safe) HTTP methods, requests have to be authorized with credentials provided in header `Authorization`.
* For operations HTTP request bodies are involved, requests must be headed by `Content-Type` with a valid and recognizable MIME. Otherwise, the request will be rejected.

## API details

All the APIs for Writus v1 are located in `/api/v1`. Please prefix the API paths in your mind. The method `OPTION` is always available.

### Post API

Post API allows control over articles in the `published_dir`.

**`DELETE post{/path..}`**  
Remove the article (`content.md` in `path`).

**`GET posts`** -> `application/json`  
List the indexed posts from the beginning. The number of articles returned is restricted by `entries_per_request`.

**`GET posts?from={integer}`** -> `application/json`  
List the indexed posts starting with the `from`th one. The number of articles returned is restricted by `entries_per_request`.

**`GET posts{/path..}`** -> `text/markdown`  
Get the content of article (`content.md` in `path`) at the given path.

**`PUT posts{/path..}`** + **`text/markdown`**  
Update the content of article (`content.md` in `path`) at the given path. If the article doesn't exist, the path is constructed and the article `content.md` is created.

### Metadata API

Metadata API allows control over metadata of articles in the `published_dir`.

Metadata fields are the foundation of post indexing. Any change to article's `index_key` and/or the corresponding `index_key_type` will trigger a change in post index. Notice that JSON doesn't define the type for `datetime`, the indexer will try to parse a string into `datetime` if the `index_key_type` is set to `datetime`. However, if an article's metadata has a field `noIndex` set `true`, the article will be ignored.

**`DELETE metadata{/path..}`**  
Remove the metadata of article in `path`.

**`DELETE metadata{/path..}?keys[]={string}`**  
Remove specified fields of metadata of article in `path`.

**`GET metadata{/path..}`** -> `application/json`  
Get all the metadata of article in `path`.

**`GET metadata{/path..}?keys[]={string}`** -> `application/json`  
Get specified fields of metadata of article in `path`.

**`PATCH metadata{/path..}`** + **`application/json`**  
Add fields in the body json to the metadata of the article in `path`. If a field in body json already exists in metadata of an article, the new value will replace the original one.

**`PUT metadata{/path..}`** -> `application/json`  
Update the metadata of article in `path`. If the `metadata.json` doesn't exist in `path`, it will be created. But if the `path` doesn't exist, the request will fail.

### Comment API

Comment API allows control over comments of articles in the `published_dir`.

**`DELETE comments{/path..}`**  
Remove all the comments of article in `path`.

**`DELETE comments{/path..}?index={integer}`**  
Remove a certain comment of article in `path`.

**`DELETE comments{/path..}?from={integer}`**  
Remove the comment at `from` and all the comments after it.

**`DELETE comments{/path..}?to={integer}`**  
Remove all the comments before `to` but not the one at `to`.

**`DELETE comments{/path..}?from={integer}&to={integer}`**  
Remove all the comments after `from` before `to`, including the one at `from` but not the one at `to`.

**`GET comments{/path..}`** -> `application/json`  
Get all the comments of article in `path`. The number of comments returned is restricted by `entries_per_request`.

**`GET comments{/path..}?from={integer}`** -> `application/json`  
Get the comment at `from` and the comments after it, of article in `path`. The number of comments returned is restricted by `entries_per_request`.

**`GET comments{/path..}?index={integer}`** -> `application/json`  
Get a certain comments of article in `path`.

**`POST comments{/path..}`** + **`application/json`**  
Post a new comment to the article in `path`.
