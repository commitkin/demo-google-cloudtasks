# Cloud Tasks Go module compatibility replay

[Commitkin](https://www.commitkin.com) runs downstream tests against library pull requests so maintainers can see which projects a change affects. This repository supplies the Go module for a historical replay with [cloud-tasks-emulator](https://github.com/commitkin/demo-cloud-tasks-emulator).

* `main` copies [cloudtasks/ at d3974fa](https://github.com/googleapis/google-cloud-go/tree/d3974fa9e15413351912096ba2d6ebf0da5a89cb/cloudtasks) to the root.
* `regenerate-v2` copies [the same directory at cc91d66](https://github.com/googleapis/google-cloud-go/tree/cc91d66d3435de4bed07ffec7abc226cdcdbf29c/cloudtasks), the September 23 merge of [google-cloud-go #20570](https://github.com/googleapis/google-cloud-go/pull/20570). The change shipped in [cloudtasks/v1.20.0](https://github.com/googleapis/google-cloud-go/releases/tag/cloudtasks/v1.20.0).

Both snapshots include the upstream root Apache 2.0 LICENSE. The module README is preserved in README.upstream.md. This introduction and the directory mapping are identical on both branches. Other monorepo modules are omitted. No Go sources or dependency files were edited.

The generated v2 server interface gained four methods including `BatchCreateTasks`. The downstream build registers the emulator's server in both the executable and the in-process library. See [the downstream fix](https://github.com/aertje/cloud-tasks-emulator/pull/150). This independent replay did not run on the original PR and implies no upstream endorsement.
