# IP addresses and ports

The application is running. The browser still says it cannot connect. Almost every time, I asked for the wrong address or the wrong port. This note is the checklist I use before I change any code.

## An address is a door on one network card

A machine can have several addresses. `ip addr show` lists one block per interface:

```text
2: enp0s3
    inet 10.0.2.15/24
3: wlp0s2
    inet 10.0.2.16/24
1: lo
    inet 127.0.0.1/8
```

`enp0s3` might be the Ethernet card. `wlp0s2` might be Wi-Fi. `lo` is loopback: the machine itself. Each `inet` line is an address I could, in theory, host a service on.

`10.0.2.15` is reachable by other machines only if they have a route to that network. `127.0.0.1` is reachable only from this same machine. I can ping `127.0.0.1` on the server and prove nothing about the outside world.

`localhost` is a name. On almost every machine `/etc/hosts` contains:

```text
127.0.0.1    localhost
```

So `localhost` and `127.0.0.1` are the same place: this machine, from this machine’s point of view. They are not the VM’s LAN address, and from my laptop they mean the laptop.

## A port lets many programs share one address

One address, many services. The port is the number that separates them.

| Service | Port I expect |
| --- | --- |
| HTTP | 80 |
| HTTPS | 443 |
| SSH | 22 |
| MySQL | 3306 |
| MongoDB | 27017, once I look it up in `mongod.conf` |
| Flask’s development server | 5000 |
| Gunicorn in the lab | 8000 |
| Express in the lab | 3000 |
| Tomcat | 8080 |

A URL with no port uses 80 or 443. The moment the app listens on 8000, I have to write the port: `http://10.0.2.15:8000`.

## Where the application is willing to listen

This is the part that cost me the most time. In Flask, `app.run()` binds a default host and port. I can override both:

```python
app.run(port=8000, host="127.0.0.1")
app.run(port=8000, host="10.0.2.15")
app.run(port=8000, host="0.0.0.0")
```

What I mean by each host value:

| `host` | Who can connect |
| --- | --- |
| `127.0.0.1` | Only programs on this same machine. A browser on my laptop cannot. |
| `10.0.2.15` | Clients that can route to that one address, and only via that interface. |
| `0.0.0.0` | Every IPv4 address on this machine. This is what I want when another computer must connect. |

`0.0.0.0` is not an address I type in the browser. It means “listen on all of my addresses.” I still connect using a real one: `127.0.0.1` from the server itself, or `10.0.2.15` from another machine.

If the app listens on `127.0.0.1:8000`:

- `curl http://127.0.0.1:8000` on the server works.
- `curl http://10.0.2.15:8000` from another machine fails, even though the process is running and the firewall is open.

The fix is to listen on `0.0.0.0`, or on the LAN address, and restart the process.

## HTTP and HTTPS

`http://` is plain HTTP. `https://` is HTTP inside TLS. They are different ports, and a server listening for one will not answer the other.

If I open `https://10.0.2.15:8000` and the process is a development Flask server speaking plain HTTP, the browser fails in a way that looks like a network problem. I match the scheme to what the server actually speaks. These labs are HTTP until a lesson says otherwise.

## “Why can’t I connect?” in the order I check it

1. `systemctl status` or the terminal where the app was started. Is the process still running?
2. Read the log line that says `Listening` or `Running on`. Copy that host and port. Do not trust my memory.
3. On the server, `curl` that exact URL. If this fails, the app is not serving what I think. Other machines are not the problem yet.
4. If the listen address is `127.0.0.1` and I am connecting from somewhere else, change the app to `0.0.0.0` and restart.
5. From the client, `ping` the server’s IP. If ping fails, go to the routing note. The port does not matter yet.
6. From the client, `curl http://<server-ip>:<port>`. If ping works and curl hangs, I suspect a firewall or a VirtualBox mode that hides the guest.
7. If I used a name, check the DNS note. If I used `localhost` from my laptop, I was talking to the laptop.

## Port forwarding sits on top of this

On a NAT-only VM I still connect to `127.0.0.1` on the **host**, on the forwarded port. VirtualBox delivers it to the guest port. Inside the guest the app must be listening on an address NAT can reach, which means `0.0.0.0` or the guest’s NAT address, not only a host-only address on a different adapter.

When I draw it, I label three numbers so I stop mixing them up:

- the address the process binds
- the port the process binds
- the address and port I type on the client, which might be a forwarded pair
