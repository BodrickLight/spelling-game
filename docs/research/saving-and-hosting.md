# Saving progress and hosting the game

Research for [issue 5](https://github.com/bodricklight/spelling-game/issues/5), checked January 2027. Setting: one desktop PC, browser unknown.

## Short answer

- **Save in the browser with IndexedDB, and treat that as the working copy, not the only copy.** Browsers rarely delete data themselves; people clearing it is the more likely loss.
- **Ask for persistent storage, but do not rely on it.** It stops automatic clean-up. It does not stop someone clearing browsing data.
- **Keep a backup file outside the browser.** Export and import by button works in every browser. In Chrome and Edge the game can also write to a chosen folder automatically.
- **Host on GitHub Pages.** It is free for this public repo and its limits are far above our needs. Fix the address before real play starts, because saved data belongs to the address.
- **Prefer Chrome or Edge.** Installing the game as an app makes persistence and automatic backups smoother, but is not a backup.

## Findings

### Browser storage

| | localStorage | IndexedDB | Origin private file system |
| --- | --- | --- | --- |
| Holds | [Text only](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria) | [Large structured data](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria) | [Files, hidden from the user](https://developer.mozilla.org/en-US/docs/Web/API/File_System_API/Origin_private_file_system) |
| Limit | [5 MiB per origin](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria#web_storage) | Shared quota, below | Shared quota, below |
| Fit for us | Enough for a small save, but cannot hold recordings well or a backup-folder handle | Best fit | More than we need; not a backup |

- The shared quota is [60% of the disk in Chrome and Edge; in Firefox, the smaller of 10% of the disk or 10 GiB](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria#other_web_technologies) without persistence.
- Automatic eviction deletes [all of that origin's data, not part of it](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria#how_is_data_evicted). Copying the save between these stores is not a backup.
- IndexedDB transactions [may not complete if the browser shuts down](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API/Using_IndexedDB#warning_about_browser_shutdown). Save after each answer, never only on exit.

### When browsers delete data by themselves

- Storage is "best-effort" by default. Under low disk space, or when the browser's total allowance is exceeded, the [least recently used origins go first](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria#when_is_data_evicted).
- Chrome's own research found data is ["very rarely cleared automatically"; users clearing it is "far more common"](https://web.dev/articles/persistent-storage).
- Only Safari deletes proactively, after [seven days of browser use without interaction](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria#proactive_eviction), when cross-site tracking prevention is on.

### What `navigator.storage.persist()` guarantees

The standard says the browser [cannot clear persistent storage without involvement from the site or the user](https://storage.spec.whatwg.org/#persistence). It protects [localStorage, IndexedDB and the private file system alike](https://web.dev/articles/persistent-storage). It does not protect against the user, a failed disk or a deleted browser profile.

| Browser | How it is granted |
| --- | --- |
| Chrome | [No prompt. Granted to "important" sites, judged by engagement, bookmark, installation or notification permission; otherwise silently refused. Can be asked again.](https://web.dev/articles/persistent-storage) |
| Edge | [Decided automatically without a prompt, from the history of use](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria#does_browser-stored_data_persist). No Microsoft page confirming the exact rules was found. |
| Firefox | [Asks the user in a popup](https://web.dev/articles/persistent-storage) |

In the [Chromium 120 source](https://github.com/chromium/chromium/blob/120.0.6099.1/chrome/browser/storage/durable_storage_permission_context.cc), an installed site is granted straight away, others need to be in the browser's top ten important sites, and a site whose data is set to clear on exit is not granted it. That version is old and may have changed.

So: ask at the first meaningful save, check `persisted()` at each start, ask again if refused, and show the result on a grown-up's screen.

### Backup options

| Option | Chrome, Edge | Firefox | Safari |
| --- | --- | --- | --- |
| Export by [download link](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/a#download) and import by file chooser | Yes | Yes | Yes |
| Write to a [chosen file](https://developer.mozilla.org/en-US/docs/Web/API/Window/showSaveFilePicker#browser_compatibility) or folder automatically | Yes, since version 86 | No | No |

- Firefox support is unlikely soon: [Mozilla's position on this feature is negative](https://github.com/mozilla/standards-positions/issues/154).
- First use needs [a click and a picker](https://developer.mozilla.org/en-US/docs/Web/API/Window/showSaveFilePicker#security). The game can then keep the file handle [in IndexedDB](https://developer.chrome.com/blog/persistent-permissions-for-the-file-system-access-api) for later visits.
- Since Chrome 122 a returning user can choose ["Allow on every visit"; installed apps keep permission without that extra prompt](https://developer.chrome.com/blog/persistent-permissions-for-the-file-system-access-api). Edge shares the engine, but the same behaviour there is an assumption to test.
- Clearing browsing data [removes the stored handle but not the backup file](https://wicg.github.io/file-system-access/#privacy-tracking), so the game needs a "restore from file" button on its first screen.
- A folder allows several dated copies, so one bad save cannot overwrite the only good one. If the folder is also synced or copied elsewhere, it covers disk failure too.

### What loses data

| Event | Browser save | Backup file |
| --- | --- | --- |
| Clearing "cookies and other site data" ([Chrome](https://support.google.com/chrome/answer/2392709?co=GENIE.Platform%3DDesktop)), or the same on [every close (Edge)](https://support.microsoft.com/en-us/edge/manage-cookies-in-microsoft-edge-view-allow-block-delete-and-use) | Lost, even if persistent | Safe |
| Private window | [Usually deleted when it closes](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria#private_browsing) | Safe if exported |
| Different browser or browser profile | Not visible there; still in the old one | Restores it |
| Address changes to a new origin | Not visible there | Restores it |
| Disk failure or PC replaced | Lost | Safe only if copied off the PC |
| Bug in a game update | May be damaged | Restores it |

An [origin](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria#how_do_browsers_separate_data_from_different_websites) is the scheme, hostname and port. The path does not count. For GitHub Pages that means:

- **Renaming the repo** keeps the origin, so the data survives, but [the old link is not redirected](https://docs.github.com/en/repositories/creating-and-managing-repositories/renaming-a-repository).
- **Changing the account name, moving the repo to another owner, changing host, or adding a custom domain** changes the origin. The save appears empty. Export first, then import at the new address.
- Giving the account's *user site* a custom domain [moves every project site without its own domain](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/about-custom-domains-and-github-pages#using-a-custom-domain-across-multiple-repositories) too.

### GitHub Pages

- [Free for public repositories](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages).
- [Limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits): site up to 1 GB; soft limits of 100 GB traffic a month and 10 builds an hour.
- GitHub [logs visitors' IP addresses](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages#data-collection) for security.
- The site is public. Progress stays on the PC, but anything committed does not. Backups and the grown-up's added words must never go into the repo.

**Sharing an origin.** A project site lives at [`<owner>.github.io/<repo>`](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages#types-of-github-pages-sites), so all the owner's project sites share one origin. It follows that they:

- can read, overwrite or delete each other's saves, as [separation is by origin](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Same-origin_policy#cross-origin_data_storage_access);
- share the localStorage limit, and are cleared together.

Other GitHub users' sites are on different hostnames and cannot touch it. With only trusted projects under the account, the practical risk is a name clash or careless clearing. Use a specific database name, such as `spelling-game`, and never clear all storage. For real isolation without cost, publish from a free GitHub organisation used only for this game.

### Does installing it change anything?

Mostly convenience. It:

- helps persistence be granted in Chrome, and smooths folder permission (both above);
- gives a desktop icon, so the same browser and address are always used;
- does **not** create a safe separate store. Google's help offers ["Also delete data from Chrome"](https://support.google.com/chrome/answer/9658361?co=GENIE.Platform%3DDesktop) when uninstalling, so leave that unticked. Plan as if clearing browser data wipes the installed game too;
- does [not share data between copies installed from different browsers](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/Installing).

Firefox 143 and later on Windows has its own [web apps](https://support.mozilla.org/en-US/kb/web-apps-firefox-windows), which [use the same profile](https://firefox-source-docs.mozilla.org/browser/components/taskbartabs/docs/index.html) as normal tabs.

## Options compared

### Saving

| Option | Effort | After data is cleared | Relies on memory |
| --- | --- | --- | --- |
| Browser only | Lowest | All lost | No |
| Plus export button | Low | Back to last export | Yes |
| **Plus automatic folder backup** | Medium | Back to last backup | No, in Chrome and Edge |

### Hosting

| Host | Free limits | Origin | Notes |
| --- | --- | --- | --- |
| **GitHub Pages** | 1 GB site, 100 GB a month | Shared by the owner's projects | Already where the code is |
| Cloudflare Pages | [500 builds a month, 20,000 files, 25 MiB a file](https://developers.cloudflare.com/pages/platform/limits/) | [Own `pages.dev` address](https://developers.cloudflare.com/pages/configuration/preview-deployments/) | Another account; good fallback |
| Netlify | [300 credits a month; sites pause when used up](https://docs.netlify.com/manage/accounts-and-billing/billing/billing-for-credit-based-plans/credit-based-pricing-plans/) | Own address | A busy build month could pause the game |

## Recommendation

1. Store the save in IndexedDB, written after every answer, with a version number and the last few good copies.
2. Call `persist()` at the first real save and show its status to the grown-up.
3. Put Export and Restore buttons in the first playable version, and show the date of the last backup. Check an imported file before replacing anything.
4. Add automatic backup to a chosen folder in Chrome and Edge, keeping several dated copies. In Firefox, offer a gentle end-of-week export reminder to the grown-up.
5. Publish on GitHub Pages, as an installable site. Settle the owner, and any custom domain, before the player starts for real.

## Open questions

- Which browser does the PC use, and does anything on it clear browsing data on exit (a setting or a clean-up tool)?
- Will other projects be published from the same GitHub account? If so, is a dedicated organisation worthwhile?
- Is there a synced or regularly copied folder on the PC for backups?
- To test on the actual PC: whether `persist()` is granted, and whether folder permission lasts across restarts, especially in Edge.

## How this was checked

MDN, GitHub, WHATWG, web.dev, Cloudflare and Firefox source documentation was read from its public source repositories, as the published sites were unreachable from the research environment; links go to the published pages. The Chrome blog, Google, Microsoft and Mozilla help pages, the Mozilla standards position and Netlify's pricing were seen only through search results, so recheck those before depending on exact wording. Statements without a link are inferences.
