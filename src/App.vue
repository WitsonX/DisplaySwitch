<template>
  <div class="panel" :class="{ single: isSingle }">
    <header class="panel-header">
      <template v-if="view === 'settings'">
        <button class="back-btn" @click="view = 'main'">
          <svg
            width="12"
            height="12"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="2.6"
            stroke-linecap="round"
            stroke-linejoin="round"
          >
            <path d="M15 18l-6-6 6-6" />
          </svg>
          {{ $t('back') }}
        </button>
        <div class="title title-sub">{{ $t('settings') }}</div>
        <span class="head-spacer" />
      </template>
      <template v-else>
        <div class="title">
          <img class="title-icon" :src="appIcon" :alt="$t('appName')" />
          <span>{{ $t('appName') }}</span>
          <span v-if="!isEnglish" class="title-en">DisplaySwitch</span>
        </div>
        <span class="head-spacer" />
        <span v-if="statusText" class="status-pill">{{ statusText }}</span>
        <button class="gear-btn" :title="$t('settings')" @click="view = 'settings'">
          <svg
            width="15"
            height="15"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="1.8"
            stroke-linecap="round"
            stroke-linejoin="round"
          >
            <circle cx="12" cy="12" r="3" />
            <path
              d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 1 1-2.83 2.83l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 1 1-4 0v-.09a1.65 1.65 0 0 0-1-1.51 1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 1 1-2.83-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 1 1 0-4h.09a1.65 1.65 0 0 0 1.51-1 1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 1 1 2.83-2.83l.06.06a1.65 1.65 0 0 0 1.82.33h.09a1.65 1.65 0 0 0 1-1.51V3a2 2 0 1 1 4 0v.09a1.65 1.65 0 0 0 1 1.51h.09a1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 1 1 2.83 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82v.09a1.65 1.65 0 0 0 1.51 1H21a2 2 0 1 1 0 4h-.09a1.65 1.65 0 0 0-1.51 1z"
            />
          </svg>
        </button>
      </template>
      <button class="close-btn" :title="$t('close')" @click="closePanel">✕</button>
    </header>

    <SettingsPanel
      v-if="view === 'settings'"
      :presets="describedPresets"
      :present="presentIds"
      :pin-favorites="pinFavorites"
      :preset-first="presetFirst"
      :autostart="autostart"
      :lang-pref="langPref"
      :hotkey="hotkey"
      @delete="removePreset"
      @rename="renamePreset"
      @reorder="reorderPresets"
      @set-pin="setPin"
      @set-preset-first="changePresetFirst"
      @set-autostart="changeAutostart"
      @set-lang="changeLang"
      @set-hotkey="changeHotkey"
      @open-url="openUrl"
      @quit="quitApp"
    />

    <div v-else-if="error" class="error-box">
      <p class="error-text">{{ error }}</p>
      <button class="retry-btn" @click="load">{{ $t('retry') }}</button>
    </div>

    <div v-else class="panel-body" :class="{ single: isSingle, 'preset-first': presetFirstLayout }">
      <div class="cols">
        <div class="col col-left">
          <div class="section-label label-displays">
            {{ $t('titleDisplays') }}
            <button
              class="sys-btn"
              :aria-label="$t('sysDisplaysTip')"
              @click="openSystemDisplays"
            >
              <svg
                width="11"
                height="11"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
                stroke-linecap="round"
                stroke-linejoin="round"
              >
                <path d="M14 4h6v6" />
                <path d="M20 4l-8 8" />
                <path d="M18 14v4a2 2 0 0 1-2 2H6a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h4" />
              </svg>
            </button>
            <!-- 自绘而不是原生 title：title 跟鼠标位置走、冒得不稳定，开「显示器」这种
                 低频入口需要位置固定的稳定提示；视觉上沿用 .preset-tip 那套深色气泡 -->
            <span class="sys-tip">{{ $t('sysDisplaysTip') }}</span>
          </div>
          <DisplayList
            :displays="enriched"
            :selected-id="isSingle ? '' : selectedId"
            :show-role="!isSingle"
            @select="selectedId = $event"
            @role-change="setRole"
          />
        </div>
        <div v-if="!isSingle" class="col col-right">
          <div class="section-label">{{ $t('titleResolutions') }}</div>
          <ResolutionPanel
            :display="selectedDisplay"
            :favorites="favList(selectedDisplay)"
            :pin="pinFavorites"
            @res-select="applyRes"
            @toggle-fav="toggleFav(selectedDisplay, $event)"
          />
        </div>
      </div>

      <template v-if="isSingle && displays.length === 1">
        <div class="section-label single-label">{{ $t('titleResolutions') }}</div>
        <ResolutionPanel
          :display="enriched[0]"
          :show-head="false"
          :favorites="favList(enriched[0])"
          :pin="pinFavorites"
          @res-select="applyRes"
          @toggle-fav="toggleFav(enriched[0], $event)"
        />
      </template>

      <div class="preset-area">
        <div class="section-label preset-label" :class="{ quiet: cmdHeld }">
          {{ $t('titlePresets') }}
        </div>
        <div v-if="saving" class="save-box">
          <input
            ref="saveInput"
            :value="newPresetName"
            class="save-input"
            :placeholder="$t('presetPlaceholder')"
            @input="newPresetName = $event.target.value"
            @keyup.enter="savePreset"
            @keyup.esc="cancelSave"
          />
          <button class="save-ok" @click="savePreset">{{ $t('save') }}</button>
          <button class="save-cancel" @click="cancelSave">{{ $t('cancel') }}</button>
        </div>
        <div v-else class="preset-bar">
          <button
            v-for="(p, i) in presets"
            :key="p.name"
            class="preset-pill"
            @click="applyPreset(p)"
            @mouseenter="showTip(p.desc, $event, i)"
            @mouseleave="hideTip"
            @focus="showTip(p.desc, $event, i)"
            @blur="hideTip"
          >
            {{ p.name }}<span v-if="i < 9 && cmdHeld" class="pill-kbd">⌘{{ i + 1 }}</span>
          </button>
          <button
            class="preset-pill preset-save"
            @click="toggleSave"
            @mouseenter="showTip($t('savePresetTip'), $event)"
            @mouseleave="hideTip"
            @focus="showTip($t('savePresetTip'), $event)"
            @blur="hideTip"
            >{{ $t('savePresetBtn') }}</button
          >
          <div
            v-if="tip && !cmdHeld"
            ref="tip"
            class="preset-tip"
            :style="{ left: tip.left + 'px' }"
          >
            {{ tip.desc }}<span v-if="tip.kbd" class="tip-kbd"> · {{ tip.kbd }}</span>
          </div>
        </div>
        <div v-if="isMock" class="mock-note">{{ $t('mockNote') }}</div>
      </div>
    </div>

    <div v-if="quickFooter" class="quick-footer">
      <template v-if="countdown > 0">
        <button class="quick-btn" @click="stopCountdown">{{ $t('stayPanel') }}</button>
        <button class="quick-btn quick-quit" @click="quitApp">
          {{ $t('autoQuitIn', { n: countdown }) }}
        </button>
      </template>
      <span v-else class="quick-hint">{{ $t('quickSwitchHint') }}</span>
    </div>

    <transition name="kbd-fade">
      <div v-if="cmdHeld" class="kbd-tip">{{ $t('quitHint') }}</div>
    </transition>

    <Toast v-if="toast" :message="toast" :raised="quickFooter" />
  </div>
