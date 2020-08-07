## Install from binary

Refer https://docs.bazel.build/versions/3.4.0/install-ubuntu.html#install-with-installer-ubuntu
- 3.4.1: https://github.com/bazelbuild/bazel/releases/download/3.4.1/bazel-3.4.1-linux-arm64

```
wget https://github.com/bazelbuild/bazel/releases/download/3.4.1/bazel-3.4.1-linux-arm64
chmod +x bazel-3.4.1-linux-arm64
./bazel-3.4.1-linux-arm64 --user
```

## Clean and purge outputs

```
bazel clean --expunge
```

## Set cache folder

```
export TEST_TMPDIR=/path/to/directory
```

## Limit resource

file : `~/.bazelrc`

```
startup --batch_cpu_scheduling --io_nice_level 1
build --jobs 1 --local_ram_resources=HOST_RAM*0.5
test --jobs 1
```