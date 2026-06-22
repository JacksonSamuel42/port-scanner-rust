# port-scann

A fast multithreaded port scanner written in Rust.

## Usage

Scan all ports on a target IP (defaults to 4 threads):

```
cargo run -- <IP_ADDRESS>
```

Specify the number of threads with `-j`:

```
cargo run -- -j <THREADS> <IP_ADDRESS>
```

Show help:

```
cargo run -- -h
```

## Build

```
cargo build --release
```
