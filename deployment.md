# deployment

This document describes the internals of a deployment process using the API. For a description of the work flow see [development tools](development-tools).

The deployment process includes 3 steps. First the website is replaced with the new version (database). Then as the second step, all the pages and objects are rebuilt and **deployed to a new folder on s3**. **Be aware of this** since this takes significant time for websites with a huge amount of pages and/or objects. As the last step, the s3 driver moves all uploaded files to the production directory to switch-over the versions.

The editing service will immediately pickup the new website version.

> System designer's note: We should consider adding a maintenance mode of the website (to be turned on by the website developer) to avoid confusion for the user.


