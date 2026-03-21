# Installation

amberity is a simple python script, but it is accompanied with a set of configuration
files that need to stay accessible by the program. That's why we currently recommend to keep
the script within its git repository as cloned.

A typical "installation" procedure is:

```bash
# replace 2026.03.1 by the latest release:
git clone --branch 2026.03.1 --depth 1 https://github.com/gmonard71/amberity amberity-2026.03.1
```

Then get access to the amberity script by sourcing the `set_path.sh` script:

```bash
cd amberity-2026.03.1
source set_path.sh
```

You can verify your access to the amberity script via the command `which amberity`.

## Updates

Since the installation procedure outlined above download only the specified release code,
it is not recommended to upgrade in-place. The recommended procedure is to re-install
the code.

If you really insist on updating "in-place", you can force to "pull" a release via:

```bash
cd <path_to_amberity>
new_release=2026.03.1  # set the release number
git fetch origin ${new_release}>:${new_release} --depth 1
git checkout ${new_release}
```
