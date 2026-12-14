# AWS CLI v2 on Haiku (DeBeOS) — branch haiku/2.44.0

This branch is the Haiku/arm64 port pin of the official
[AWS CLI v2](https://github.com/aws/aws-cli) for
[DeBeOS](https://github.com/felipedbene/Haiku-Graviton) (Haiku on AWS Graviton),
packaged as the `aws_cli` hpkg (Haiku-Graviton #1190). Same fork convention as
`felipedbene/amazon-ssm-agent` and `felipedbene/aws-crt-python`.

## No AWS CLI source changes are needed

AWS CLI v2 **2.44.0 builds and runs unmodified on Haiku**. This branch therefore
mirrors the upstream release commit; it carries no code change beyond this file.

- Branched from upstream `aws/aws-cli` tag **`2.44.0`**, commit
  **`488e702dc590657c4b4c61a00c76f35148cb7b74`** (the tag object is
  `c53a63e205c9cd193f9bc68207b9c2770042889e`).
- `main` tracks upstream.
- `git diff 488e702..haiku/2.44.0` is empty except for this file.

The Haiku work lives entirely below the CLI: in the CRT binding
(`felipedbene/aws-crt-python`, branch `haiku/build`) and the socket/event-loop
layer (`felipedbene/aws-c-io`, branch `haiku/event-loop`). The pins are recorded
in `Haiku-Graviton:graviton/go-arm64/aws-cli/SOURCE`.

## Build (on a DeBeOS arm64 box)

The CLI runs on the system `python3.14` interpreter; it is not frozen with
PyInstaller. The DeBeOS packaging builds a relocatable install tree
(`dist/lib` = the bundled site-packages, `dist/aws` = a POSIX-sh launcher that
runs `python3.14 -m awscli`) from this pin plus the pinned `awscrt` wheel:

```sh
# the awscrt wheel first (see felipedbene/aws-crt-python HAIKU.md), then:
python3.14 -m pip wheel --no-build-isolation --no-deps <this checkout> -w wheels
python3.14 -m pip install --target dist/lib <runtime deps> awscrt-*.whl
python3.14 -m pip install --target dist/lib --no-deps awscli-2.44.0-*.whl
```

The full, pinned builder is
`Haiku-Graviton:graviton/go-arm64/aws-cli/build-install-tree.sh`.

## Transfer client

AWS CLI v2 defaults `s3 cp`/`s3 sync` to the CRT transfer client when
`preferred_transfer_client=auto`. That client does not connect on Haiku yet (the
awscrt kqueue event loop; see the aws-c-io fork HAIKU.md), so the DeBeOS package
ships a config default of `preferred_transfer_client=classic`. The classic
(botocore/urllib3) client passes every verb and is faster on Haiku. `awscrt` is
still imported for SigV4a and must build — that is the `aws-crt-python` fork's job.

## Moving to a new AWS CLI v2 release

1. `git fetch upstream --tags`.
2. `git checkout -b haiku/<new tag> <new tag>` and add this file.
3. Rebuild on a DeBeOS box. If the new release needs a real Haiku change, add it
   here as a focused commit and record the new commit in the Haiku-Graviton
   `aws-cli/SOURCE` pin.
