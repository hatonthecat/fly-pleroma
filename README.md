# fly-pleroma
Pleroma image for running on Fly.io

Read how to use it here. https://sal.dev/fediverse/running-pleroma-on-fly-io/

Built using instructions from [Installing on Linux using OTP releases](https://docs-develop.pleroma.social/backend/installation/otp_en/).

<img width="1182" height="243" alt="image" src="https://github.com/user-attachments/assets/937bd6c9-33e1-41c7-b1fa-5488e0a97764" />

https://codeables.dev/article/how-do-i-create-a-fly-io-managed-postgres-database-and-attach-it-to This was used to create a postgres for dev purposes- 1 node, 256MB RAM.

<img width="1235" height="250" alt="attached postgres to mack" src="https://github.com/user-attachments/assets/f8ea9def-bf73-4930-9db6-2e4dc4a7f52e" />

added storage (in addition to postgres db that I named mcpostgres) :
<img width="1236" height="244" alt="image" src="https://github.com/user-attachments/assets/6ae70d32-7237-444b-b794-871026858eba" />

Setting up the config file is trickier than it appears- one can keep a copy on the server of the config file, as an option appeared but I need to refer to this documentation: 
<img width="1437" height="585" alt="image" src="https://github.com/user-attachments/assets/d8e3bd02-cc58-4392-b3b9-59d4acb6c6ba" />

Also, using vim to view the file in CMD did not work very well- it appeared to open a blank file with poor navigation. "i" did not help. 

According to this tutorial, to save a copy, run: fly config save -a <your-db-app-name> https://docs.fly.io/unmanaged-postgres

By that it would be "fly config save -a mcpostgres" but sometimes app name, username, hostname, and dbname gets mixed up. 
