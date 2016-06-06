# `Users`

# `PageTemplates`

This collection is stored in MongoDB's GridFS. It has the following metadata.

 * `name` (e.g. `about`)
 * `website` (Id of the website, this page-template belongs to)

# `ObjectTemplates`

This collection is stored in MongoDB's GridFS. It has the following metadata.

 * `type` The object-type, this object-template belongs to
 * `name` (`edit` or `new`)
 * `website` (Id of the website, this page-template belongs to)

# `Components`

 * `name` The name of the component
 * `source` The javascript source of the component (exports `renderToString` function)

# `Pages`

 * `name` (same as the template)
 * `data` The object with the user data

# `Objects`

 * `type` (same as the template)
 * `data` The object with the user data (if this contains a field `slug`, this will be appended to the filename)
