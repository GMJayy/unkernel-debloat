# unkernel-debloat (bootstrap)

This branch is a one-shot bootstrap. A GitHub Actions workflow
(`.github/workflows/restore.yml`, started by this very push) is now
restoring the full debloated unkernel tree — every file, including the
binary assets (`js/unkernel.wasm`, icons) and the complete upstream
history — onto `main`, from the git bundle (`kernel.bundle.b64`) carried
by this commit.

Refresh this page in a minute: `main` will then be the debloated build of
[pithings/unkernel](https://github.com/pithings/unkernel)
(web page = fullscreen terminal + file transfer only).

Manual fallback (if Actions is disabled on this repo) — from a clone of
`pithings/unkernel`:

    # kernel.bundle.b64 in this commit is the base64 of the bundle
    base64 -d kernel.bundle.b64 > /tmp/kernel.bundle
    git fetch /tmp/kernel.bundle debloat-frontend
    git checkout -B debloat-frontend FETCH_HEAD
