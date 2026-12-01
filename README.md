# Shmayro's Umbrel community app store

Apps for [umbrelOS](https://umbrel.com) that the official Umbrel App Store cannot carry.

| App | What it is |
|---|---|
| [NemoClaw](shmayro-nemoclaw) | NVIDIA NemoClaw AI agents (OpenClaw, Hermes, LangChain Deep Agents) in OpenShell sandboxes, with a web terminal behind a login. Image: [shmayro/nemoclaw](https://github.com/Shmayro/nemoclaw) |

## Add this store

In umbrelOS: **App Store**, the **⋯** menu, **Community App Stores**, paste

```
https://github.com/Shmayro/umbrel-apps
```

and open the store.

## Why NemoClaw is here and not in the official store

NemoClaw creates each agent sandbox as a container on the device's Docker, so the app mounts the Docker socket, which gives it root on the device. The official store does not allow that. Install it only if you trust NemoClaw with your device.

After install, the web login password is in the app's logs (or in `app-data/shmayro-nemoclaw/data/.ttyd-credentials`). It needs at least 8 GB RAM and 25 GB free disk.

These files come from [`templates/umbrel`](https://github.com/Shmayro/nemoclaw/tree/main/templates/umbrel) in the NemoClaw image repository; change them there.
