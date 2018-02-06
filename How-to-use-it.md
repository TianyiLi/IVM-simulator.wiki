# Build

```bash
npm install # or yarn
```

# Install

```bash
npm install -g  https://github.com/TianyiLi/IVM-simulator.git
```

# Run stomp broker and live-server

```bash
# Path required an absolute path to your UI folder.
node index.js --dist [path]
# or install to global
sample-server
```

> about [live-server](https://github.com/tapio/live-server)

> about [stomp-broker-js](https://github.com/4ib3r/StompBrokerJS)

***

## ---------Important----------

If you serve your app with live-server, make sure your child folders does not include the name as below. Because it already mounted.

demo-simulator, media, prod_img, demo, app

And here is what they do

# URL Service

|url|description|
|:---|:---:|
|/demo-simulator|Simulator console where can allow you to simulate the vending machine action|
|/media/{full, standard}|media place|
|/prod_img|Product image storing place|
|/app/rest/stock.cgi|stock list|
|/app/rest/media.cgi|media list|
|/app/rest/channel.cgi|channel list|
|/app/rest/sys.cgi|System error would display at here|
|/demo|show the whole page which you serve on /|


# Run smc-service

```bash
node smc.js
# or install to global
smc-service
```

It will start a server on port 8080. You can access some relative message on `:8080/stat` or `:8080/sess`

For `:8080/stat` you can see something as below

```json
{
    "sys": "INIT",
    "sess": "SESSION",
    "order": "MENU",
    "payment": "PREPARE",
    "dispense": "none",
    "auth": "none",
    "invoice": "none",
    "reader": "none"
}
```

And `:8080/sess`, it will show the current session data such as payment, session, dispense, and invoice data.

smc.js also has terminal function

So you can do as below

```
sess/hint {"test":"test"}
```
and it would response

```
[ 'sess/hint', '{"test":"test"}' ]
{"e":"sess/hint","arg":{"test":"test"}}
Got message
{ e: 'sess/hint', arg: { test: 'test' } }
reading
sess/hint sess/before_hint
arg {"test":"test"}
sess/hint sess/after_hint
arg {"test":"test"}
```

Then, you can also type `sess` or `state` to check smc status, both of them is equivalent to `:8080/sess` and `:8080/stat`

After all, if you want to exit this service, type `.exit` then it would close by itself.