</template>

<script>
import DisplayList from './components/DisplayList.vue'
import ResolutionPanel from './components/ResolutionPanel.vue'
import SettingsPanel from './components/SettingsPanel.vue'
import Toast from './components/Toast.vue'
import * as api from './api'
import appIcon from './assets/app-icon.png'
import { i18n, t, shortName, setLangPref } from './i18n'

// 快速切换倒数：带参启动当刻就开数 5 秒，选好场景并应用成功后再重置成 3 秒
const QUICK_LAUNCH_SECONDS = 5
const QUICK_APPLY_SECONDS = 3

export default {
  name: 'App',
  components: { DisplayList, ResolutionPanel, SettingsPanel, Toast },
  data() {
    return {
      isMock: !api.isTauri,
      appIcon,
      view: 'main',
      displays: [],
      selectedId: '',
      allPresets: [],
      presetOrder: [],
      favorites: {},
      pinFavorites: true,
      presetFirst: false,
      quickSwitch: false,
      // 一次切换没落地之前，后面的点击和按键直接丢（pushDraft / applyPreset 共用）
      switching: false,
      countdown: 0,
      countdownTimer: null,
      autostart: false,
      // 显示/隐藏主面板的全局快捷键，形如 "Command+Shift+D"；空串表示未设置（默认）
      hotkey: '',
      saving: false,
      newPresetName: '',
      toast: null,
      toastTimer: null,
      tip: null,
      // 按住了 ⌘：浮出「⌘Q 退出」提示
      cmdHeld: false,
      error: null
    }
  },
  computed: {
    langPref() {
      return i18n.pref
    },
    isEnglish() {
      return i18n.lang === 'en'
    },
    isSingle() {
      return this.displays.length <= 1
    },
    // 快速切换会话里无视用户开关，强制预设场景优先布局
    presetFirstLayout() {
      return this.presetFirst || this.quickSwitch
    },
    quickFooter() {
      return this.quickSwitch && this.view === 'main'
    },
    presentIds() {
      return this.displays.map((d) => d.id)
    },
    // 拖过的顺序在前，没进过顺序表的（刚存的方案）保持读盘顺序跟在后面
    orderedPresets() {
      const rank = (name, i) => {
        const k = this.presetOrder.indexOf(name)
        return k < 0 ? this.presetOrder.length + i : k
      }
      return this.allPresets
        .map((p, i) => ({ p, k: rank(p.name, i) }))
        .sort((a, b) => a.k - b.k)
        .map((x) => x.p)
    },
    // 预设描述每次渲染现算，切换语言后不用重新读盘就能跟着变
    describedPresets() {
      return this.orderedPresets.map((p) => ({ ...p, desc: this.descOf(p.config) }))
    },
    presets() {
      const present = new Set(this.presentIds)
      // 方案记录的显示器没全插上就不出现，避免应用出半套配置
      return this.describedPresets.filter((p) =>
        p.config.displays.every((d) => present.has(d.ctx_id))
      )
    },
    letterMap() {
      const letters = {}
      let next = 65
      for (const d of this.displays) {
        if (!d.mirrorOf) letters[d.id] = String.fromCharCode(next++)
      }
      for (const d of this.displays) {
        if (d.mirrorOf) letters[d.id] = letters[d.mirrorOf] || '?'
      }
      return letters
    },
    enriched() {
      const letters = this.letterMap
      return this.displays.map((d) => {
        const role = d.mirrorOf ? 'mirror' : d.main ? 'main' : 'extend'
        const target = d.mirrorOf ? this.displays.find((x) => x.id === d.mirrorOf) : null
        const subText =
          role === 'mirror' && target
            ? t('follows', { name: shortName(target.name), res: pretty(target.current) })
            : `${pretty(d.current)}${d.hz ? ` · ${d.hz}Hz` : ''}`
        return {
          ...d,
          role,
          roleOptions: this.roleOptionsFor(d),
          letter: letters[d.id],
          subText,
          mirrorTargetName: target ? shortName(target.name) : '',
          mirrorTargetRes: target ? target.current : ''
        }
      })
    },
    selectedDisplay() {
      return this.enriched.find((d) => d.id === this.selectedId) || this.enriched[0] || null
    },
    statusText() {
      // 单屏时信息价值低，直接不显示状态胶囊
      if (this.displays.length <= 1) return ''
      const main = this.displays.find((d) => d.main) || this.displays[0]
      const mirrors = this.displays.filter((d) => d.mirrorOf).length
      const base = t('statusMulti', { count: this.displays.length, name: shortName(main.name) })
      return mirrors ? base + t('statusMirrors', { n: mirrors }) : base
    }
  },
  watch: {
    // 每次进设置都回读一次：用户可能手动删了 LaunchAgent，界面要如实显示
    view(v) {
      if (v === 'settings') this.refreshAutostart()
    }
  },
  mounted() {
    this.load()
    window.addEventListener('keydown', this.onKeydown)
    window.addEventListener('keyup', this.onKeyup)
    // 掉焦点时 keyup 不会补发（比如按着 ⌘ 切了 App），靠 blur 收尾
    window.addEventListener('blur', this.onWindowBlur)
    if (api.isTauri) {
      // 冷启动带 -quick-switch / -qs：后端已弹窗，这里消费标志进入快速切换形态
      api.quickSwitchLaunched().then((qs) => {
        if (qs) this.enterQuickSwitch()
      })
      import('@tauri-apps/api/event').then(({ listen }) => {
        listen('displays-changed', () => this.load())
        listen('tray-view', (e) => {
          this.view = e.payload === 'settings' ? 'settings' : 'main'
        })
      })
      import('@tauri-apps/api/window').then(({ getCurrentWindow }) => {
        getCurrentWindow().onFocusChanged(({ payload: focused }) => {
          if (focused) this.load()
        })
      })
    }
  },
  methods: {
    roleOptionsFor(d) {
      const opts = [{ value: 'main', label: t('roleMain') }]
      for (const o of this.displays) {
        if (o.id === d.id || o.mirrorOf) continue
        opts.push({
          value: `mirror:${o.id}`,
          label: t('mirrorWith', { name: shortName(o.name), letter: this.letterMap[o.id] })
        })
      }
      opts.push({ value: 'extend', label: t('roleExtend') })
      return opts
    },
    async load() {
      this.error = null
      try {
        // 先取设置：语言决定显示器通用名和档位标签，读状态前必须定下来
        this.applySettings(await api.getSettings())
        const state = await api.getState()
        this.displays = state.displays
        if (!this.displays.some((d) => d.id === this.selectedId)) {
          const main = this.displays.find((d) => d.main)
          this.selectedId = main ? main.id : (this.displays[0] && this.displays[0].id) || ''
        }
        this.allPresets = (await api.listPresets()).map((p) => ({ name: p.name, config: p.config }))
      } catch (e) {
        this.error = t('loadError', { e })
      }
    },
    applySettings(s) {
      this.favorites = s.favorites || {}
      this.pinFavorites = s.pinFavorites !== false
      this.presetOrder = s.presetOrder || []
      this.presetFirst = s.presetFirst === true
      this.hotkey = s.hotkey || ''
      setLangPref(s.lang || 'auto')
    },
    async reorderPresets(names) {
      const prev = this.presetOrder
      this.presetOrder = names
      try {
        this.applySettings(await api.setPresetOrder(names))
      } catch (e) {
        this.presetOrder = prev
        this.showToast(t('presetOrderError', { e }))
      }
    },
    async changeLang(pref) {
      if (pref === i18n.pref) return
      try {
        setLangPref(pref)
        this.applySettings(await api.setLang(pref))
        await this.load()
      } catch (e) {
        this.showToast(t('langError', { e }))
      }
    },
    favList(display) {
      return (display && this.favorites[display.id]) || []
    },
    async toggleFav(display, m) {
      if (!display) return
      try {
        this.applySettings(await api.toggleFavorite(display.id, m.id))
      } catch (e) {
        this.showToast(t('favError', { e }))
      }
    },
    async setPin(pin) {
      try {
        this.applySettings(await api.setPinFavorites(pin))
      } catch (e) {
        this.showToast(t('setPinError', { e }))
      }
    },
    async changePresetFirst(on) {
      try {
        this.applySettings(await api.setPresetFirst(on))
      } catch (e) {
        this.showToast(t('setPinError', { e }))
      }
    },
    async refreshAutostart() {
      try {
        this.autostart = await api.getAutostart()
      } catch (e) {
        this.showToast(t('autostartReadError', { e }))
      }
    },
    async changeAutostart(enabled) {
      try {
        this.autostart = await api.setAutostart(enabled)
        if (this.isMock)
          this.showToast(enabled ? t('autostartOnDemo') : t('autostartOffDemo'))
      } catch (e) {
        this.showToast(t('autostartSetError', { e }))
        // 先承认复选框当前显示的样子，再回读真实值，否则失败时勾会停在错的位置
        this.autostart = enabled
        await this.$nextTick()
        this.refreshAutostart()
      }
    },
    // 快捷键：后端注册成功才更新本地值，失败（格式非法/被占用）弹提示并保持原值
    async changeHotkey(shortcut) {
      try {
        await api.setHotkey(shortcut)
        this.hotkey = shortcut || ''
        if (this.isMock) this.showToast(t('hotkeyDemo'))
      } catch (e) {
        this.showToast(t('hotkeyError', { e }))
      }
    },
    async openUrl(url) {
      try {
        await api.openUrl(url)
      } catch (e) {
        this.showToast(t('openError', { e }))
      }
    },
    // 系统自带的「显示器」设置：排列对齐、色彩配置这些 displayplacer 管不到的项。
    // 打开后自己收面板，不等那 300ms 失焦延迟隐藏，否则看着像点完卡了一下才消失
    async openSystemDisplays() {
      try {
        await api.openDisplaySettings()
        if (this.isMock) this.showToast(t('sysDisplaysDemo'))
        else await this.closePanel()
      } catch (e) {
        this.showToast(t('sysDisplaysOpenError', { e }))
      }
    },
    toDraft() {
      return this.displays.map((x) => ({
        id: x.id,
        role: x.mirrorOf ? 'mirror' : x.main ? 'main' : 'extend',
        target: x.mirrorOf || null,
        res: x.current,
        scaling: x.scaling,
        hz: x.hz ?? null,
        color_depth: x.color_depth ?? null,
        degree: x.degree || 0,
        enabled: x.enabled !== false,
        // 当前位置：后端据此平移到主屏锚点，改分辨率、切场景都不会动用户拖好的排列
        origin: x.origin ?? null
      }))
    },
    draftToConfig(draft, withOrigin = true) {
      for (const x of draft) {
        if (x.role === 'mirror') {
          const t = draft.find((y) => y.id === x.target)
          if (t) {
            x.res = t.res
            x.scaling = t.scaling
          }
        }
      }
      return {
        displays: draft.map((x) => {
          const d = {
            ctx_id: x.id,
            role: x.role,
            mirror_target: x.role === 'mirror' ? x.target : null,
            res: x.res,
            scaling: x.scaling,
            hz: x.hz,
            color_depth: x.color_depth,
            degree: x.degree,
            enabled: x.enabled
          }
          // 排列不进预设：它属于物理工位、跟场景无关，预设文件里存了坐标反而会
          // 把一个工位的布局绑到另一个工位上
          if (withOrigin) d.origin = x.origin
          return d
        })
      }
    },
    // 预设里没有坐标（见 draftToConfig），所以应用前拿系统当下的 origin 现填，
    // 切场景只改分辨率、角色和镜像关系
    withLiveOrigins(config) {
      const byId = new Map(this.displays.map((d) => [d.id, d.origin ?? null]))
      return {
        displays: config.displays.map((x) => ({ ...x, origin: byId.get(x.ctx_id) ?? null }))
      }
    },
    descOf(config) {
      const main = config.displays.find((d) => d.role === 'main')
      const mirrors = config.displays.filter((d) => d.role === 'mirror').length
      const name = main ? this.displays.find((d) => d.id === main.ctx_id)?.name : null
      const resText = main ? pretty(main.res) : '?'
      const parts = [name ? t('descMainIs', { name: shortName(name) }) : t('descCustomMain')]
      if (mirrors) parts.push(t('descMirrors', { n: mirrors }))
      parts.push(resText)
      return parts.join(' · ')
    },
    showToast(msg) {
      if (this.toastTimer) clearTimeout(this.toastTimer)
      this.toast = msg
      this.toastTimer = setTimeout(() => {
        this.toast = null
        this.toastTimer = null
      }, 2000)
    },
    async pushDraft(draft, okMsg) {
      // 显示器正在重排时再来一遍，两次 apply_config 会叠在一起、闪得更久，
      // 末尾的 load() 也会互相打乱，所以这里上锁到整个流程跑完
      if (this.switching) return
      this.switching = true
      try {
        await this.runDraft(draft, okMsg)
      } finally {
        this.switching = false
      }
    },
    async runDraft(draft, okMsg) {
      // 切换会重排显示器、面板瞬间失焦，锁住到倒计时结束
      if (this.quickSwitch) api.setPanelLock(true)
      let applied = false
      try {
        await api.applyConfig(this.draftToConfig(draft))
        this.showToast(this.isMock ? `${okMsg}${t('demoSuffix')}` : okMsg)
        applied = true
      } catch (e) {
        this.showToast(t('applyError', { e }))
        // 失败就撤掉倒数：用户要留着面板看错误、重试，不能到点把 App 收掉
        if (this.quickSwitch) this.stopCountdown()
      }
      await this.load()
      // 只有真切换成功才倒数：失败了还要用户看错误、重试，不该顺手把 App 收掉
      if (applied) this.startCountdown()
    },
    setRole(d, val) {
      const draft = this.toDraft()
      const me = draft.find((x) => x.id === d.id)
      if (val === 'main') {
        // 镜像屏升主时与原目标互换：原主屏改为镜像新主屏，原主屏其余跟随屏改跟新主屏
        const prevTarget = me.role === 'mirror' ? me.target : null
        for (const x of draft) {
          if (x.id === me.id || x.role !== 'main') continue
          if (prevTarget && x.id === prevTarget) {
            x.role = 'mirror'
            x.target = me.id
          } else {
            x.role = 'extend'
            x.target = null
          }
        }
        if (prevTarget) {
          for (const x of draft) {
            if (x.id !== me.id && x.id !== prevTarget && x.target === prevTarget) {
              x.target = me.id
            }
          }
        }
        me.role = 'main'
        me.target = null
      } else if (val === 'extend') {
        if (me.role === 'main') {
          const next = draft.find((x) => x.id !== me.id && x.role !== 'mirror')
          if (!next) return
          next.role = 'main'
        }
        me.role = 'extend'
        me.target = null
      } else {
        const t = val.slice('mirror:'.length)
        const td = draft.find((x) => x.id === t)
        if (!td) return
        if (me.role === 'main') td.role = 'main'
        for (const x of draft) {
          if (x.id !== me.id && x.target === me.id) x.target = t
        }
        me.role = 'mirror'
        me.target = t
      }
      const label =
        val === 'main'
          ? t('roleLabelMain')
          : val === 'extend'
            ? t('roleLabelExtend')
            : t('roleLabelMirror')
      this.pushDraft(draft, t('roleSet', { name: d.name, label }))
    },
    applyRes(display, m) {
      const draft = this.toDraft()
      const me = draft.find((x) => x.id === display.id)
      me.res = m.id
      me.scaling = m.scaling !== undefined ? m.scaling : me.scaling
      this.pushDraft(draft, t('resSet', { name: display.name, label: m.label }))
    },
    showTip(desc, e, i) {
      const el = e.currentTarget
      const pill = el.getBoundingClientRect()
      const bar = el.closest('.preset-bar').getBoundingClientRect()
      // 「+ 保存」不传下标，所以不带序号；第 10 个起也不带，跟 ⌘1–⌘9 只管前九条一致
      const kbd = i === undefined || i > 8 ? '' : `⌘${i + 1}`
      this.tip = {
        desc,
        kbd,
        left: pill.left - bar.left + pill.width / 2,
        barWidth: bar.width
      }
      // 气泡宽度要渲染了才知道，所以先居中再用真实半宽夹回条内
      this.$nextTick(this.clampTip)
    },
    clampTip() {
      const el = this.$refs.tip
      if (!el || !this.tip) return
      const half = el.getBoundingClientRect().width / 2
      const maxLeft = Math.max(half, this.tip.barWidth - half)
      this.tip.left = Math.min(Math.max(this.tip.left, half), maxLeft)
    },
    hideTip() {
      this.tip = null
    },
    // 平时面板失焦就收起，所以能收到按键时焦点必定在 DS 这边，
    // ⌘Q 不会被菜单栏上那个「退出 XX」截走；快速切换上锁期间若焦点跑掉了，
    // 按键归当时那个前台 App，这也符合系统习惯
    onKeydown(e) {
      // 按住不放的自动重复必须挡掉：⌘1 按住能连发几十次 keydown，就是几十遍
      // apply_config，显示器被反复重排，闪得比鼠标点一下严重得多
      if (e.repeat) return
      // 单按 ⌘ 时浮出提示，不常驻、不占版面
      if (e.key === 'Meta') {
        this.cmdHeld = true
        return
      }
      if (!e.metaKey || e.ctrlKey || e.altKey) return
      if (e.key.toLowerCase() === 'q') {
        e.preventDefault()
        e.stopPropagation()
        this.quitApp()
        return
      }
      // ⌘1–⌘9 按胶囊上显示的序号取场景（同一份 presets 顺序）；设置视图和改名输入时不接
      if (this.view !== 'main' || this.saving) return
      if (!/^[1-9]$/.test(e.key)) return
      const p = this.presets[Number(e.key) - 1]
      if (!p) return
      e.preventDefault()
      e.stopPropagation()
      this.applyPreset(p)
    },
    onKeyup(e) {
      if (e.key !== 'Meta') return
      this.cmdHeld = false
      // 按住期间气泡是被隐着的，没走过夹位；松开这一刻补一次，免得出条边界
      if (this.tip) this.$nextTick(this.clampTip)
    },
    clearCmdHint() {
      this.cmdHeld = false
    },
    // 快速切换里点过「暂不退出」又失了焦：面板自己收进菜单栏，这一轮快速切换也到此为止，
    // 下次从菜单栏唤出来就是普通面板，不会再因为选个场景就被倒数收走
    onWindowBlur() {
      this.clearCmdHint()
      if (this.quickSwitch && this.countdown === 0) this.quickSwitch = false
    },
    async applyPreset(p) {
      if (this.switching) return
      this.switching = true
      if (this.quickSwitch) api.setPanelLock(true)
      try {
        await api.applyConfig(this.withLiveOrigins(p.config))
        this.showToast(t('presetApplied', { name: p.name }))
        await this.load()
        this.startCountdown()
      } catch (e) {
        this.showToast(t('presetApplyError', { e }))
        if (this.quickSwitch) this.stopCountdown()
      } finally {
        this.switching = false
      }
    },
    async removePreset(p) {
      try {
        await api.deletePreset(p.name)
        // 顺手把这条从顺序表里摘掉，免得 setting.json 攒垃圾名字
        if (this.presetOrder.includes(p.name)) {
          await api.setPresetOrder(this.presetOrder.filter((n) => n !== p.name))
        }
        this.showToast(t('presetDeleted', { name: p.name }))
        await this.load()
      } catch (e) {
        this.showToast(t('presetDeleteError', { e }))
      }
    },
    async renamePreset(p, newName) {
      const name = newName.trim()
      if (!name || name === p.name) return
      try {
        await api.savePreset(name, p.config)
        await api.deletePreset(p.name)
        // 改名不该让方案跳出原来的位置，顺序表里原位换名
        if (this.presetOrder.includes(p.name)) {
          await api.setPresetOrder(
            this.presetOrder.map((n) => (n === p.name ? name : n))
          )
        }
        this.showToast(t('presetRenamed', { name }))
        await this.load()
      } catch (e) {
        this.showToast(t('presetRenameError', { e }))
      }
    },
    toggleSave() {
      this.saving = true
      this.newPresetName = ''
      this.tip = null
      this.$nextTick(() => {
        if (this.$refs.saveInput) this.$refs.saveInput.focus()
      })
    },
    cancelSave() {
      this.saving = false
      this.newPresetName = ''
    },
    async savePreset() {
      const name = this.newPresetName.trim()
      if (!name) {
        this.showToast(t('presetNameRequired'))
        return
      }
      try {
        await api.savePreset(name, this.draftToConfig(this.toDraft(), false))
        this.saving = false
        this.newPresetName = ''
        this.showToast(t('presetSaved', { name }))
        await this.load()
      } catch (e) {
        this.showToast(t('presetSaveError', { e }))
      }
    },
    enterQuickSwitch() {
      this.quickSwitch = true
      this.view = 'main'
      this.load()
      // 一露面就倒数，不必先选场景；5 秒内没动静就自己退出
      this.startCountdown(QUICK_LAUNCH_SECONDS)
    },
    // 快速切换倒数：启动即从 5 秒走起，应用成功（预设/分辨率/角色）后重置为 3 秒；
    // 点「暂不退出」、切换失败或关闭面板时由 stopCountdown 收掉
    startCountdown(seconds = QUICK_APPLY_SECONDS) {
      if (!this.quickSwitch) return
      if (this.countdownTimer) clearInterval(this.countdownTimer)
      this.countdown = seconds
      this.countdownTimer = setInterval(() => {
        this.countdown -= 1
        if (this.countdown <= 0) {
          this.stopCountdown()
          this.quitApp()
        }
      }, 1000)
    },
    stopCountdown() {
      if (this.countdownTimer) {
        clearInterval(this.countdownTimer)
        this.countdownTimer = null
      }
      this.countdown = 0
      api.setPanelLock(false)
    },
    async closePanel() {
      this.stopCountdown()
      this.quickSwitch = false
      if (api.isTauri) {
        const { invoke } = await import('@tauri-apps/api/core')
        try {
          await invoke('hide_panel')
        } catch {
          /* 忽略 */
        }
      } else {
        this.showToast(t('demoClose'))
      }
    },
    async quitApp() {
      if (!api.isTauri) {
        this.showToast(t('demoQuit'))
        return
      }
      try {
        await api.quitApp()
      } catch {
        this.showToast(t('quitError'))
      }
    }
  }
}

