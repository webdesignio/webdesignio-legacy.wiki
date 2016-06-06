# webdesignio specification

This document describes the technical shape of the project.

## User types

### Administrator

This user-type can manage a cluster. Additionally to the actions, that an owner is capable of it has the ability to create users and websites.

### Owner

This user-type can manage a single site. It is capable of creating users' that are able to edit the site's pages and objects.

### User

This is the lowest user role. It is capable of editing sites and pages of the sites assigned to it.

## API

The API is a REST interface to the platform to interact with it programmatically. All routes can return a `401` status code, in case that a requesting user isn't authenticated.

### Resources

#### `GET /users`

This resource returns the users of the platform.

##### Query params

 * `type` - Filter for user type (`administrator`, `owner`, `user`)
 * `website` - Only show user for `website`

##### Status codes

 * `200`

#### `POST /users`

This endpoint creates a new user. If the requesting user is an owner, the resulting user is automatically assigned to its first website or the requested.

##### Query params

 * `website` - The website to assign the user to (If the requesting user is an administrator or the owner of the site).

##### Body

 * `name` - The display name of the user.
 * `isActive` - Bool that describes if the user is active and can login (`true` [default], `false`)
 * `type` - The type of the user (`administrator`, `owner`, `user` [default]).
 * `email` - The email address of the user (must be unique).

##### Status codes

 * `201` - The user was successfully created.
 * `403` - You're not authorized to create this user.

#### `PUT /users/:id`

Update a user. See `POST /users`.

#### `DELETE /users/:id`

Removes an user.

#### `GET /websites`

Receive websites.

#### `POST /websites`

Creates a new website. This can currently only be executed by administrators.

##### Body

 * `users` - Array of user ids that can edit the website.
 * `owner` - The user id of the owner.
 * `deployment`
   * `method` - The method describing the deployment process (`s3` [default])
   * `options` - Optional options for the driver.

See [drivers](deployment-drivers).

#### `PUT /websites/:id`

Updates an existing websites. See `POST /websites`.

#### `DELETE /websites/:id`

Removes a website.

#### `POST /websites/:id/deploy`

Deploy a new version of the website. See [deployment](Deployment).

##### Body

This is better described in an example. See the discussion about [pages](pages) and [components](components).

```js
{
  "pages": {
    "my-page": "<html>My html content</html>",
    ...
  },
  "objects": {
    "blog-posts": {
      "new": "<html>My html content</html>",
      "edit": "..."
    },
    ...
  },
  "components": {
    "MyComponent": "exports.render = () => {}\nexports.renderToString = () => {}",
    ...
  }
}
```