# listen-fire module for Files on S3

You connect a listen-fire program to Files on S3 through this module. This repository is where the module lives: its code is in `modules/files-s3`.

Once the modules list has an entry for Files on S3, you add it to a listen-fire project by name.

```
listen-fire add files=@lf/s3
```

`add` finds the module in [the modules list](https://github.com/listen-fire/modules), which records where each module is published and the checksum of every release.

The module sends no requests to other hosts: `lf.reaches` in `modules/files-s3/package.json` is empty.

The module is published as a WebAssembly file to GitHub's container registry, at `ghcr.io/listen-fire/files-s3`. This is `publishTo` in `modules/files-s3/package.json`. To see what a publish would do before anything is published, build the module with `corepack pnpm build:component` in its folder, then run this from the root folder:

```
listen-fire modules publish modules/files-s3 --dry-run --to ghcr.io/listen-fire/files-s3
```

The dry run prints the module's name and version, the adapter protocol it needs, the hosts it may send requests to, and the size and checksum of its file. It publishes nothing.

The module fills the host role `files`, so it is written `files=@lf/s3` wherever a module's name is typed.

A release becomes addable by name when its line is in the modules list. [CONTRIBUTING.md](CONTRIBUTING.md) says how, and how to fix the module.