function pretty(res) {
  return res.replace('x', '×')
}
</script>

<style scoped>
.panel {
  width: 100%;
  height: 100vh;
  background: var(--bg);
  position: relative;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  user-select: none;
}

.panel-header {
  display: flex;
  align-items: center;
  padding: 14px 16px 8px;
  flex-shrink: 0;
}

.title {
  display: flex;
  align-items: center;
  gap: 7px;
  font-size: 15px;
  font-weight: 600;
  color: var(--text-1);
}

.title-icon {
  width: 24px;
  height: 24px;
  flex: none;
}

.title-en {
  font-size: 11.5px;
  font-weight: 500;
  color: var(--text-2);
}

.status-pill {
  font-size: 11px;
  color: var(--text-2);
  background: rgba(0, 0, 0, 0.05);
  padding: 3px 9px;
  border-radius: 20px;
  white-space: nowrap;
}

.gear-btn {
  margin-left: 8px;
  width: 22px;
  height: 22px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--text-2);
  border-radius: 6px;
}

.gear-btn:hover {
  background: rgba(0, 0, 0, 0.06);
  color: var(--text-1);
}

.head-spacer {
  flex: 1;
}

.back-btn {
  display: flex;
  align-items: center;
  gap: 3px;
  font-size: 12.5px;
  font-weight: 500;
  color: var(--text-1);
  background: var(--card);
  border: 0.5px solid var(--divider);
  border-radius: 8px;
  padding: 4px 10px 4px 6px;
  box-shadow: 0 0.5px 1.5px rgba(0, 0, 0, 0.08);
}

