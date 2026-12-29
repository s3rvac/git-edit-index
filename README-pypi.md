This command represents a faster alternative to `git add -i` or `git gui`. It
allows you to stage or unstage files from the index in an editor, just like
when you perform an interactive rebase.

For example, let's assume you have the following three modified files (`git
status --short`):

```text
M path/to/file1
M another/path/to/file2
M yet/another/path/to/file3
```

After running `git edit-index`, an editor will show up with the above output.
To stage (add) the first two files, simply change the text to

```text
A path/to/file1
A another/path/to/file2
M yet/another/path/to/file3
```

The supported statuses are `M`, `MM`, `RM`, `A`, `D`, `?`, `!`, and `P`. You can stage
files, unstage them, delete them, or revert changes. A file with both staged
and unstaged modifications is shown as `MM`. A staged rename with further
edits is shown as `RM` followed by the new name.

See the [project's homepage](https://github.com/s3rvac/git-edit-index) for more
information.
