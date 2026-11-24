# UFO build container

The UFO toolchain (pandoc, XeLaTeX, IBM Plex fonts, Python, Node.js, Mermaid CLI) is
packaged as a container image defined by the [`Dockerfile`](Dockerfile). **By default,
`make` builds inside that container**, so you do not need to install any of the toolchain
locally.

For building without a container, see
[Building without a container](README.md#building-without-a-container-native-toolchain)
in the main [README](README.md).

---

## Requirements

| Tool | How to get it |
|---|---|
| **Podman** or **Docker** | `brew install podman` · [podman.io](https://podman.io/docs/installation) · [docker.com](https://docs.docker.com/get-docker/) |
| **make** and **git** | Included with Xcode command line tools (macOS) · `apt install make git` (Linux) |

If you use Podman on macOS, start the VM first: `podman machine init && podman machine start`.

---

## Building a UFO

Run `make` from inside a UFO directory — no other setup is needed:

```bash
cd ufos/33070-conditional-ws-at
make          # slides PDF → output/
make all      # all four formats
```

### How it works

- `themes/ufo-beamer/ufo-beamer.mk` looks for `podman`, then `docker`, on your `PATH`
  (override with `CONTAINER_ENGINE=docker make`).
- If the `ufo-builder` image does not exist yet, it is built automatically from the
  `Dockerfile` on first use (this takes several minutes and downloads TeX Live and
  Chromium). Override the image name with `IMAGE_NAME=<name>`.
- The repo root is mounted at `/workspace` in the container and the build is re-run
  there as `make FORCE_LOCAL=true <target>`. PDFs are written to the repo-level
  `output/` directory on your host.
- The container runs as a non-root user (UID 1001). The `:z` volume option relabels the
  mount for SELinux hosts; it is harmless elsewhere.
- Puppeteer (used by `mmdc` for Mermaid diagrams) runs Chromium with `--no-sandbox`,
  configured via `/etc/puppeteer-config.json` in the image.

### Useful commands

```bash
make image                  # (re)build the container image from UFO dir or repo root
make -C ufos/<feature> all  # build one UFO from the repo root
make all                    # repo root: build every UFO under ufos/
make clean                  # remove build artefacts and PDFs
```

Rebuild the image (`make image`) after changing the `Dockerfile`.

### Invoking the container directly

```bash
podman build -t ufo-builder .
podman run --rm -v "$(pwd):/workspace:z" -w /workspace/ufos/33070-conditional-ws-at \
  ufo-builder make FORCE_LOCAL=true all
```

Replace `podman` with `docker` if you use Docker (and drop `:z` if you prefer; it is
only needed on SELinux hosts).
