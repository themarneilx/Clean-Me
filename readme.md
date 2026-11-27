# clean-me

I made this Bash script for my Arch Linux computer to clear old cache files and free up disk space. It keeps installed programs, browser profiles, saved logins, keyrings, and app settings intact.

## Run it

From the parent directory, run the preview first.

```sh
./clean-me/clean-me --dry-run
```

Open the menu as your regular user.

```sh
./clean-me/clean-me
```

Use the Up and Down arrows or Page Up and Page Down to scroll. Press Enter to open the selected action, type a name or number to filter the list, or press Esc to exit. The title shows used and available space on the filesystem that holds your home directory.

The interactive menu uses `fzf`, which is installed on this computer. The script uses the numbered menu when `fzf` is unavailable or input is piped in.

Each cleanup shows what it can remove before asking for confirmation. Press Enter at the confirmation prompt to cancel. The script can ask for sudo after you approve system package archive or journal cleanup.

## Clean my local cache

On this computer, the default cache directory is `/home/marneilx/.cache/`. An absolute `XDG_CACHE_HOME` overrides that default. The script skips user cache targets outside the home directory.

- **5** removes generated thumbnails, font indexes, and individual Mesa shader files that were last accessed and modified at least 30 days ago. Games may need to recompile some shaders the next time they run.

The cleanup targets specific file types and skips symlinked or mounted cache paths. Browser and other app cache folders can appear in the disk-usage report. Their profiles, cookies, sessions, and offline data stay intact.

## Check disk space

- **10** shows disk use by folder under the cache directory.
- **11** shows total, used, and available space for mounted local filesystems such as `/` and `/boot`, with a usage bar for each filesystem.

Both reports are read-only.

## Other menu options

| Option | What it does |
| --- | --- |
| **1** | Runs routine cleanup for old desktop caches, old npm debug logs, and yay and pacman archives. This is what `--dry-run` previews. |
| **2–3** | Clear npm or pip downloads. npm keeps the npx cache, and pip keeps installed Python packages. Future installs may need to download the packages again. |
| **4, 8** | Prune yay or pacman package archives and keep up to the three newest cached versions per package in each cache directory. yay keeps build files and source directories. |
| **6** | Remove npm debug logs last accessed and modified at least 30 days ago. |
| **7** | Remove old Gradle build outputs from the local build cache. Gradle distributions, JDKs, and downloaded dependencies stay intact. |
| **9** | Remove archived system journal files older than 30 days. Active journals are preserved. |
| **12, 13** | Clear every eligible cached version from yay or pacman. Installed packages and yay build files stay in place. |

The package archive options use `paccache` from `pacman-contrib`. yay is checked under the user cache directory, and pacman uses its configured cache directories. npm defaults to `~/.npm` and respects `npm_config_cache` or `NPM_CONFIG_CACHE`. pip defaults to the `pip` folder in the user cache and respects `PIP_CACHE_DIR`. Gradle defaults to `~/.gradle` and respects `GRADLE_USER_HOME`.

The keep-0 options require their own confirmation and clear the local copies used for offline reinstalls and downgrades. Routine cleanup still keeps up to three versions.

## References

- [Arch paccache manual](https://man.archlinux.org/man/paccache.8)
- [fzf keyboard controls](https://github.com/junegunn/fzf#using-the-finder)
- [Fontconfig cache files](https://fontconfig.pages.freedesktop.org/fontconfig/fontconfig-user.html)
- [Mesa shader cache settings](https://docs.mesa3d.org/envvars.html)
- [systemd journalctl manual](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html)
