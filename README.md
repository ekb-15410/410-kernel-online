# README

## Running your Kernel

1. Copy your floppy disk boot image to `./server/kernel/bootfd.img`
2. Serve the `server/` folder using a filesystem server, ex:
    ```bash
    cd server
    python3 -m http.server
    ```
3. Visit the `localhost:8000` or wherever you are serving it.

The same approach can be used to run on a remote server.

The emulator used is [v86](https://github.com/copy/v86).