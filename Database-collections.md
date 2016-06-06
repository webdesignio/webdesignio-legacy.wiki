# `Users`

# `PageTemplates`

 * `name` (e.g. `about`)
 * `website` (Id of the website, this page-template belongs to)
 * `content` Them html content

# `ObjectTemplates`

 * `type` The object-type, this object-template belongs to
 * `name` (`edit` or `new`)
 * `website` (Id of the website, this page-template belongs to)
 * `content` Them html content

# `Pages`

 * `name` (same as the template)
 * `data` The object with the user data

# `Objects`

 * `type` (same as the template)
 * `data` The object with the user data (if this contains a field `slug`, this will be appended to the filename)
