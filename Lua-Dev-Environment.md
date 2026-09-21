> **OUT OF DATE:** This page contains older WeakAuras guidance and has not been updated for current M33kAuras.

# Setting up the environment

## Clone the Repository

Clone the M33kAuras repository anywhere, using your favorite Git Repository app with the URL `https://github.com/m33shoq/M33kAuras.git`, or use this command in your favorite CLI:
```
git clone https://github.com/m33shoq/M33kAuras.git
```

*Note: we don't recommend cloning the repository anywhere in the World of Warcraft folder directly. See [below](https://github.com/m33shoq/M33kAuras/wiki/Lua-Dev-Environment#create-symlinks) for directions on how to load your dev environment in World of Warcraft.*

## Setup Libraries

M33kAuras source code (with one exception) does not have any external libraries checked directly into the repository. Thus you will need to get these libraries and drop them into `./M33kAuras/Libs/` manually. The simplest way to do this is to download a packaged release (e.g. from one of [these links](https://github.com/m33shoq/M33kAuras/releases)), and copy the libraries from there into your repository.

## Create Symlinks

In order to load your working copy of M33kAuras in WoW, you will need to have the addon "installed" just like if you install any addon in WoW. Fortunately this is fairly simple to set up by creating directory symbolic links in Interface/Addons/ which points to each of the addons in this repository. You will need to create 4 such symlinks for M33kAuras for Retail WoW, and 2 for M33kAuras Classic:

- M33kAuras
- M33kAurasOptions
- M33kAurasTemplates (Retail only)
- M33kAurasModelPaths (Retail only)

Windows:

```
> mklink /d "path\to\World of Warcraft\_retail_\Interface\Addons\M33kAuras" "path\to\repository\M33kAuras"
symbolic link created for M33kAuras <<===>> path\to\repositoy\M33kAuras
```

## Create Multiple Worktrees

This step is optional, and is helpful only if you intend on developing for both M33kAuras Retail and M33kAuras Classic. Since we do not ship the same code for these versions of M33kAuras, the setup is slightly different. Happily, git has a feature which was developed for just this kind of scenario, [git-worktree](https://git-scm.com/docs/git-worktree):

```sh
# in your M33kAuras repository:
git worktree add ../M33kAuras-classic
```

This will create a new worktree which is attached to the same repository. You can now set this worktree up for Classic development, while still having your original worktree set up for Retail development. Git operations such as push, pull, add, rm, commit all work exactly as you'd normally expect, with the one exception that `git switch` may sometimes fail if the branch you are switching to is already checked out on a different worktree. `git switch --ignore-other-worktrees` may be used to override this.

## A proper Editor

There are of course several good editors out there for Lua development, but we suggest using [Atom](https://atom.io/) or [Visual Studio Code](http://code.visualstudio.com/) since they have tons of good plugins available for Lua/WoW dev.

### Atom
 - [Language Lua WoW](https://atom.io/packages/language-lua-wow)
 - [Language ToC WoW](https://atom.io/packages/language-toc-wow)

### Visual Studio Code
 - [vscode-lua](https://marketplace.visualstudio.com/items?itemName=trixnz.vscode-lua)

## Installing a Linter
[Luacheck](https://github.com/luarocks/luacheck), which also serves as a static analyzer, is the Lua Linter to use and M33kAuras comes with a `.luacheckrc` config file that tells it what to look for and it will point out any mistakes you may make.

You can download a statically linked binary with all deps included from [here](https://github.com/mpeterv/luacheck/releases/download/0.22.1/luacheck.exe) and put it somewhere on your `PATH`.

### Getting a plugin for your editor

#### Atom
 - [Base Linter](https://atom.io/packages/linter)
 - Plugins:
 	- [Linter Luacheck](https://atom.io/packages/linter-luacheck)

#### Visual Studio Code
 - Base Linter: Not needed.
 - Plugins:
	 - For Luacheck: Not needed, comes with vscode-lua.