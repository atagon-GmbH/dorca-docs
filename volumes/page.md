# Persistent volumes

Containers are replaceable. A persistent volume keeps data when a container is rebuilt or replaced.

<LearningGoals>
- How to attach a volume to an app.
- How volume names keep data across deploys.
- How to manage mounts with the SDK.
</LearningGoals>

## Adding a volume to an app

```yaml
Resources:
  my-app:
    type: nodejs:20
    source: ./
    startFile: index.js
    httpPort: 3000
    volumes:
      - volumeName: app-data
        volumePath: /usr/src/app/data
        volumeSize: 10
```

- **`volumeName`**, Required: Yes. Stable name of the volume.
- **`volumePath`**, Required: Yes. Directory inside the container.
- **`volumeSize`**, Required: Yes. Size in GB. Must be greater than zero.

Dorca Cloud normalises `volumePath` to an absolute path with a trailing slash. Volume names and paths must be unique within a resource.

<InlineSvg name="volumes-1-what-a-mount-is.svg" />

## How persistence works

The volume is identified by `volumeName`, not by the container or deployment. Keep the same name across deployments to keep the data:

```yaml
# first deploy
volumes:
  - volumeName: app-data
    volumePath: /usr/src/app/data
    volumeSize: 10
```

```yaml
# later deploy, same volume
volumes:
  - volumeName: app-data
    volumePath: /usr/src/app/data
    volumeSize: 10
```

If you change `volumeName`, the new deployment starts with a different volume. Renaming a volume is not a migration; copy the data yourself.

Changing `volumeSize` or `volumePath` should be treated as an infrastructure change. A path change makes the existing data appear at a different location inside the container.

## What to mount

Mount data directories, not application code:

```text
/usr/src/app/data        good
/usr/src/app/uploads     good
/var/lib/postgresql/data good (database data)
/usr/src/app             bad: hides the built application
```

<InlineSvg name="volumes-2-mount-covers-path.svg" />

The application runs from a fixed working directory. Mounting over it hides the app and it will not start.

Typical mounts:

- **Node.js uploads**, `/usr/src/app/uploads`
- **Node.js SQLite database**, `/usr/src/app/data`
- **Python uploads**, `/usr/src/app/uploads`
- **Docker app data**, Whatever path the image writes to

## Supported resource types

- **`nodejs`, `python`, `html`, `docker`**, Yes
- **`react`, `next.js`, `vue`, `angular`**, No; static pages have no writable container filesystem

## Managing volumes with the SDK

```javascript
const element = cloud.use(elementId);

await element.addMount("uploads", "/usr/src/app/uploads", 20);

const mounts = await element.listMounts();
console.log(mounts.mounts);

await element.removeMount("uploads");
```

Methods:

- **`addMount(volumeName, volumePath, volumeSize)`**, Create or attach a volume. Apps only.
- **`listMounts()`**, List attached mounts. Apps only.
- **`removeMount(volumeName)`**, Detach a volume. Apps only.

Adding or removing a mount updates the running app. Check the resulting deployment or container status before assuming the change is live.

## Removing a volume from the template

Removing an entry from `volumes` does not automatically detach the volume from an existing app. Dorca Cloud merges volume definitions on update. Use `removeMount()` or the dashboard when you really want to detach storage.

Detaching a volume does not necessarily delete its data. Treat data retention and deletion as separate operations and confirm the state in the dashboard before removing anything important.

## Sizing

`volumeSize` is a capacity in GB. Choose enough space for the data the app writes between cleanups:

```yaml
volumes:
  - volumeName: uploads
    volumePath: /usr/src/app/uploads
    volumeSize: 100
```

Logs and temporary files should not be written to the volume unless you also implement rotation.

## Backups

Persistence protects against container replacement, not against application bugs, accidental deletes or account-level mistakes. Check the dashboard for the backup options available to your plan, and keep independent backups for important data.

<QuickCheck
    question="After adding a volume, the app starts failing because its built files are missing. What is the likely cause?"
    options={["The volume is mounted over the application directory", "The volume is too small", "The volume was hungry and ate the build, then asked for dessert"]}
    answer={0}
>
The volume is mounted over the application directory and hides the built code. Mount a data directory such as `/usr/src/app/uploads`, not `/usr/src/app`.
</QuickCheck>

<Recap>
- Volumes are identified by `volumeName`; keep it stable to keep data.
- Mount data directories, not the application root.
- Volumes are for container apps, not static pages.
</Recap>

<NextStep
    prevHref="/docs/domains/"
    prevTitle="Custom domains and HTTPS"
    href="/docs/environment-variables/"
    title="Environment variables"
    description="Configure the process that writes to the volume."
/>
