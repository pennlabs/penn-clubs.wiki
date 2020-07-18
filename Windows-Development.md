## Windows Development

First, follow the instructions on the [README](https://github.com/pennlabs/penn-clubs/blob/master/README.md#installation).

We recommend using [VSCode](https://code.visualstudio.com/) as the preferred IDE when developing on Windows. There is a `penn-clubs.code-workspace` file that you can open to setup your development environment. Open this file by going to `File > Open Workspace...` and selecting this code workspace file.

You can start the frontend and backend server using VSCode tasks. Simply go to `Terminal > Run Task > Run Penn Clubs` to start up the frontend and backend server. Note that this will **not** install the required dependencies for you, you must first get the server running the normal way (with terminals) before using this feature. After you have successfully run both servers once, you can use this method in the future.

### Troubleshooting

- It is normal to see `uwsgi` fail to install when running `pipenv install` on Windows. This package is only compatible with MacOS and Linux. `pipenv` will attempt to install all other packages anyways, so this will not affect anything.
- If the rich text editor is broken on the club edit page, you most likely have incorrectly configured your repository symbolic links. See [this post](https://stackoverflow.com/a/59761201) for details on how to fix this. When the text editor is working, it is supposed to look something like this:
<img src="https://i.imgur.com/gvj6FaJ.png" alt="Working Rich Text Editor" width="50%" />