1. [Benchmark locally](#benchmark-locally)
2. [Non-default configuration](#non-default-configuration)

## Benchmark locally

1. Fetch the repo
2. Create a (shell) or retrieve a (browser) build to benchmark
  * Creating a build:
    ```
    cd slave
    python build.py -s mozilla
    ```

  * Pull a build:

    ```
    cd slave
    python download.py http://archive.mozilla.org/pub/mozilla.org/firefox/tinderbox-builds/mozilla-inbound-linux/latest/
    ```

3. Benchmark

    ```
    python execute.p -b remote.octane -b remote.kraken
    ```

## <a name="modes"/>Non-default configuration

blaat