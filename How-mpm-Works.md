Without *literally* going into how every line of mpm works, here a gist of how everything goes:

1. mpm sees `clone` or `install` passes as a command line argument
2. mpm checks the AUR and Arch repositories to make sure the provided packages exists in either, and proceeds if successful.
3. mpm grabs the sources for the packages to be install. 
   1. If from the AUR, packages are clone from, well, the AUR. 
   2. If from the Arch repositories, packages are download in binary form from the [Arch Repository Archive](https://wiki.archlinux.org/title/Arch_Linux_Archive). The corresponding PKGBUILD is also downloaded, via [asp](https://github.com/archlinux/asp).
4. mpm now builds all packages into .deb archives, and pushes the built deb to an on-system repository.
   1. If the source is from the AUR, `makedeb` is ran.
   2. If the source is from the repositories, `makedeb --prebuilt` is ran.

5. mpm installs the packages.
   1. mpm updates the repository information with `dpkg-scanpackages`.
   2. mpm creates a temporary source list file at `/etc/apt/sources.list.d/mpm.list`.
   3. mpm run `apt update` on the repository to add package info to APT.
   4. mpm installs the built packages.
   5. mpm removes the source list file for the repository.
   6. mpm runs `apt update` to remove on-system repository info from APT.

---
When `mpm update` is ran, the following happens:

1. mpm reads the local database(/etc/mpm/sources.db) and makes sure all listed packages are currently installed.
   1. If packages are not installed, the afflicting entries are removed from the database.
2. mpm rereads the local database, and checks the local versions against the published versions at the AUR and Arch Repositories.
3. If packages can be updated, they are added to a queue. After all packages are checked, mpm outputs no updates are available, or the names of the packages that can be updated, followed by a yes/no prompt.
4. If updates are available and yes is chosen, the same functions used in `mpm install` are ran against the package update queue.

---
When `mpm search` is ran, the following happends:

1. mpm searches the AUR and Arch Repositories for the entered package.
2. mpm prints no results found, or the results of the search.