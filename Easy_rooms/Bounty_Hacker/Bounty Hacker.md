# Bounty Hacker Write-up

![Picture of the room](/Easy_rooms/Bounty_Hacker/Screenshots/00_Room.png)
> Link to the room: [Bounty Hacker](https://tryhackme.com/room/cowboyhacker)

Welcome to this new write-up. In this room, we need to hack a system and prove that we are the most elite hacker in the solar system! This is a really easy boot2root challenge, so I'd recommend you try it yourself. 

Let's get started

## Reconnaissance 

As always, you wanna start with a port scan to get familiar with the services running on the machine. To do that, I'd recommend using the following nmap scan

```bash
nmap -sV -sC TARGET
```

This will find common ports and tell you which ones are open, along side the version of the running service. The `-sC` flag will run nmap scripts from the nmap scripting engine (NSE). This will report additional context on the open ports

![Nmap Scan](/Easy_rooms/Bounty_Hacker/Screenshots/01_Nmap-scan.png)

As you can see, it reports that ftp allows anonymous login. FTP, standing for File transfer protocol can expose internal documents if not properly secured. Anonymous login is always a poor security practice. 

However we also see a Webserver, so I recommend checking that one out real quick as we could find more information there

![Webpage](/Easy_rooms/Bounty_Hacker/Screenshots/02_Web.png)

Nothing interesting for now except for names, now lets connect to the ftp client on port 21

![Ftp client login](/Easy_rooms/Bounty_Hacker/Screenshots/03_ftp-login.png)

I marked all the commands I entered so you can follow along. To quickly summarize, I logged in as anonymous, listed all available files on the service, and then transferred them over to my machine. On your machine, you can now see their contents with commands like `cat locks.txt` or `cat task.txt`

Let's check out the `task.txt` file first

```txt
1.) Protect Vicious.
2.) Plan for Red Eye pickup on the moon.

-lin
```

The `locks.txt` file contains passwords it looks like. 

```txt
rEddrAGON
[...]
```

We have a user and a list of passwords, so we could try brute forcing the SSH service on port 22. However, we aren't too sure on the user part, so I created a wordlist with all known names I found throughout the reconnaissance phase. Create a `users.txt` with `nano` or `vim`

```txt
lin
ed
spike
jet
faye
root
```
> Most of the users were found on the website hosted on port 80

## Exploitation

We want to brute force the SSH login with our found `locks.txt` wordlist and created `users.txt` wordlist. For that, Hydra is our best option. It's a tool made for brute forcing the most common services, SSH included. 

We will be using the following command

```bash
hydra -L users.txt -P locks.txt TARGET ssh
```

The `-L` flag takes a wordlist with users as a value, whilst the `-P` flag takes a wordlist with passwords as a value. You can use these flags in lowercase if you only have one user or one password. After we provided our `users.txt` wordlist and `locks.txt`, we will name our `TARGET` which would be the IP address of the target machine. In the end, we specify which service we are targeting, that being `ssh`

![Successful brute force](/Easy_rooms/Bounty_Hacker/Screenshots/04_ssh-brute.png)

Now we just need to connect to the target machine over ssh with the found credentials

```bash
ssh lin@TARGET

# After that, enter yes and then paste in the password
```
## Initial access

Once we are connected to the machine, we can grab the first flag

![User flag](/Easy_rooms/Bounty_Hacker/Screenshots/05_User-flag.png)

## Privilege Escalation

The first thing you always want to check when you try to escalate your privileges is to check your current privileges. Perhaps, you may already have certain root privileges as the user you are logged in with

To do that, enter `sudo -l` and enter the password for the user again

![Sudo perms](/Easy_rooms/Bounty_Hacker/Screenshots/06_sudo-perms.png)

We are privileged to run `tar` as sudo/root. Now you may wonder how we can use that to escalate our privileges? That's a good question, but luckily smart folks already found that out and provide every privilege escalation opportunity with built in Linux services or binaries.

The website I am talking about is: [GTFOBins](https://gtfobins.org/)

All we need to do is search for the `tar` command and see how we can exploit it. The following command will spawn a shell as root on the target machine

```bash
sudo tar cf /dev/null /dev/null --checkpoint=1 --checkpoint-action=exec=/bin/sh
```

![Sudo perms](/Easy_rooms/Bounty_Hacker/Screenshots/07_root.png)

## Conclusion

A very easy beginner friendly Boot2Root challenge that I would definitely recommend. It's quick and easy, and you actually fell like a real bounty hacker. To summarize what we did to breach the system: An open ftp service was found listening on port 21 and accepting anonymous logins. From there, files with a username and one with passwords were found, making brute force possible. Once connected to the target machine, we exploited a binary that could be run with sudo to achieve root on the machine 

Thanks for reading to the end and happy holidays! :D

