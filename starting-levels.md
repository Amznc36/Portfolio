# Starting Levels (Week 1 placement check)

*Written December 2026 at the start of my year-long IT plan. This is my "before" picture, and I will compare it with where I am at the end of the year. It is a draft: edit anything that doesn't match how I see my own skills.*

## Summary

| Area | Starting level | Main gaps |
|---|---|---|
| Networking | Beginner, with some hands-on exposure | DNS vs DHCP, what /24 means, switch vs router, ports, what happens when a page loads |
| Linux | Beginner | Reading permission letters, chmod numbers, pipes, processes |
| Python | Rusty beginner | Loops over lists, writing small functions |
| Java | Some real experience | Not tested; no new study planned |
| Security | Good awareness, weak on cryptography | Hashing vs encryption |
| Hardware and IT support | Solid concepts | Troubleshooting method (not answered in the check) |
| Cloud and Docker | Not started | Everything |

## Networking: beginner, with some hands-on exposure

- **Solid:** a MAC address belongs to a device's hardware, and an IP address says where it sits on a network. TCP and UDP are both transport-layer protocols.
- **Shaky:** I described a browser sending a ping when a page loads. The real sequence is a DNS lookup, a TCP connection, a TLS handshake for https, an HTTP request, then the response. I mixed up DNS and DHCP, thought /24 meant the 24th device (it means 24 network bits, which gives 254 usable hosts), and blurred the difference between a switch and a router.
- **Hands-on so far:** Wireshark, and Windows Server demos in VMware.

## Linux: beginner

- **Solid:** basic navigation and file commands in WSL2 Ubuntu (`pwd`, `ls`, `cd`, `mkdir`, `touch`, `cp`, `mv`, `rm`). I know the three permissions: read, write, and execute.
- **Shaky:** splitting a permission string like `-rwxr-xr--` into owner, group, and others, chmod numbers, pipes, `grep`, `sudo`, and managing processes.
- **Lessons from Day 2:** paths trip me up (`~`, `..`, and the leading `/`), and `echo` needs `>` to write into a file.

## Python: rusty beginner

- I know what a function is, but I need to relearn how to loop over a list. I got the even-numbers loop question wrong.

## Java: some real experience

- I have built a load balancer and other applications in Java using IntelliJ. This wasn't tested in the placement check.

## Security: good awareness

- **Solid:** phishing and social engineering, why verifying senders matters, and what a firewall does.
- **Shaky:** hashing. I knew it isn't decryption but couldn't explain it. A hash is a one-way fingerprint of data.

## Hardware and IT support: solid concepts

- I can explain the CPU, RAM, storage, and virtual memory. I didn't answer the "internet isn't working" troubleshooting question, so I'll practise a repeatable method.

## Cloud and Docker: not started

- I was asked about Docker in a recent interview and wasn't familiar with it. Many companies use cloud and container tools, so these are now part of the plan.

## Tools I have already used

IntelliJ, Wireshark, Cellebrite, VMware, Command Prompt, and Python.

## Goals for this year

- Pass CCNA and Security+.
- Get comfortable with Linux, Python, and ethical hacking in legal practice labs.
- Understand cryptography.
- Learn Docker and cloud basics.
- Build a portfolio of real work.

## Retake

I will repeat the networking questions at the end of Phase 1 (Month 3) to see how far I have come.
