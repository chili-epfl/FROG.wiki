## Q1: It works on my local computer, but not when someone connects to my computer using my public IP address
You need to specify the URL of ShareDB.

Create a file called `settings.json` in `./frog`, containing:
```json
{
  "public": {
    "sharedburl": "ws://YOURIP:3002"
  }
}

```
(replacing YOURIP with the public (external) IP of your computer, through which the other computer is accessing FROG, and start meteor with `meteor --settings settings.json`.

## Q2: I am trying to use Ngrok to expose a local version of FROG publicly
Because FROG needs to expose to ports, this is probably impossible. It needs one port (by default 3000) to serve the webpage, and one websocket connection, and one other port (by default 3002) to serve ShareDB. The latter port/IP can be configured (see [Q1](#q1-it-works-on-my-local-computer-but-not-when-someone-connects-to-my-computer-using-my-public-ip-address)).