.back-btn:hover {
  background: var(--accent-soft);
  border-color: rgba(10, 132, 255, 0.25);
  color: var(--accent);
}

.title-sub {
  margin-left: 9px;
  font-size: 14px;
}

.close-btn {
  margin-left: 8px;
  width: 22px;
  height: 22px;
  color: var(--text-2);
  font-size: 14px;
  border-radius: 6px;
  line-height: 1;
}

.close-btn:hover {
  background: rgba(0, 0, 0, 0.06);
  color: var(--text-1);
}

.panel-body {
  overflow-y: auto;
  flex: 1;
  min-height: 0;
  padding: 0 12px 12px;
  display: flex;
  flex-direction: column;
}

.panel-body::-webkit-scrollbar {
  width: 0;
}

.cols {
  display: flex;
  gap: 10px;
  align-items: stretch;
  flex: 1 1 auto;
  min-height: 0;
}

.panel-body.single .cols {
  flex: 0 0 auto;
}

.col-left {
  flex: 1 1 320px;
  min-width: 270px;
  align-self: flex-start;
}

/* 名字短就别占满：按内容收宽，名字长才涨到上限，再长由 .d-name 省略号截断。
   243px = 右列原本的 233px + 10px 列间距，即最长名字下左右宽度与改动前完全一致。 */
