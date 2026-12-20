# Start a Hunch playbook

[Use this template](https://github.com/copyleftdev/hunch-template/generate) to create a public repository you control. Clone your new repository and [install the Hunch CLI](https://github.com/copyleftdev/hunch-cli#install-the-release). This example uses the synthetic Support Route decision from [Hunch Draft 0.2](https://github.com/copyleftdev/hunch/tree/main/0.2). Keep customer records, evidence and credentials outside the repository.

1. Pick your own lowercase recipe ID in `recipe.json`. Set the model identifier, inputs and bindings. Edit the ordered questions in `questions.json` and review rules in `policy.json`. The current example flags ambiguous choices or confidence below 92.5%.
2. From this directory, run `hunch build . ../compiled.json` and `hunch validate ../compiled.json` with the Hunch CLI alpha 2. The output path must be new. No model or network is needed.
3. Replace this README, review the Apache-2.0 license and preserve attribution. Commit the four source files, README and license. Push an annotated tag matching `hunch.toml`, initially `v1.0.0`. Never move a published tag. Increment the package version for a release and the recipe revision when compiled content changes.
4. Add the `hunch-playbook` topic to opt into discovery. Use an independent repository, not a fork. Direct `hunch install owner/repo@1.0.0 output.json` works without the topic. Discovery is experimental and does not guarantee inclusion.

After reviewing and committing your changes on `main`, publish from your new repository:

```sh
git tag -a v1.0.0 -m 'First playbook release'
git push origin main refs/tags/v1.0.0
gh repo edit --add-topic hunch-playbook
```

The last command is optional and requires an authenticated GitHub CLI. [Refresh the index and search](https://github.com/copyleftdev/hunch-registry#readme) for your repository name. GitHub search may take time to reflect the topic. For a working example, see [Support Route](https://github.com/copyleftdev/hunch-support-route).

The four regular root files are data, not build scripts. Packaging profile 1 and the package version are independent of wire spec 0.2. Derived from the Hunch support routing example by splitting the source fields.
