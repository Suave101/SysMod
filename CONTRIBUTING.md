# Contributing to SysMod Studio

## Set up the app

Follow the [README quick start](README.md#run-from-source) with Node.js 24. Run app commands from `sysmod-studio/`.

```bash
npm run lint
npm run typecheck
npm run test:hardware
npm run test:behavior
```

For changes to contracts or proofs, [build JKind](docs/verification/aadl-agree-for-frc.md#running-from-source) and run `npm run test:proofs`.

## Open a pull request

1. Create a branch from the latest `main`, for example `docs/architecture-canvas`. Use a fork if you lack write access.
2. Keep the change focused on one issue. Update the documentation when you change what a student sees or does in the app.
3. Open a pull request against `main`. Link the issue, describe how you verified the change, and include a screenshot for visible changes.

## Edit the documentation

From the repository root, install the documentation dependencies in a Python environment and run MkDocs.

```bash
python -m pip install -r docs/requirements.txt
python -m mkdocs serve
```

Add new pages to the navigation in [mkdocs.yml](mkdocs.yml), and put screenshots in `docs/assets/`. Before opening the pull request, run `python -m mkdocs build --strict --site-dir /tmp/sysmod-docs` on Linux or macOS. On Windows, use a separate temporary folder for the build output.

## Add a palette component

1. Add a stable device type to [`FRC_DEVICE_DEFAULTS`](sysmod-studio/src/renderer/src/views/store/useRobotStore.ts). Choose its palette group, label, protocol, and estimated cost. Check whether the component needs automatic CAN ID or port assignment in the same store.
2. Add its appearance to [`hardwareStyles.ts`](sysmod-studio/src/renderer/src/views/workbench/hardwareStyles.ts). Render its React Flow handles in [`StandardNode.tsx`](sysmod-studio/src/renderer/src/views/components/StandardNode.tsx) or [`ControlHubNode.tsx`](sysmod-studio/src/renderer/src/views/components/ControlHubNode.tsx). Use unique handle IDs with the existing wire-family prefixes and correct source/target direction. Check that the store selects the correct node renderer and that [`connectionRules.ts`](sysmod-studio/src/renderer/src/views/utils/connectionRules.ts) handles valid and invalid wiring.
3. Mirror the handle IDs and directions in [`DEVICE_PORTS`](sysmod-studio/src/renderer/src/views/utils/aadlGenerator.ts), or use the existing CAN-device fallback when it matches exactly. Check the generated model for the device's features and connections.
4. Update [`systemVerifier.ts`](sysmod-studio/src/renderer/src/views/utils/systemVerifier.ts) and [`hardwareValidation.ts`](sysmod-studio/src/renderer/src/views/utils/hardwareValidation.ts) where the device affects wiring, bus load, current, IDs or port limits. Check whether it needs wiring-schedule labels, contract support or Java/Python generation.
5. Update the [hardware reference](docs/reference/hardware.md). Add the device in the app, wire and remove its connections, and inspect the affected checks and exports.