.panel-body:not(.single) .col-left {
  flex: 0 1 auto;
  width: max-content;
  min-width: 0;
  max-width: calc(100% - 243px);
}

.col-right {
  flex: 1 1 220px;
  min-width: 200px;
  display: flex;
  flex-direction: column;
  min-height: 0;
}

.single-label {
  margin-top: 10px;
}

/* 系统显示器设置入口：平时淡到只剩一点轮廓，指针进到这行才亮起来，
   不跟「显示器」这个分组标题抢注意力，也不给主流程添可点区域 */
.sys-btn {
  margin-left: auto;
  width: 18px;
  height: 18px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 5px;
  color: var(--text-2);
  opacity: 0.3;
  flex-shrink: 0;
}

.label-displays:hover .sys-btn {
  opacity: 0.7;
}

.sys-btn:hover {
  opacity: 1;
  color: var(--accent);
  background: var(--accent-soft);
}

.sys-btn:focus-visible {
  opacity: 1;
  outline: 2px solid var(--accent);
  outline-offset: 1px;
}

/* 气泡锚在图标正下方、右端对齐。放上方会被裁掉——面板本体是 overflow-y:auto 的
   滚动容器，「显示器」这行就是它的第一个子元素，头顶没有可显示的空间。
   平时 opacity + visibility 一起关掉，双保险：既看不见也不会占住命中区域 */
