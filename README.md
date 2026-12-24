# MS3DMaker Library

Samples and projects shared by the community of [MS3DMaker](https://github.com/mauropn), shown in
the **Samples** of the data panel of the program.

## How a project gets here

1. In MS3DMaker, save a project. The first time, the program asks whether to make it public.
2. If you choose **Make Public**, a copy goes to your local copy of this repository and a pull
   request is opened (from a fork of your own when you cannot write here).
3. The maintainer reviews and approves it. Once it is merged, everyone sees it among the samples.

Saving the same file again updates its pull request. Sharing needs `git` and the
[GitHub CLI](https://cli.github.com/) signed in with `gh auth login`.

## Layout

- `catalog.json`: the list the program reads (format `ms3dmaker-samples`, version 1).
- `samples/<id>/`: the model (`.ms3d`, `.step`, `.stp`, `.stl` or `.obj`) and its picture.

Everything here is shared under the [MIT license](LICENSE).
