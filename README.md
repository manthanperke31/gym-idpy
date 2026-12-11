# ID reader Python example: gym check-in

Here is a ID reader Python project in Python that handles this case. Lets members check in at the turnstile with their face.

Member looks at the camera, turnstile gets a result in about a second.

I used the FaceOnLive SDK for the biometric part. Its docs cover the engine settings.

## How to run it

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the document service on port 8082.
3. Run `python app.py` and open http://127.0.0.1:8000. Test with documents you're allowed to use.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Things to know

The result is the raw engine JSON, so read `errorCode` and not the HTTP status.

Not production code. Review the thresholds before you ship anything.
