
# [`DllExport`](https://3F.github.io/DllExport/releases/latest/manager/)` -h`

We finally changed distribution of our packages starting with [v1.6 release](https://github.com/3F/DllExport/releases/tag/v1.6).

Now you can easily use our tool via lightweight embeddable manager for all your amazing things.

## Q/A list

* **[DllExport Manager. Q/A](DllExport-Manager-Q-A)** - *Why we did it / Is this cross-platform solution / Does this provide ...*

## Useful scripts and commands

### To use custom package before executing the official

It was solution from here: https://github.com/3F/DllExport/issues/65#issuecomment-355662420

`(set dst=fix%random%%random%) & (DllExport -pkg-link {path_to.nupkg} -action Configure -packages %dst%) & (rmdir /S/Q %dst%) & (DllExport -action Update)`

It will use `{path_to.nupkg}` just for configuring. Then it will update settings to use selected package again (latest official).

...
