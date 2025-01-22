Currently, the easiest way to integrate the beacon into Hyperfy is as such:

- Add a new model to your Hyperfy world to attach a script to.
- Create the script
- Paste the following into the script, adjusting variables as needed:

```js
await fetch('https://relay.zesty.xyz/beacon', {
  method: 'PUT',
  body: JSON.stringify({
    url: <YOUR_SITE_URL>,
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
})
```