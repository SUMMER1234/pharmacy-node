# Node liveness example: pickup identity check

Confirms who is collecting a prescription that needs ID. This is the Node liveness version, written in JavaScript.

Counter staff run one capture. A failed check sends the customer to a pharmacist.

The matching runs in the FaceOnLive SDK, so the images stay on your own device or server.

## Getting it running

1. Run `npm start`. There are no dependencies to install.
2. Keep the liveness service running on port 8093.
3. Send a POST to /check with a JSON body like `{"image": "<base64 jpeg>"}`. This one has no web page.

## Files

- `package.json`
- `server.js`

## Things to know

There is no auth on this endpoint. Put it behind something before you expose it.

Not production code. Review the thresholds before you ship anything.
