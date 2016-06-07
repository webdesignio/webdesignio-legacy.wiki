# `Users`

# `Websites`

# `PageTemplates`

This collection is stored in MongoDB's GridFS. It has the following metadata.

 * `filename` (e.g. `pages/about`)
 * `website` (Id of the website, this page-template belongs to)

# `ObjectTemplates`

This collection is stored in MongoDB's GridFS. It has the following metadata.

 * `filename` (`objects/blog-posts/edit` or `objects/blog-posts/new`)
 * `website` (Id of the website, this page-template belongs to)

# `Components`

This collection is stored in MongoDB's GridFS. It has the following metadata.

 * `filename` The name of the component
 * `website`

# `Pages`

 * `name` (same as the template)
 * `data` The object with the user data

# `Objects`

 * `type` (same as the template)
 * `data` The object with the user data (if this contains a field `slug`, this will be appended to the filename)
