# Changelog

All notable changes to this plugin are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.9] — 2026-12-31

### Changed

- **HTTP 路由显式声明准入策略 `auth: 'required'`。** 之前注册路由时没有声明路由准入，
  只靠插件自己检查 Host/Origin，这正是插件市场目录里"未接入 DSH 路由准入"提示所指的问题。
  现在路由对象显式带上 `auth: 'required'`，请求由 DSH 自己的 `webserver/authorize`
  在分发前判定（需要已登录的 owner 身份）；插件自己的 Content-Type / Origin / POST / nonce
  校验保持不变，作为第二道防线。`auth: 'required'` 是 DSH 0.2.3 起 `WebRoute` 支持的
  准入字段（未声明时默认也是 `required`，但隐式默认没有声明可读性）。
- `dsh.engines.dsh` 从 `>=0.2.0-rc.1 <0.5.0` 收窄为 `>=0.2.3 <0.5.0`：路由准入在
  0.2.3 起才由宿主路由层面执行，低于 0.2.3 的 DSH 不会应用 `WebRoute.auth`。
- README 实测版本更新为 DSH 桌面端 0.4.0-rc.1（原为 0.2.0-rc.2）。

### Fixed

- 对齐 DSH 0.3.0+ 的侧边栏账号行：账号按钮左对齐、电源按钮右对齐，二者同一行；
  通过限制账号按钮让其让出宽度，而不是另起一行（0.1.7 起）。

## [0.1.7] — 2026-12-29

### Changed

- 账号按钮左对齐、电源按钮右对齐（行内 `justify-content:flex-start` + 触发器容器
  `justify-content:flex-end`）。

## [0.1.6] — 2026-12-29

### Fixed

- 电源按钮改回与账号按钮同一行：把 `.settingsArea` 内 `display:contents` 的包装层作为
  宿主行并设为 flex，账号按钮 `flex:1 1 auto` 让出宽度，按钮固定在右侧。

## [0.1.4] — 2026-12-29

### Changed

- 按钮改为挂在侧边栏页脚列 `div.footArea` 下作为独立一行（后于 0.1.6 被同方案取代）。
- 按钮放大：命中区 38px（窄栏 40px）、图标 20px、主文字色，并加常显浅底。

## [0.1.2] — 2026-12-29

### Added

- 本仓库成为 WovenJunct/dsh-plugin-power-button 的维护分支，修复 DSH 0.3/0.4 上按钮
  不显示的问题；repository/homepage 指向本仓库。

## [0.1.3] — 2026-12-29

### Fixed

- **DSH 0.3.x / 0.4.x 上按钮被挤到账号行外、只剩一条灰边。** 根因是 shell 结构变了：
  0.2.x 把 `data-slot="sidebar.settings"` 直接打在那一行上（它本身是 flex 行），而 0.3.0
  起外壳渲染的是 `div.settingsArea`（块级盒子），`data-slot` 属性落到它内部的包装层上，
  该包装层唯一的孩子是整行宽的账号按钮。插件原来把按钮 append 进这个包装层，结果变成
  **嵌套在账号按钮内部**，被行宽裁切成一条竖线（实测账号按钮 `x=171,w=306` 而按钮在
  `x=479`，完全落在行外）。
  现在改为：优先用 `.settingsArea` 祖先作为宿主行，把该行变成 flex 行、让账号按钮
  `flex:1 1 auto` 让出宽度，按钮作为兄弟节点排在右侧；并用 MutationObserver 在宿主每次
  重渲染后重新断言布局（React 会重写它拥有的行内样式，一次性写入会被覆盖）。
  实测修复后账号按钮 `171..429`、电源按钮 `431..479`，同一行并排，菜单正常弹出。

## [0.1.2] — 2026-12-29

### Changed

- **按钮变得明显可见。** 原来的触发按钮是 32×32 命中区里画一个 16px 的图标，用
  `labelSecondary` 半透明次要色、无底色，在侧边栏账号行右侧看起来只是一个小灰点，不仔细看
  根本发现不了。现在：命中区增大到 38×38（窄栏 40×40，与账号行等高），图标放大到 20px，
  颜色改为 `labelPrimary`，并保留一层 `borderL1` 常显浅底，悬停时再叠加 hover 底色。
