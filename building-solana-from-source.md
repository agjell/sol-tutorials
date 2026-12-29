# Building Agave from source

 1. [Introduction](#1-introduction)
 2. [Initial installation](#2-initial-installation)
 3. [Update an existing installation](#3-update-an-existing-installation)
 4. [All-in-one build command](#4-all-in-one-build-command) <- Use this for future builds/updates

## 1 Introduction

[Agave](https://github.com/anza-xyz/agave) is a Solana validator client developed by [Anza](https://www.anza.xyz/). Here I provide instructions for building and installing the Agave binaries for the first time ([section 2](#2-initial-installation)), in addition to performing updates on existing installations ([section 3](#3-update-an-existing-installation)). At the end I provide an all-in-one command to make future builds easier ([section 4](#4-all-in-one-build-command)).

The tutorial has been tested on a fresh install of Ubuntu 26.04.1 LTS. Please post an issue if something is not working.

## 2 Initial installation

### 2.1 Install packages

> [!IMPORTANT]
> Perform as user with root privileges

Before I can build from source I have to install some packages the build depends on. Installing them requires root privileges.

```bash
sudo apt update && sudo apt install -y \
  curl ca-certificates git jq build-essential pkg-config libclang-dev libudev-dev
```

### 2.2 Install build tools

> [!IMPORTANT]
> Perform as unprivileged user (for example "sol")

For the remaining commands I switch to an unprivileged user (without root access). I usually create the user "sol" to store and run the binaries, but you can name the user whatever you want. I do this by running `sudo adduser sol`. To switch to the user I run `su - sol`.

The next step is to install Rust:

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

The installer will provide information about the installation. Press **enter** to proceed.

To make the Agave build script able to find the Cargo binaries (Rust's build system and package manager), my terminal session needs to know where Cargo is. This is ensured through an environment variable, which is automatically added to `~/.profile` during the installation, and is loaded every time I log in. So I can either log out and back in again, or I can run this command:

```bash
source $HOME/.cargo/env
```

### 2.3 Build and install Agave for the first time

Now for the build. You should first check the officially recommended version in Discord for either [mainnet](https://discord.com/channels/428295358100013066/669406841830244375), [testnet](https://discord.com/channels/428295358100013066/594138785558691840) or [devnet](https://discord.com/channels/428295358100013066/749059399875690557). **Replace the version number in the commands below with the recommendation from Discord.**

I clone the source code of the version I want from GitHub into my home directory:

```bash
git clone https://github.com/anza-xyz/agave.git --depth 1 --branch v4.5.2 ~/agave-src-v4.5.2
```

Then I run the `cargo-install-all.sh` script to build and install Agave. I assign `~/.local/share/solana/install/releases/4.5.2` as my installation directory, to replicate the directory structure of the pre-built binaries.

```bash
bash ~/agave-src-v4.5.2/scripts/cargo-install-all.sh ~/.local/share/solana/install/releases/4.5.2
```

The script will automatically check for dependencies, and download any that are missing. The build process will take some time. When it's done it provides a PATH variable for the binaries. I ignore this, as I make a more useful one in the following step.

When installing the *pre-built* binaries, the installer automatically creates a symbolic link from the installation directory (`*/4.5.2`) to another directory (`*/active_release`). This link can be used in service files and environment variables, so these won't have to be amended on every Agave update. When building from source I have to create that link manually:

```bash
ln --symbolic ~/.local/share/solana/install/releases/4.5.2 ~/.local/share/solana/install/active_release
```

To make sure I can run the binaries from any directory I need to add a PATH variable to `~/.profile`. Note that I use the symbolic link from above here:

```bash
echo 'export PATH=~/.local/share/solana/install/active_release/bin:$PATH' >> ~/.profile
```

### 2.4 Finishing steps

At this point I usually log out and back in again (to reload `~/.profile`), and run a command to verify that the client is working:

```bash
solana --version
```

The system should respond with the version I just installed. If it doesn't, I retrace my steps and trouble-shoot. If everything is working as expected I delete the source directory:

```bash
rm -rf ~/agave-src-v4.5.2
```

Installation complete! The remaining configuration may be done with the help of my [setup tutorial](https://github.com/agjell/sol-tutorials/blob/master/setting-up-a-solana-devnet-validator.md#configure-solana).

## 3 Update an existing installation

> [!IMPORTANT]
> Perform as unprivileged user (for example "sol")

Updating an existing (self built) Agave installation largely follows the same procedure as the initial install. Below I will repeat the necessary steps from above, but spare you the explanations. For the sake of ease, you may also jump straight to the [all-in-one command](#4-all-in-one-build-command).

First I clone the new release (find the most recent one on [GitHub](https://github.com/anza-xyz/agave/releases)):

```bash
git clone https://github.com/anza-xyz/agave.git --depth 1 --branch v4.5.2 ~/agave-src-v4.5.2
```

Followed by the build and installation process:

```bash
bash ~/agave-src-v4.5.2/scripts/cargo-install-all.sh ~/.local/share/solana/install/releases/4.5.2
```

Next I replace the symbolic link, pointing it to the new installation. I need to use `--force` and `--no-dereference` to overwrite the old link:

```bash
ln --force --no-dereference --symbolic \
  ~/.local/share/solana/install/releases/4.5.2 ~/.local/share/solana/install/active_release
```

Then I run a command to verify that the client is working:

```bash
solana --version
```

If it replies with the updated version tag I delete the source files:

```bash
rm -rf ~/agave-src-v4.5.2
```

Update complete! After a few days of stable operation I delete the binaries from the previous build.

## 4 All-in-one build command

Lastly, I have combined all the necessary commands to build/update Agave into one. This command presumes I have already installed Rust and the required packages. Here I first define an environment variable "TAG" with the version I want to build. This version is then called by all the consecutive commands.

```bash
export TAG=v4.5.2 && \
git clone https://github.com/anza-xyz/agave.git --depth 1 --branch $TAG ~/agave-src-$TAG && \
  bash ~/agave-src-$TAG/scripts/cargo-install-all.sh ~/.local/share/solana/install/releases/$TAG && \
  ln --force --no-dereference --symbolic ~/.local/share/solana/install/releases/$TAG ~/.local/share/solana/install/active_release && \
  solana --version
```

If you are only building binaries for a validator you can append some flags to `cargo-install-all.sh`. By doing this the build process completes faster, because less binaries are built. Like this:

```bash
export TAG=v4.5.2 && \
git clone https://github.com/anza-xyz/agave.git --depth 1 --branch $TAG ~/agave-src-$TAG && \
  bash ~/agave-src-$TAG/scripts/cargo-install-all.sh \
    --no-build-dev-bins \
    --no-build-deprecated-bins \
    --no-build-platform-tools \
     ~/.local/share/solana/install/releases/$TAG && \
  ln --force --no-dereference --symbolic ~/.local/share/solana/install/releases/$TAG ~/.local/share/solana/install/active_release && \
  solana --version
```

That's it!
