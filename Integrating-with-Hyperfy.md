Currently, the easiest way to integrate the beacon into Hyperfy is as such:

- Add a new model to your Hyperfy world to attach a script to.
- Create the script
- Paste the following into the script, adjusting variables as needed:

```js
const relay = 'https://relay.zesty.xyz';
const url = <YOUR_SITE_URL>;
const sessionId = uuid();
let sendHeartbeats = false;
(async function() {
  try {
    await fetch(`${relay}/beacon`, {
      method: 'PUT',
      body: JSON.stringify({
        url,
        name: <YOUR_APP_NAME>,
        description: <YOUR_APP_DESCRIPTION>,
        active: true,
        image: <YOUR_APP_PREVIEW_IMAGE>,
        adult: false,
        tags: <comma,separated,keywords>,
      }),
      headers: {
        'Content-Type': 'application/json'
      }
    });
    sendHeartbeats = true;
  } catch {
    console.error("Failed to communicate with relay server!");
  }
})()

let time = 0;
app.on('update', delta => {
  if (!sendHeartbeats || world.isServer) return;

  time += delta;
  if (time > 4.5) {
    try {
      (async function() {
        await fetch(`${relay}/session`, {
          method: 'POST',
          body: JSON.stringify({
            session_id: sessionId,
            url,
            timestamp: Date.now(),
          }),
          headers: {
            'Content-Type': 'application/json'
          }
        });
      })();
      time = 0;
    } catch(e) {
      console.log(e);
      console.error("Failed to send heartbeat signal! Relay server is not reachable.")
    }
  }
})
```