- `dsh.engines.dsh` 放宽为 `>=0.2.0-rc.1 <0.5.0`，明确覆盖 DSH 0.3.x / 0.4.x。

### Verified

- DSH 0.4.0-rc.1 实测：`sidebar.footer.action` 与 `shell.overlay` 两个 slot 均正常占用，
  `placement=account-row (slot-attr)`（`data-slot="sidebar.settings"` 锚点在 0.4.0 仍然存在），
  菜单「关机 / 重新启动」两项齐全可点，宿主路由正常应答。
- 改动后实测命中区 40→48px（含外边距测量），按钮仍位于账号按钮右侧。

## [0.1.1] — 2026-10-03

### Fixed

- **「重新启动」在关机后不会把 DSH 拉起来。** The relaunch inherited the helper's own
  `ELECTRON_RUN_AS_NODE=1`: the helper *is* a Node script, and a plain `spawn` hands that variable
  to the application, which then starts in **Node mode**, finds no script, and exits in ~60 ms —
  no window, no web port, and no error (measured on the machine this was built against: 63 ms with
  the marker, 562 ms without it, the latter being a real boot stopped by the single-instance lock).
  The launched app now gets a cleaned environment plus its own working directory, and an
  early-death detector reports it; a launch that dies at once is retried once through
  `explorer.exe`, which starts it the way a double-click does (Explorer's environment, outside
  this process's job). The verification window was raised from 20 s to 45 s for headroom: a warm
  restart was measured at about 5 s and the first one after a while takes considerably longer.
- **A false-positive relaunch report.** Verification watched the port alone, so starting DSH
  manually inside the window made the helper claim success. It now also watches the process it
  started and reports `the launched application exited immediately` or `not listening within N s`
  rather than a success it did not cause.
- The log now says which launch route worked (`(via spawn)` / `(via explorer)`).

## [0.1.0] — 2026-10-03

First release. Verified against DSH desktop `0.2.0-rc.2` on Windows.

### Added

- **Power button at the right of the sidebar account button.** The browser half registers into
  the `sidebar.footer.action` slot and, when the shell's `[data-slot="sidebar.settings"]` row
  anchor exists, portals the button into that row with `createPortal` so it shares the row with
  the account button and takes its right-hand end. Missing anchor ⇒ the button degrades to the
  footer action row instead of disappearing.
- **Two-item menu, nothing else**: 关机 / Shut down and 重新启动 / Restart, each with one line of
  explanation, in `shell.overlay`.
- **Real shutdown**: the host half terminates the Electron shell (the only way to avoid the
  Windows "hide to tray" behaviour of a window close), which also ends the Cordis host child and
  therefore the whole desktop application, tray icon included.
- **Restart**: a detached helper waits for the web port to be released and then starts the
  application again, so the new instance never hits the "another DSH instance" refusal.
- **Confirmation only when it matters**: the host mirrors the shipped quit inspection (running
  agents, queued inbox messages, running/stopping jobs) and the dialog only appears when stopping
  now would interrupt work.
- **Best-effort session flush** before the process tree is torn down.
- **Graceful degradation**: unsupported platforms and `dsh web` hide the button and make the route
  refuse with an explanation instead of failing.
- **Diagnostics**: `%USERPROFILE%\.dsh\dsh-plugin-power-button.log` records the helper's steps,
  browser-side traces, and every accepted/refused request.
- **Self-test**: `node verify/verify.mjs` — no DSH required, and no process is ever started or
  terminated (the helper sequence is driven entirely through injected fakes).

### Hardened after an independent adversarial review

The first complete revision was reviewed against the installed 0.2.0-rc.2 sources. These are the
changes that came out of it; the review's own two "do not re-report" items (the confirm dialog that
captured `mousedown` before `click`, and the portal that overflowed the row) had already been fixed
by then.

- **The route is no longer callable by anything that can reach loopback.** It previously accepted a
  bare POST, so a cross-site page (a CORS-simple `text/plain` request needs no preflight) or any
  local process could terminate DSH. It now requires `application/json`, refuses a foreign
  `http(s)` `Origin`, and requires a **per-boot nonce** injected into the page's HTML through
  `webserver/index-inject`'s `global` row — the same channel that delivers `window.__DSH_BOOT__`.
