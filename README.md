# TORMENT
### Reverse shells over Tor. Because IPv4 is so 2005.

---

Too broke to afford a $5 VPS? Tired of asking corporations for permission to use the internet you supposedly own?, Looking for a more unconventional way to run a reverse-shell? Well... 

**DO NOT FEAR. TORMENT IS HERE.** 

Proudly making the internet a little less safe, one rouge reverse shell connection at a time.

Why rent infrastructure when you can use what's already available? Why pay some hosting provider a monthly allowance just to borrow a corner of the internet? Static IPs, cloud servers, corporate networking services... all perfectly lovely things to spend money on if you enjoy that sort of financial self-harm. Meanwhile, an entire anonymity network has been sitting right under everyone's nose for years. 

The internet was supposed to be an open playground, not a subscription service with a customer support department. We're just here to remind everyone of that. And perhaps give a few IT departments something interesting to discuss at their next Monday morning meeting.

## What the hell is Torment?

Torment is a Python-based reverse shell tool built around HTTP and the Tor network. It takes the whole "I need $5 for a VPS to grab a reverse shell" problem and throws conventional public-facing infrastructure out the window, using a Tor hidden service instead.

The architecture combines a lightweight Python HTTP server, Bash-based client functionality, and Tor for communication. No expensive VPS, no static IP, no port-forwarding rituals. Just a little Python, a little Bash, and an unreasonable amount of patience.

## Features

- **No VPS. No Static IP. No Monthly Invoice:** Skip the rented infrastructure.
- **Tor Onion Services:** No conventional public-facing infrastructure required. Just Tor doing what Tor does best.
- **HTTP-Based Communication:** Lightweight Python server architecture. No unnecessary protocol gymnastics.
- **Bash-Native Client:** No Python runtime, compiled binaries, or heavyweight dependencies on the client. Just good old-fashioned Bash.
- **Pluggable Transports:** Support for Tor bridges, obfs4, Snowflake, and meek configurations.
- **Multiple Encoding Formats:** URL encoding, Base64, and Gzip + Base64. Because sometimes plain text just won't cut it.
- **Automated Setup:** Less time wrestling configuration files, more time ruining the weekend of the IT Department.
- **Minimal by Design:** Python on the server, Bash on the client. Two languages, minimal dependencies, absolutely no enterprise-grade nonsense.

# Running

Getting started is simple. Just run:

`python3 torment.py`

>Alternatively, you can add the path to your torrc file, provided tor is already running in the background.

after running simply wait for it to startup and copy the bash command it provides 

## How Does It Work?

The concept is pretty simple. Torment uses a Tor hidden services to establish a communication portal between a server and a client. Instead of relying on a conventional public facing IPv4 address, the server is reachable through a `.onion` address.

The client connects to the configured onion address through the Tor network and communicates with the server over HTTP. Commands and responses are exchanged through HTTP requests, with the server handling incoming communication and the client handling its local shell interaction.

Essentially, HTTP does the talking, Tor handles the networking, Python runs the server, and Bash handles the client-side functionality. No public IPv4 address required. Just another way to make the internet work for you.

## Well... Why Did You Build Torment?

Because the internet doesn't need another subscription service. I built Torment to demonstrate that you don't need a public static IP address or rented infrastructure to grab a reverse shell. Why should five dollars stand in the way between you and ruining an entire IT department's weekend for absolutely free.

On paper, renting a $5 VPS might seem convenient, but you're putting an awful lot of faith and trust in somebody else's hands. You never really know what's hiding behind that little monthly invoice. Logging policies, monitoring, data collection, arbitrary account termination, and a whole lot of corporate bullshit.

So why bother?

Why rent a little piece of somebody else's internet when there's an entire overlay network designed around anonymity sitting right there? Tor has been around for years. It's a battle-tested overlay network designed to operate in some of the most restrictive network environments on the planet. A Tor-based reverse shell makes perfect sense here. Sure, it's not exactly subtle, but it's remarkably difficult to block outright. Just ask the Russians.

## Disclaimer

Tor is a communication transport, not an invisibility cloak. It doesn't automatically make applications anonymous, secure, or resistant to compromise. Endpoint security, application-level protections, and operational security still matter. Bridges and pluggable transports aren't magic either; connectivity and reliability depend on network conditions and filtering policies. **Anonymity isn't security**, and confusing the two is a fantastic way to end up having a conversation with the police after doing something stupid with Torment.

Torment is released as a research and experimentation project intended for authorized security testing, controlled lab environments, and remote administration of systems you own or are explicitly permitted to access. It is provided as-is, without guarantees of reliability, availability, security, or fitness for any particular purpose. The author of torment assumes no responsibility for misuse, damage, data loss, service disruption, or consequences resulting from improper deployment or unauthorized use.

Anonymity isn't immunity, and putting Tor between two machines doesn't magically make unauthorized access acceptable. Don't use this software to access systems without permission, disrupt services, or compromise networks. If you do, don't be surprised when somebody else's incident response team becomes your problem. 

TLDR: **Don't be an idiot.**