Measurement repo for a Valkey CI change: write the RFC 7919 ffdhe2048 group
in `utils/gen-test-certs.sh` instead of running `openssl dhparam 2048`.
Run `repro.yml` with a valkey-io/valkey commit; `patches/after.patch` is the change.
