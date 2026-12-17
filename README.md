# Mirror WebGL Sample

![Add Edgegap matchmaking and dedicated game servers to Mirror Networking's Tanks sample as a WebGL game.](docs/images/card.jpg)

This guide will help you use [Mirror](https://mirror-networking.com/)'s Websocket Transport and create a headless server on Edgegap for a Unity project.

This guide will use the open-source sample project `Tanks`, available in the Mirror sample under `Assets/Mirror/Examples/Tanks`.

## Preparation
This tutorial assumes you are already familiar with [using the Edgegap plugin](https://docs.edgegap.com/learn/unity-games/getting-started-with-servers).

Clone or copy the project to a short path on Windows (for example `C:\w\mirror-tanks`): Unity package paths under a deep folder such as `OneDrive\Desktop\...` can exceed the Windows path limit and fail the server build.

## Tutorial
To test the sample,

- Build and containerize the server with the Edgegap plugin (**Build Server**, then **Containerize with Docker**).
- Push it and create the app version with the API ([Set up with the API](#set-up-with-the-api)):
    ```powershell
    $env:EDGEGAP_API_TOKEN = "token <your API token>"
    ./scripts/edgegap-setup.ps1 -Image <local image> -Only registry
    ```
  The script adds the port `gameport` `7778`, protocol `WS`, verifications and TLS Upgrade enabled. The plugin's **Upload to Edgegap** button and the dashboard's version form do the same.
- Deploy a server (the plugin's **Deploy to cloud**, the dashboard, or `POST /v1/deploy`).
- In the client `NetworkManager`:
    - Set the Network Address as the deployment's `HOST_URL`;
    - In the web transport (`SimpleWebTransport`), set Client Port Option to `Specify Port` and Custom Client Port to the deployment's external port (the `gameport` mapping, for example `32821`). `Match Webpage Protocol` would use port 443, which does not reach a deployment, and the HUD has no port field;
    - Build WebGL (see step 6 of the matchmaker section for how to serve it), or press Play in the editor, and click the `client` button.

You can see the full documentation [here](https://docs.edgegap.com/docs/sample-projects/mirror-on-edgegap/websocket-transport).

## Edgegap Matchmaker (optional)

Matchmaking is **completely optional and disabled by default**. The sample above works exactly as before. Out of the box, the Edgegap SDK package isn't installed, the matchmaking scripts compile to empty stubs, and the `EdgegapMatchmaking` object in the `MirrorTanks` scene is inactive.

When enabled, players click **Find Match** instead of typing a server address. The [Edgegap Matchmaker](https://docs.edgegap.com/learn/matchmaking) groups them, starts a deployment near them, and each client connects to it automatically.

### What's included

Everything lives in `Assets/EdgegapMatchmaking`:

- `TanksMatchmakingClient` creates a ticket (Group Up flow, solo group) and polls until a server is assigned. It then connects Mirror to `wss://{fqdn}:{external port}`, retrying while the server boots. It draws a small Find Match / Cancel panel in the top-right corner.
- `TanksMatchmakingServer` runs only on the dedicated server. It reads the variables Edgegap injects. It stops its own deployment when nobody joins within 2 minutes, or 30 seconds after the last player leaves.
- `TanksMatchmakingDTOs` defines the ticket attributes. Add fields here for any custom rules you add to your profile.
- `Edgegap.Tanks.Matchmaking.asmdef` defines `EDGEGAP_SDK` only when `com.edgegap.unity-sdk` 3.5.5 or newer is installed. 3.5.5 is the first version that compiles for WebGL.
- `link.xml` keeps the SDK's data classes from being stripped in IL2CPP builds.
- `matchmaker-config.json`, at the repository root, is an example matchmaker configuration.

### Enable it

1. **Install the Edgegap Unity SDK.** In Package Manager, choose **Add package from git URL** and enter `https://github.com/edgegap/edgegap-unity-sdk.git#3.5.5`. Or add `"com.edgegap.unity-sdk": "https://github.com/edgegap/edgegap-unity-sdk.git#3.5.5"` to `Packages/manifest.json`. Keep the `#3.5.5` tag: it is the SDK version this sample was tested with, and a branch such as `#main` would change under you.
2. **Activate the object.** Open the `MirrorTanks` scene, select `EdgegapMatchmaking` and tick the checkbox next to its name.
3. **Upload the server.** Build and upload it as in the tutorial above, with the `gameport` port (`7778`, `WS`, TLS Upgrade enabled). Build it after step 2, so the server includes `TanksMatchmakingServer` and stops its deployment when the match is over.
4. **Create a matchmaker** from `matchmaker-config.json` with the API. Set `allowed_cors_origins` to the origins that serve your WebGL build first: the browser calls the matchmaker directly, so requests from any other origin are blocked. The script fills in `application.name` and `application.version`, creates and starts a free matchmaker (it reuses one with the same name) and prints its **URL** and **token**:
    ```powershell
    ./scripts/edgegap-setup.ps1 -Image <local image>     # registry, image push, app, version, matchmaker
    ./scripts/edgegap-setup.ps1 -Only matchmaker         # only the matchmaker
    ```
    The dashboard's **Matchmaker → Create Matchmaker** (upload the file) works too.
5. **Connect the client.** Paste the printed **URL** into `Base URL` on `TanksMatchmakingClient`, and the **token** into `Auth Token`.
6. **Test.** Build WebGL, host it on an allowed origin, open it in two browser windows, and click **Find Match** in each.

With the example profile, 2 to 4 players are matched together.

**Playing alone:** the example profile lowers `min_team_size` to 1 after 20 seconds, and tickets expire after 30 seconds (`ticket_expiration_period`). With the earlier shape (`"30"` expansion to 1, 5-minute expiration) on matchmaker 3.3.2, a lone ticket in Edgegap's FishNet sample was only given a server around its expiry, so the expiration is now 30 seconds to keep that wait short. If no server comes before the ticket expires, the panel shows "No match found in time, try again." To play alone, connect directly to a deployment as in the tutorial above, or test the matchmaker with two browser windows.

**Known limitation:** the server does not check that a connecting player holds a matchmaker ticket for this match, so anyone who learns the server address can join (the `MirrorTanks` scene has no Mirror authenticator). With matchmaking enabled, deployments stop themselves when no one joins or everyone leaves, which limits cost. Without it (the default), nothing stops the deployment: stop it yourself or rely on the app version's max duration. Before production, validate each player against the match's tickets (`MM_TICKET_IDS` / the matchmaker API) or an auth token.

To disable it again, deactivate `EdgegapMatchmaking`. To remove it completely, also remove the SDK package.

### WebGL notes

- **No latency beacons.** The SDK measures beacon latency with ICMP pings, which browsers can't send. The example profile has no `latencies` rule, and the matchmaker places the server based on the players' public IPs. Desktop builds can turn on `Use Latency Beacons` if you add a `latencies` rule to a separate profile.
- **The auth token ships in the client build**, as with any game client using the matchmaker. It gives no access to your Edgegap account.
- **Abandoned tickets expire on their own.** Browsers may close a tab without notifying the game, so an abandoned ticket is removed after `ticket_expiration_period` instead of immediately.

## Set up with the API

Everything the dashboard does for this sample is also an API call. `scripts/edgegap-setup.ps1` (or `.sh`, needs `curl` and `jq`) runs them all, reads `EDGEGAP_API_TOKEN` from the environment, reuses what already exists and prints the matchmaker URL and token without writing them to a tracked file:

```powershell
$env:EDGEGAP_API_TOKEN = "token <your API token>"
./scripts/edgegap-setup.ps1 -Image <local image>     # registry, image push, app, version, matchmaker
./scripts/edgegap-setup.ps1 -Delete                  # stop and delete the matchmaker
```

The same steps with `curl` (`$TOKEN` is the full `token ...` value):

```bash
API=https://api.edgegap.com
# 1. Registry project (idempotent), then a short-lived credential for docker login
curl -s -X POST $API/v3/container-registry -H "authorization: $TOKEN"
curl -s -X POST $API/v3/container-registry/short-lived-credentials -H "authorization: $TOKEN" \
  -H 'content-type: application/json' -d '{"label":"tanks-setup"}'      # id, username, secret
echo "$SECRET" | docker login registry.edgegap.com --username "$USERNAME" --password-stdin
docker tag <local image> registry.edgegap.com/<project>/webgl-mirror-tanks:<tag>
docker push registry.edgegap.com/<project>/webgl-mirror-tanks:<tag>
curl -s -X DELETE $API/v3/container-registry/short-lived-credentials/<id> -H "authorization: $TOKEN"
# 2. App and version
curl -s -X POST $API/v1/app -H "authorization: $TOKEN" -H 'content-type: application/json' \
  -d '{"name":"webgl-mirror-tanks","is_active":true,"image":"<base64 image>"}'
curl -s -X POST $API/v1/app/webgl-mirror-tanks/version -H "authorization: $TOKEN" -H 'content-type: application/json' \
  -d '{"name":"<tag>","is_active":true,"docker_repository":"registry.edgegap.com","registry_profile":"Edgegap","docker_image":"<project>/webgl-mirror-tanks","docker_tag":"<tag>","req_cpu":1024,"req_memory":2048,"req_video":0,"max_duration":60,"ports":[{"port":7778,"protocol":"WS","to_check":true,"tls_upgrade":true,"name":"gameport"}]}'
# 3. Matchmaker: create from matchmaker-config.json (without its "version" key), start, read URL + token
curl -s -X POST $API/v3/managed-services/matchmaking/instances -H "authorization: $TOKEN" -H 'content-type: application/json' \
  -d '{"name":"mirror-tanks-webgl","config":{...},"tier":"free","location":null,"service_version":"3.3.3"}'
curl -s -X POST $API/v3/managed-services/matchmaking/instances/<id>/start -H "authorization: $TOKEN"
curl -s $API/v3/managed-services/matchmaking/instances/<id>/access -H "authorization: $TOKEN"   # url + token
```

The dashboard stays available as an alternative for each step. Free-tier matchmakers restart every 3 hours (URL and token stay the same).

## License

Edgegap's code in this repository (`Assets/EdgegapMatchmaking`, `matchmaker-config.json` and the project setup) is under the MIT License. Mirror, its transports, TextMesh Pro, the Tanks models and textures and the other bundled assets keep their own licenses, listed in [LICENSE](LICENSE). The Tanks model (CC BY 4.0) and dirt texture (CC BY 3.0) need attribution if you ship them, even though their folder names say "Public Domain".