.label-displays {
  position: relative;
}

.sys-tip {
  position: absolute;
  top: calc(100% + 2px);
  right: 0;
  padding: 5px 9px;
  border-radius: 6px;
  background: rgba(0, 0, 0, 0.78);
  color: #fff;
  font-size: 11.5px;
  line-height: 1.45;
  white-space: nowrap;
  pointer-events: none;
  opacity: 0;
  visibility: hidden;
  z-index: 40;
  box-shadow: 0 4px 14px rgba(0, 0, 0, 0.22);
}

.sys-btn:hover + .sys-tip,
.sys-btn:focus-visible + .sys-tip {
  opacity: 1;
  visibility: visible;
}

.preset-area {
  margin-top: 10px;
  flex-shrink: 0;
}

/* 序号框浮在胶囊正上方，那条带正好压着「场景预设」四个字。按住 ⌘ 期间把它
   visibility 掉（不是 v-if，位置留着），松开就回来——否则第一个胶囊的序号
   框会把标题盖成「场景口口」 */
.preset-label.quiet {
  visibility: hidden;
}

.preset-bar {
  display: flex;
  gap: 6px;
  flex-wrap: wrap;
  align-items: center;
  position: relative;
}

.preset-tip {
  position: absolute;
  bottom: calc(100% + 7px);
  transform: translateX(-50%);
  max-width: 264px;
  width: max-content;
  padding: 5px 9px;
  border-radius: 6px;
  background: rgba(0, 0, 0, 0.78);
  color: #fff;
  font-size: 11.5px;
  line-height: 1.45;
  text-align: center;
  white-space: normal;
  pointer-events: none;
  z-index: 40;
  box-shadow: 0 4px 14px rgba(0, 0, 0, 0.22);
}

