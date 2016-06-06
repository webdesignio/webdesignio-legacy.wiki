This document describes the internals of a deployment process using the API. For a description of the work flow see [development tools](development-tools).

The deployment process consists of 2 steps. The first step replaces the current website version in the database with the new one. The second step **rebuilds all the pages and objects**. **Be aware of this** since this takes significant time for websites with a huge amount of pages and/or objects. Then the [deployment driver](Deployment-drivers) for the website is called to redeploy it.

The editing service will immediately pickup the new website version.

> System designer's note: We should consider adding a maintenance mode of the website (to be turned on by the website developer) to avoid confusion for the user.