- **The helper is a Node script instead of encoded PowerShell.** `powershell -ExecutionPolicy
  Bypass -EncodedCommand …` is a malware signature that endpoint protection may block, which turned
  "shut down" into "nothing happens, forever". `src/helper.mjs` runs on the same executable with
  `ELECTRON_RUN_AS_NODE=1`; it has no shell dependency, and the self-test now asserts that.
- **The confirmation is as strict as the shipped one.** The armed-reminder probe
  (`workspace/session-activity`) was missing, and an unavailable inspection silently counted as
  "idle". Now reminders are counted, and an inspection that cannot be completed reports
  `activeTasks: true` with `unknown: true`, so the dialog asks — matching the shell's own rule.
- **A stuck dependency can no longer hang the action.** The pre-shutdown session flush now runs
  under a 2 s deadline, and the flush is genuinely best-effort as documented.
- **The `pending` guard is atomic.** It was checked before an `await` and assigned after it, so two
  concurrent requests could arm two helpers; it is now claimed synchronously and released on every
  failure path.
- **A failed helper releases the claim.** An asynchronous spawn failure (or a helper that never
  finishes) previously left the button permanently refusing with an undismissable "shutting down"
  notice. The spawn now takes an `onFailure` hook, the client's notice has a 20 s timeout, and the
  host has a watchdog.
- **A dismissed menu can no longer quit the app.** `choose()` captured the session before awaiting
  the host and now aborts if the menu was dismissed in the meantime.
- **Restart is verified.** The helper waits for the port to be free, relaunches only then (a
  relaunch over a live port would just meet the shell's single-instance lock), and waits for the
  port to come back — logging `relaunch verified` or an explicit `FAILED`.
- **The locale snapshot is read correctly.** `getLocale()` returns `{ active, locales, revision }`;
  the previous `id`/`locale` probes never matched, so the dictionary always fell back to the browser
  language. The dictionary is also registered inside `ctx.effect` now.
- **Accessibility**: the confirmation dialog takes focus, and the trigger reports `aria-expanded`.
- **The button no longer latches hidden** on a transient `describe` failure; it retries twice.
- **The DOM observer is cheap in steady state** (no `document.querySelector` per mutation, and the
  layout probe reports once per page instead of on every mount), so a streaming conversation cannot
  make it a hot path.
- **Fixed a real bug the new tests caught**: `unref()`'d timers in the helper and in the flush
  deadline could let a process with nothing else pending exit early — the helper could have died
  between two port probes.
- **Docs corrected**: the Windows collapsed sidebar hides the whole footer (the button does not
  "follow the account button into its centred layout"), shutdown terminates the shell plus the host
  rather than "the whole process tree", restart is verified rather than guaranteed, and the
  remaining trade-offs (PID-reuse window, dependency on shell internals, interrupted replies) are
  now stated in the README instead of omitted.

### Notes

- **The row needed three CSS overrides, not one.** Measured in the running shell (0.2.0-rc.2), the
  account row's occupant is an inner `triggerRow` wrapper with `flex: 0 0 auto`,
  `min-width: auto` and `margin: 0 -2px`. Making the row a flex container alone left the account
  button unshrinkable, so the new button landed **on top of it** (logged as
  `beside=false`); cancelling the negative margin alone was not enough either. The shipped rule
  lets the existing occupant shrink, keeps the new button at its natural size, and zeroes the
  horizontal margins — verified live as
  `layout trigger=32x32@223,971 row=243x52@12 account=211x44@12 beside=true`.
- **Detached-helper survival was measured, not assumed.** A `detached` child does not die with its
  terminated parent unless the parent owns a `KILL_ON_JOB_CLOSE` job; the shell, the host and
  unrelated desktop apps (Explorer, the security-centre tray, OneNote) all share one
  **session-level** job that neither DSH nor the shell owns, so that job never fires on the shell's
  death.
- Shutdown is necessarily abrupt at the window level, so an in-flight reply is interrupted. This
  is documented in the README along with the reason no graceful IPC request exists.
- The plugin never sends a custom message over the shell↔host IPC channel (that channel's
  whitelist is strict and an unknown message makes the shell kill the host), and it imports no
  Harness Client package. Both invariants are asserted by the self-test.