/* 气泡末尾的快捷键：接在同一行后面，只把亮度压低，不再加行抬高气泡；
   nowrap 保证描述折行时不会把「· ⌘1」孤零零甩到第二行 */
.tip-kbd {
  color: rgba(255, 255, 255, 0.62);
  white-space: nowrap;
}

.preset-pill {
  position: relative;
  font-size: 12px;
  padding: 6px 13px;
  border-radius: 999px;
  border: 0.5px solid var(--divider);
  background: var(--card);
  color: var(--text-1);
}

/* 序号框贴在胶囊正上方：绝对定位所以不参与排版，按下 ⌘ 那一下整行不会重排。
   与气泡同一条上方带，所以按住期间把气泡隐掉，不叠在一起 */
.pill-kbd {
  position: absolute;
  bottom: calc(100% + 6px);
  left: 50%;
  transform: translateX(-50%);
  background: rgba(30, 30, 32, 0.9);
  color: #fff;
  font-size: 11px;
  font-variant-numeric: tabular-nums;
  padding: 3px 8px;
  border-radius: 7px;
  white-space: nowrap;
  pointer-events: none;
  z-index: 41;
  box-shadow: 0 3px 10px rgba(0, 0, 0, 0.16);
}

.preset-pill:hover {
  background: var(--accent-soft);
  color: var(--accent);
}

