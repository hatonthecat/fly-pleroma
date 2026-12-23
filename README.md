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

<img width="1573" height="699" alt="DB migration" src="https://github.com/user-attachments/assets/c9794594-d71e-4dda-b9b8-fc490545519f" />

<img width="868" height="498" alt="flydep2" src="https://github.com/user-attachments/assets/9b4270cd-727c-43af-a858-dae25dcb2ac7" />

<img width="587" height="125" alt="lease" src="https://github.com/user-attachments/assets/0fc78dc0-98e4-439d-8bbd-ef515f1f9fcb" />


<img width="478" height="37" alt="image" src="https://github.com/user-attachments/assets/dbfdbe15-f552-4127-84b0-ed104b479a06" />

By default, the postgres DB (and probably the Pleroma server too, which includes that on two volumes) probably doesn't display the port 5432 open, which is why the error message appeared above. The specific instruction that appears to reference that is from the Codeables link.

"Frequently Asked Questions
Do I have to expose my Postgres database publicly?
Short Answer: No. You should run it entirely on the private Fly network.

Details: When you create and attach a Fly Postgres cluster, your app uses a private address on Fly’s WireGuard-backed network. You don’t need to assign a public IP or open port 5432 to the world. If you do add a public IP (for external tools, BI, etc.), lock it down with proper auth and firewall rules; the safe default is “private only.”" https://codeables.dev/article/how-do-i-create-a-fly-io-managed-postgres-database-and-attach-it-to

Also, the fly.toml created two default mount names for the source, which could be a conflicting issue:

"[[mounts]]
  source = 'pg_data'
  destination = '/data'

[mounts]
  source = "pleroma_storage"
  destination = "/mount""

  It's unclear which app changed the name, but they'd need to match since it may try to create a new volume or display an error when it sees two to point to.

  12-22-2026- 4:38pm
  ---

  I got a little further- in linux/Ubuntu I was able to load the editor and add "ssl: false and socket_options: [:inet6]" under Pleroma.Repo, although saving the document may have rendered an error. 

  Also, when it asks whether to add a listening port, it seems you have to add 0.0.0.0:5432 & 0.0.0.0:5433, not just 0.0.0.0, as I got an error saying it wasn't able to reach it without adding that. 

  I doubt some of these errors are due to Firecracker, but I tend to prefer verbose mode when debugging and writing tutorials. There are just too many variables, that adding the wrong port to the wrong place is not a trivial error- they are very important details that have little explanation on how to add.

  https://trigger.dev/blog/deterministic-firecracker-vms

  https://fly.io/learn/firecracker-vm/

  https://en.wikipedia.org/wiki/Verbose_mode

  I was trained as a (biological) scientist- where knowing what works and what doesn't - relies on the scientific method. If a tutorial can't be reproduced, isn't computer science- although I realize that isn't the goal of most product development or delivery.

Not a criticism of the largely helpful tutorial, but there is largely unmet computer educational resource that could be developed if it could explicitly describe nearly every possible location an instruction refers to- which directory, which variables, whenever something is being typed, so that it's not referring to obsolete database names or addresses.

My approach to software development is pretty straightforward: the cosmic world has left, in its perennial wills - plenty of mysteries, such that optimizing systems for X or Y should not require de-prioritizing artificial demystification. In othr words, one can spend a lifetime solving man-made systems and still have more mysteries better left unsolved, so why keep the systems meant to be understood obscure? When systems are first built- chips, their OSes and software, many unpredictable bugs exist. But over time some of these quirks can be diagnosed, leading to more predictable systems. By continuously migrating to new hardware and software, that demystification process gets interrupted, and the process begins anew. A surprising amount of reproducibility and determinism may be preserved across architectures such as x86 and ARM, but I do not think that some of the VMs' bugs (if any) should be ignored when developing better software. Pleroma might be a relatively simple server compared to Mastodon, but even some users have described its learning curve as steep: https://news.ycombinator.com/item?id=37598253

What better way to create a Fediverse than to have a simple to learn tutorial?
