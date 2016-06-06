This document describes the technical shape of the project.

## User types

### Administrator

This user-type can manage a cluster. Additionally to the actions, that an owner is capable of it has the ability to create users and websites.

### Owner

This user-type can manage a single site. It is capable of creating users' that are able to edit the site's pages and objects.

### User

This is the lowest user role. It is capable of editing sites and pages of the sites assigned to it.

## API

The API is a REST interface to the platform to interact with it programmatically. All routes can return a `401` status code, in case that a requesting user isn't authenticated. There exist two APIs. One for administration and one for page editing. They are described in different documents.

 * [Administration API](Administration API)
 * [Editing API](Editing API)
