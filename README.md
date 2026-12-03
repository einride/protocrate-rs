# Protobuf Rust Crate Generator

> [!WARNING]
>
> **This repository is no longer maintained and has been archived.**
>
> Einride no longer uses this project, so we are not able to maintain it. The
> repository will be removed at some point in the near future but until then the
> code remains available under the MIT license — you are welcome to fork it.
>
> See [protoc-gen-prost-crate] instead.

Tool for generating a Rust crate from one or multiple trees of protobuf files.
Protobuf code is generated using [PROST!](https://github.com/tokio-rs/prost) and gRCP using [Tonic](https://github.com/hyperium/tonic).

Generated code is structured in modules according to the protobuf package name.

## Build
```console
dev@work:~$ cargo build
```

## Example Usage
Generate a crate named `my-pb-crate` in direcotry `gen`  using protobuf files from the directories `proto/common`, `proto/internal` and `proto/external`:
```console
dev@work:~$ protocrate --output-dir gen --pkg-name my-pb-crate --pkg-version 0.2.1 proto/common proto/internal proto/external
```

[protoc-gen-prost-crate]: https://github.com/neoeinstein/protoc-gen-prost/tree/main/protoc-gen-prost-crate
