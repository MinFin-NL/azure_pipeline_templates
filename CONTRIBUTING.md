# Contributing

Bug reports, ideas and pull requests are welcome, in English or Dutch.

Please follow the [code of conduct](CODE_OF_CONDUCT.md). Report a vulnerability as described
in [SECURITY.md](SECURITY.md) and never in a public issue.

## Reporting a problem

Open an [issue](https://github.com/minfin-nl/azure_pipeline_templates/issues) with:

- the template and the tag you use;
- the parameters you pass to it;
- what you expected, and what happened instead, with the relevant part of the pipeline log.

Pipeline logs and parameters can contain subscription ids, resource names and tokens.
Remove those before you post them.

## Changing a template

1. Fork the repository and make a branch from `main`.
2. Make your change. If you add or change a parameter, update the README and the comments
   at the top of the template too.
3. Try it in a pipeline of your own, on resources you can afford to lose. Point the `ref`
   of the repository resource at your branch (`refs/heads/<branch>`) to do that.
4. Open a pull request that says what changes and why, and how you tested it.

A template that deletes things has to stop without deleting when it can't tell what is
still in use. Existing pipelines rely on the parameters, so give a new one a default.
Renaming or removing a parameter needs a new major version.

## Licence

By contributing you agree that your contribution is licensed under the
[EUPL-1.2](LICENSE), like the rest of this project.
