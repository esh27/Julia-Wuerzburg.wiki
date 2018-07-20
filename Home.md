# Welcome to an informal and unofficial Julia wiki!

## Official:
Get a Julia account and official information at:

https://www.rz.uni-wuerzburg.de/dienste/rzserver/high-performance-computing/

## Open Stack:
To check out a machine, compile code, and test performance, go to:

https://julia.rz.uni-wuerzburg.de

The log-in "Domain" is "julia."

1. Set up an ssh key pair with your local machine.
2. Launch an instance with this key pair selected.
3. Assign a floating IP to the instance (the top of "Actions").
4. Log in to the machine using `ssh -i <key_name> <username>@<instance_floating_ip>`.

## Storage:
To transfer files, use the domain julia-storage.uni-wuerzburg.de

(e.g. ssh username@julia-storage.uni-wuerzburg.de).

## Job submission:
To submit jobs via SLURM, use ssh username@julia.uni-wuerzburg.de