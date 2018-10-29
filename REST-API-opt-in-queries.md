Frontity WP plugin adds the next queries to the REST API:

### Html Purifier
- **htmlPurifier=true** 

    Activates the Html Purifier. **Not implemented yet.**

- **purgeHtmlPurifierCache=true**

    Purges the internal cache of the Html Purifier. **Not implemented yet.**

- **disableHtmlPurifierCache=true**

    Disables the internal cache of the Html Purifier. **Not implemented yet.**

- **htmlPurifierAllowedAttributes=tag:attr1,tag:attr2...**

    Don't remove these attributes from the content html. Use first the tag followed by a colon and the atribute: `tag:attribute`. For example, `div:data-title` or `iframe:frameborder`. **Not implemented yet.**

### Content Media

- **contentMedia=true**
  - Extract ids from the content images and add `data-attachment-id` and `data-attachment-id-source` to the html.
  - Add a `content_media` array with those ids.
  - Add a new endpoint to `/wp/v2/media` in `_links` to retrieve all those images when using `_embed=true`.

    **Not implemented yet.**

- **disableContentMediaWpQuery=true**

    Disable the last resort when looking for image ids, which is using a `WP Query`. **Not implemented yet.**

- **purgeContentMediaTransients=true**

    Purge the WP transients created each time a `WP Query` is made to look for an image id. **Not implemented yet.**

- **disableContentMediaTransients=true**

    Disable the use of WP transients each time a `WP Query` is made to look for an image id. **Not implemented yet.**

### Filter Fields

- **fields=field1,field2...**

    If present, the API only includes those fields in the response. Similar to the field `fields` of the [WP.com REST API](https://developer.wordpress.com/docs/api/1.1/get/sites/%24site/posts/%24post_ID/) or the plugin [REST API – Filter Fields](https://wordpress.org/plugins/rest-api-filter-fields/).

- **excludeFields=field1,field2...**

    If present, the API excludes those fields from the response.
    
 