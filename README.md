# Expose a Local .NET API with ngrok (Windows)

This guide exposes a local ASP.NET Core API through a temporary HTTPS URL. It is useful when a physical Android phone needs to call a development API running on the same Windows machine.

> This is for development and testing only. Do not expose a production API this way without proper security, rate limiting, monitoring, and a deliberate deployment setup.

## What you need

- Windows with PowerShell or Command Prompt
- .NET SDK and a local ASP.NET Core API
- An ngrok account
- ngrok installed on the machine
- Internet access for the computer and phone

The example below uses the EEMO API port from the development profile:

```text
http://0.0.0.0:5117
```

If your API uses another HTTP port, replace `5117` everywhere in this guide.

## 1. Install ngrok

Install ngrok using one of these options.

### Option A: winget

Open PowerShell and run:

```powershell
winget install ngrok.ngrok
```

Close and reopen the terminal, then verify the installation:

```powershell
ngrok version
```

### Option B: download manually

1. Download ngrok for Windows from [ngrok.com/download](https://ngrok.com/download).
2. Extract `ngrok.exe` to a permanent location, for example `C:\Tools\ngrok`.
3. Add that folder to the Windows `PATH`, or run `ngrok.exe` using its full path.

## 2. Connect your ngrok account

1. Sign in to the [ngrok dashboard](https://dashboard.ngrok.com/).
2. Copy your authtoken from the dashboard.
3. In a terminal, run the command below with your own token:

```powershell
ngrok config add-authtoken YOUR_NGROK_AUTHTOKEN
```

The token is saved locally by ngrok. Treat it like a password:

- Do not place it in source code, screenshots, chat messages, or Git commits.
- Revoke and replace it immediately if it is exposed.

## 3. Run the local API

Open a terminal in the API project and start the HTTP development profile:

```powershell
cd "C:\path\to\your\ApiProject"
dotnet run --launch-profile http
```

For the EEMO project used in this example:

```powershell
cd "C:\Users\ASUS VIVOBOOK\OneDrive\Documents\Repository\EEMOCantilanSDS\EEMOCantilanSDS.Api"
dotnet run --launch-profile http
```

Wait for output similar to:

```text
Now listening on: http://0.0.0.0:5117
Application started. Press Ctrl+C to shut down.
```

Keep this terminal open. The API must stay running while the phone uses it.

## 4. Verify the API locally

Before opening a tunnel, check that the API responds locally. For example:

```powershell
Invoke-WebRequest http://localhost:5117/swagger -UseBasicParsing
```

If Swagger is not enabled, use a known GET endpoint from your API instead. Fix any local API error first; ngrok only forwards traffic and cannot repair an API that is not running.

## 5. Start the ngrok tunnel

Open a **second** terminal and run:

```powershell
ngrok http 5117
```

You should see a line like this:

```text
Forwarding  https://example-name.ngrok-free.app -> http://localhost:5117
```

The public `https://...` address is the URL the physical phone can use. Copy the HTTPS address, not the local `http://localhost:5117` address.

You can inspect requests in ngrok's local web interface while the tunnel runs:

```text
http://127.0.0.1:4040
```

## 6. Configure the mobile app

Set the mobile application's development API base URL to the current public ngrok HTTPS URL:

```text
https://example-name.ngrok-free.app/
```

Important:

- Include the `https://` scheme.
- Keep the trailing slash if your HTTP client configuration expects one.
- Do not use `localhost`, `127.0.0.1`, or the PC's private IP for this ngrok workflow.
- Rebuild or restart the mobile app after changing its development base URL.
- Do not commit the temporary tunnel URL if it is only for local development.

For an Android phone connected by USB, ngrok is an alternative to `adb reverse`. You do **not** need `adb reverse tcp:5117 tcp:5117` when the app is calling the public ngrok URL.

## 7. Test from the phone

1. Keep both the API terminal and ngrok terminal running.
2. Open the mobile app.
3. Perform a safe test such as sign-in with a development account or opening a read-only screen.
4. Watch the API terminal and `http://127.0.0.1:4040` to confirm that the request reaches the machine.

## Daily startup checklist

Each new development session:

```powershell
# Terminal 1: start the API
cd "C:\Users\ASUS VIVOBOOK\OneDrive\Documents\Repository\EEMOCantilanSDS\EEMOCantilanSDS.Api"
dotnet run --launch-profile http
```

```powershell
# Terminal 2: expose its HTTP port
ngrok http 5117
```

Then copy the new HTTPS forwarding URL into the mobile development configuration and restart the app.

Free ngrok domains commonly change when the tunnel stops and starts. Always read the current forwarding URL from the ngrok terminal instead of reusing an old one.

## Troubleshooting

### `ERR_NGROK_...` or tunnel will not start

- Confirm you completed `ngrok config add-authtoken ...`.
- Run `ngrok version` to confirm the command is available.
- Check your ngrok dashboard for account or tunnel limits.

### The phone gets `connection refused` or cannot reach the server

- Confirm the API terminal still says it is listening on port `5117`.
- Confirm ngrok shows `Session Status online`.
- Confirm the forwarding target is `http://localhost:5117`.
- Update the mobile app to the **current** HTTPS forwarding URL.
- Restart the app after changing its base URL.

### ngrok reports an upstream connection failure

- Test the local API first with `http://localhost:5117/swagger` or a known endpoint.
- Ensure the port passed to ngrok matches the API's actual HTTP port.
- Do not point ngrok at the API's HTTPS port unless that is intentionally configured and working locally.

### The API receives the request but the mobile app still fails

- Check the API logs for the response status and exception details.
- Check CORS if the caller is a browser-based client.
- Check the mobile application's request path and base URL.
- Use ngrok's request inspector at `http://127.0.0.1:4040` to compare the request with what the API expects.

## Security notes

- A public tunnel can be reached from the internet. Use only development data and development accounts.
- Keep API authentication enabled; a tunnel is not an authentication mechanism.
- Avoid exposing administrative endpoints unnecessarily.
- The ngrok inspector may show request and response data. Do not leave it open around sensitive personal or payment information.
- Stop ngrok with `Ctrl+C` as soon as testing is finished.

## Reference

- [ngrok documentation](https://ngrok.com/docs/)
- [ngrok download](https://ngrok.com/download)
