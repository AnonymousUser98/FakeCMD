# FakeCMD
This is a simple Batch script that mimics the Windows Command Prompt. It's useful if you need to use CMD on a computer where it's blocked by your administrator or IT department.

## Notes
* You can add this as a shell context menu item. Any file path that gets passed to it (in `%1`) will be used as the initial directory.
* Pressing <kbd>Ctrl+C</kbd> will close the entire FakeCMD window (instead of just stopping the current command). You can get around this by saying no when asked to terminate batch job.
* `/?` does not work properly (see issue [#1](https://github.com/AnonymousUser98/FakeCMD/issues/1))
