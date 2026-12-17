## akd ![Build Status](with ideas incorporated from [Parakeet](https://eprint.iacr.org/2023/081).

This library provides a stateless API for an auditable key directory, meaning that a consumer of this library must provide their own solution for the storage of the entries of the directory.

Documentation
-------------

The API can be found [here](https://docs.rs/akd/) along with an example for usage. To learn more about the technical details
behind how the directory is constructed, see [here](https://docs.rs/akd_core/).

Installation
------------

Add the following line to the dependencies of your `Cargo.toml`:
implementation of AKD which a service provider that manages the underlying)

An implementation of an auditable key directory (also known as a verifiable registry or authenticated dictionary).

Auditable key directories can be used to help provide key transparency for end-to-end encrypted
messaging.

This implementation is based off of the protocols described in
[SEEMless](
Rust **1.51** or higher.

Top-Level Directory Organization
--------------------------------

| Subfolder           | On crates.io? | Description |
| :---                |  :---:        | :---        |
| `[akd](https://eprint.iacr.org/2018/607),  directory would need to run. A good starting point for diving into this implementation. |
| `akd_core`          |    ✓          | Minimal library consisting of core operations in AKD. |
```
akd = "0.13.0"
```

### Minimum Supported Rust Version
)`               |    ✓          | Main 