.preset-save {
  color: var(--accent);
  background: transparent;
  border-color: transparent;
}

.preset-save:hover {
  background: var(--accent-soft);
}

/* 预设场景优先：方案条整块提到最前面，按钮和字号一起放大；关掉时一切回到原样 */
.panel-body.preset-first .preset-area {
  order: -1;
  margin-top: 0;
  margin-bottom: 10px;
}

.panel-body.preset-first .preset-bar {
  gap: 8px;
}

.panel-body.preset-first .preset-pill {
  font-size: 16px;
  font-weight: 600;
  padding: 9px 16px;
  border: 1px solid rgba(0, 0, 0, 0.16);
}

/* 「+ 保存」是次要动作，跟着放大反而抢掉场景的注意力，字号和内边距留在默认档 */
.panel-body.preset-first .preset-save {
  font-size: 12px;
  padding: 6px 13px;
  border-color: transparent;
}

/* 方案条提到顶上以后，气泡再往上就顶到标题栏了，改到下方 */
.panel-body.preset-first .preset-tip {
  top: calc(100% + 7px);
  bottom: auto;
}

.panel-body.preset-first .save-input {
  font-size: 14px;
  padding: 8px 11px;
}

.panel-body.preset-first .save-ok,
.panel-body.preset-first .save-cancel {
  font-size: 14px;
  padding: 8px 12px;
}

.panel-body.preset-first .preset-tip {
  font-size: 13px;
  max-width: 300px;
}

.save-box {
  display: flex;
  gap: 6px;
}

.save-input {
  flex: 1;
  min-width: 0;
  font: inherit;
  font-size: 12.5px;
  padding: 5px 9px;
  border: 1px solid var(--divider);
  border-radius: 7px;
  background: #fff;
  outline: none;
}

.save-input:focus {
  border-color: var(--accent);
}

.save-ok,
.save-cancel {
  font-size: 12.5px;
  padding: 5px 10px;
  border-radius: 7px;
  flex-shrink: 0;
}

.save-ok {
  background: var(--accent);
  color: #fff;
}

.save-cancel {
  color: var(--text-2);
}

.mock-note {
  text-align: center;
  font-size: 10px;
  color: var(--text-2);
  padding-top: 6px;
}

.kbd-tip {
  position: absolute;
  left: 50%;
  top: 42%;
  transform: translate(-50%, -50%);
  background: rgba(30, 30, 32, 0.9);
  color: #fff;
  font-size: 14px;
  font-weight: 500;
  padding: 11px 22px;
  border-radius: 14px;
  white-space: nowrap;
  pointer-events: none;
  z-index: 45;
  box-shadow: 0 4px 14px rgba(0, 0, 0, 0.18);
}

.kbd-fade-enter-active,
.kbd-fade-leave-active {
  transition: opacity 0.12s ease;
}

.kbd-fade-enter-from,
.kbd-fade-leave-to {
  opacity: 0;
}

.quick-footer {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  padding: 9px 12px;
  border-top: 0.5px solid var(--divider);
  flex-shrink: 0;
  font-size: 12px;
}

.quick-hint {
  color: var(--text-2);
}

.quick-btn {
  font-size: 13px;
  padding: 6px 16px;
  border-radius: 8px;
  border: 0.5px solid var(--divider);
  background: var(--card);
  color: var(--text-1);
}

.quick-btn:hover {
  background: var(--accent-soft);
  color: var(--accent);
}

/* 退出按钮带倒数，做成主按钮：数字用等宽，3→2→1 不跳位 */
.quick-quit {
  background: var(--accent);
  border-color: transparent;
  color: #fff;
  font-weight: 600;
  font-variant-numeric: tabular-nums;
}

.quick-quit:hover {
  background: var(--accent);
  color: #fff;
  filter: brightness(1.08);
}

.error-box {
  padding: 24px 16px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12px;
}

.error-text {
  font-size: 12.5px;
  color: var(--text-2);
  text-align: center;
  line-height: 1.5;
}

.retry-btn {
  font-size: 12.5px;
  color: #fff;
  background: var(--accent);
  padding: 5px 16px;
  border-radius: 7px;
}
</style>
