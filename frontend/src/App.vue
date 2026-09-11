<template>
  <div class="min-h-screen bg-slate-900 text-slate-200 overflow-x-hidden">
    <header class="border-b border-slate-700 px-4 py-3 sm:px-6 sm:py-4">
      <h1 class="text-lg sm:text-2xl font-bold text-cyan-400">SQL 查询可视化与执行计划分析器</h1>
      <p class="text-xs sm:text-sm text-slate-500 mt-1">SQL语法解析 · 执行计划树 · ER图 · 复杂度评分 · 优化建议</p>
    </header>

    <!-- 窄屏面板切换 -->
    <div class="lg:hidden sticky top-0 z-20 bg-slate-900/95 backdrop-blur border-b border-slate-700 px-4 py-2">
      <div class="grid grid-cols-2 gap-2">
        <button @click="mobileTab = 'edit'"
          :class="['py-2 rounded text-sm font-bold transition-colors', mobileTab === 'edit' ? 'bg-cyan-600 text-white' : 'bg-slate-800 text-slate-400 border border-slate-700']">
          SQL 编辑
        </button>
        <button @click="mobileTab = 'result'"
          :class="['py-2 rounded text-sm font-bold transition-colors', mobileTab === 'result' ? 'bg-cyan-600 text-white' : 'bg-slate-800 text-slate-400 border border-slate-700']">
          分析结果
        </button>
      </div>
    </div>

    <div class="flex flex-col lg:flex-row gap-4 p-3 sm:p-4">
      <div :class="['lg:w-2/5 space-y-4', mobileTab === 'edit' ? 'block' : 'hidden', 'lg:block']">
        <div class="bg-slate-800 rounded-lg p-3 sm:p-4 border border-slate-700">
          <div class="flex items-center justify-between gap-2 mb-3 flex-wrap sm:flex-nowrap">
            <h3 class="text-sm font-bold text-slate-400">SQL 编辑器</h3>
            <div class="flex gap-2 min-w-0">
              <select @change="(e) => { store.sql = SQL_TEMPLATES[+(e.target as HTMLSelectElement).value].sql }"
                class="text-xs bg-slate-900 border border-slate-600 rounded px-2 py-1 text-slate-300 min-w-0 max-w-[180px] sm:max-w-none">
                <option v-for="(t, i) in SQL_TEMPLATES" :key="i" :value="i">{{ t.name }}</option>
              </select>
            </div>
          </div>
          <textarea v-model="store.sql" rows="12"
            class="w-full bg-slate-900 border border-slate-600 rounded px-3 py-2 text-sm font-mono text-green-400 focus:outline-none focus:border-cyan-500 resize-none"></textarea>
          <button @click="runAnalyze"
            class="w-full mt-3 py-2.5 bg-cyan-600 hover:bg-cyan-500 active:bg-cyan-700 rounded text-sm font-bold">分析查询</button>
        </div>
        <div class="bg-slate-800 rounded-lg p-3 sm:p-4 border border-slate-700">
          <h3 class="text-sm font-bold text-slate-400 mb-3">数据库 Schema</h3>
          <div class="space-y-2">
            <div v-for="t in SCHEMA_TABLES" :key="t.name" @click="store.activeSchema = store.activeSchema?.name === t.name ? null : t"
              :class="['cursor-pointer rounded border p-2 text-xs transition-all', store.activeSchema?.name === t.name ? 'border-cyan-500 bg-cyan-900/20' : 'border-slate-700 hover:border-slate-500']">
              <div class="flex justify-between items-center gap-2">
                <span class="font-bold text-slate-200 break-all">{{ t.name }}</span>
                <span class="text-slate-500 whitespace-nowrap">{{ t.rowCount.toLocaleString() }} 行</span>
              </div>
              <div v-if="store.activeSchema?.name === t.name" class="mt-2 space-y-0.5">
                <div v-for="c in t.columns" :key="c.name" class="flex flex-wrap items-baseline gap-x-2 leading-relaxed">
                  <span :class="c.pk ? 'text-yellow-400' : c.fk ? 'text-blue-400' : 'text-slate-400'" class="whitespace-nowrap">{{ c.pk ? '🔑 ' : c.fk ? '🔗 ' : '  ' }}{{ c.name }}</span>
                  <span class="text-slate-600 break-all">{{ c.type }}</span>
                  <span v-if="c.fk" class="text-blue-600 break-all">→ {{ c.fk }}</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
      <div :class="['lg:w-3/5 space-y-4', mobileTab === 'result' ? 'block' : 'hidden', 'lg:block']">
        <div v-if="store.parsed" class="bg-slate-800 rounded-lg p-3 sm:p-4 border border-slate-700">
          <h3 class="text-sm font-bold text-slate-400 mb-3">查询解析结果</h3>
          <div class="grid grid-cols-2 sm:grid-cols-4 gap-2 sm:gap-3 text-sm mb-4">
            <div class="bg-slate-900 rounded p-2 text-center"><div class="text-xs text-slate-500 mb-1">类型</div><div class="text-cyan-400 font-bold">{{ store.parsed.type }}</div></div>
            <div class="bg-slate-900 rounded p-2 text-center"><div class="text-xs text-slate-500 mb-1">复杂度</div><div class="font-bold" :class="store.complexityLabel.color">{{ store.complexityLabel.label }}</div></div>
            <div class="bg-slate-900 rounded p-2 text-center"><div class="text-xs text-slate-500 mb-1">JOIN数</div><div class="text-orange-400 font-bold">{{ store.parsed.joins.length }}</div></div>
            <div class="bg-slate-900 rounded p-2 text-center"><div class="text-xs text-slate-500 mb-1">预估行数</div><div class="text-purple-400 font-bold">{{ store.parsed.estimatedCost.toLocaleString() }}</div></div>
          </div>
          <div v-if="store.parsed.suggestions.length" class="space-y-1">
            <div class="text-xs text-slate-500 mb-1">优化建议</div>
            <div v-for="(s, i) in store.parsed.suggestions" :key="i" class="text-xs flex items-start gap-2 bg-orange-900/30 border border-orange-700 rounded p-2">
              <span class="text-orange-400 shrink-0">⚠</span><span class="text-orange-300 break-words">{{ s }}</span>
            </div>
          </div>
          <div v-else class="text-xs text-green-400 bg-green-900/20 border border-green-700 rounded p-2">✓ 未发现明显性能问题</div>
        </div>
        <div v-if="store.plan" class="bg-slate-800 rounded-lg p-3 sm:p-4 border border-slate-700">
          <h3 class="text-sm font-bold text-slate-400 mb-3">执行计划树</h3>
          <div class="overflow-x-auto">
            <div class="font-mono text-xs text-slate-300 space-y-1 min-w-min">
              <PlanNode :node="store.plan" :depth="0" />
            </div>
          </div>
        </div>
        <div v-if="store.parsed" class="bg-slate-800 rounded-lg p-3 sm:p-4 border border-slate-700">
          <h3 class="text-sm font-bold text-slate-400 mb-3">涉及表与关联关系</h3>
          <canvas ref="erCanvasRef" class="w-full bg-slate-900 rounded" style="height:200px"></canvas>
        </div>
        <div v-if="!store.parsed" class="bg-slate-800 rounded-lg p-8 border border-slate-700 text-center text-sm text-slate-500">
          在「SQL 编辑」中编写语句并点击「分析查询」，<br class="sm:hidden">解析结果、执行计划与 ER 图将在此展示。
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, watch, onMounted, onBeforeUnmount, nextTick, defineComponent, h } from 'vue'
import { useSQLStore, SQL_TEMPLATES, SCHEMA_TABLES } from './store/sql'

const store = useSQLStore()
const erCanvasRef = ref<HTMLCanvasElement | null>(null)
const mobileTab = ref<'edit' | 'result'>('edit')

function runAnalyze() {
  store.analyze()
  // 窄屏下分析后直接展示结果，避免长滚动寻找
  if (window.matchMedia('(max-width: 1023px)').matches) mobileTab.value = 'result'
}

const PlanNode = defineComponent({
  props: { node: Object, depth: Number },
  setup(props) {
    return () => {
      if (!props.node) return null
      const n = props.node as any
      const indent = '  '.repeat(props.depth || 0)
      const opColor = n.operation.includes('Scan') ? '#22c55e' : n.operation.includes('Join') ? '#f97316' : n.operation.includes('Sort') ? '#8b5cf6' : '#06b6d4'
      return h('div', [
        h('div', { style: `padding-left: ${(props.depth || 0) * 20}px; white-space: nowrap` }, [
          h('span', { style: 'color: #475569' }, indent.replace(/\s\s/g, '│ ').replace(/│ $/, '└─')),
          h('span', { style: `color: ${opColor}; font-weight: bold` }, n.operation),
          n.table ? h('span', { style: 'color: #94a3b8' }, ` on ${n.table}`) : null,
          n.index ? h('span', { style: 'color: #eab308' }, ` [${n.index}]`) : null,
          h('span', { style: 'color: #64748b' }, ` cost=${n.cost.toFixed(1)} rows=${n.rows}`),
        ]),
        ...(n.children || []).map((child: any) => h(PlanNode, { node: child, depth: (props.depth || 0) + 1 }))
      ])
    }
  }
})

function drawER() {
  const canvas = erCanvasRef.value
  if (!canvas || !store.parsed) return
  const ctx = canvas.getContext('2d')
  if (!ctx) return
  const tables = store.parsed.tables
  if (!tables.length) return

  const dpr = window.devicePixelRatio || 1
  const W = canvas.clientWidth
  if (!W) return // 面板隐藏（display:none）时跳过，显示后由 ResizeObserver 触发重绘

  // 窄屏纵向排列，避免多个表横向重叠；宽屏保持横向布局
  const narrow = W < 480
  const H = narrow ? tables.length * 100 + 30 : 200
  canvas.width = W * dpr
  canvas.height = H * dpr
  canvas.style.height = H + 'px'
  ctx.setTransform(dpr, 0, 0, dpr, 0, 0)
  ctx.clearRect(0, 0, W, H)

  const boxW = Math.min(110, W - 48)
  const positions: Record<string, { x: number; y: number }> = {}
  if (narrow) {
    tables.forEach((t, i) => { positions[t] = { x: W / 2, y: 55 + i * 100 } })
  } else {
    const spacing = W / (tables.length + 1)
    tables.forEach((t, i) => { positions[t] = { x: spacing * (i + 1), y: H / 2 } })
  }

  function drawJoinLabel(text: string, x: number, y: number) {
    ctx.font = '10px monospace'
    const w = ctx.measureText(text).width + 8
    ctx.fillStyle = '#0f172a'
    ctx.beginPath()
    ctx.roundRect(x - w / 2, y - 8, w, 14, 3)
    ctx.fill()
    ctx.fillStyle = '#f97316'
    ctx.textAlign = 'center'
    ctx.textBaseline = 'middle'
    ctx.fillText(text, x, y)
  }

  // Draw joins
  store.parsed.joins.forEach(j => {
    const src = positions[tables[0]]
    const dst = positions[j.table]
    if (!src || !dst) return
    ctx.beginPath()
    if (narrow) {
      ctx.moveTo(src.x, src.y + 30)
      ctx.lineTo(dst.x, dst.y - 30)
    } else {
      ctx.moveTo(src.x, src.y)
      ctx.lineTo(dst.x, dst.y)
    }
    ctx.strokeStyle = '#f97316'
    ctx.lineWidth = 2
    ctx.setLineDash([4, 4])
    ctx.stroke()
    ctx.setLineDash([])
    const mx = (src.x + dst.x) / 2
    const my = (src.y + dst.y) / 2
    drawJoinLabel(j.type, narrow ? mx + 42 : mx, narrow ? my : my - 8)
  })

  // Draw table boxes
  tables.forEach((t) => {
    const pos = positions[t]
    if (!pos) return
    const x = pos.x, y = pos.y
    ctx.fillStyle = '#1e293b'
    ctx.strokeStyle = '#3b82f6'
    ctx.lineWidth = 2
    ctx.beginPath()
    ctx.roundRect(x - boxW / 2, y - 30, boxW, 60, 6)
    ctx.fill()
    ctx.stroke()
    ctx.fillStyle = '#06b6d4'
    ctx.font = 'bold 13px monospace'
    ctx.textAlign = 'center'
    ctx.textBaseline = 'middle'
    // 表名过长时缩小字号，保证不溢出卡片
    const fontSize = ctx.measureText(t).width > boxW - 16 ? 11 : 13
    ctx.font = `bold ${fontSize}px monospace`
    ctx.fillText(t, x, y - 10)
    const schema = SCHEMA_TABLES.find(s => s.name === t)
    if (schema) {
      ctx.fillStyle = '#64748b'
      ctx.font = '10px monospace'
      ctx.fillText(schema.rowCount.toLocaleString() + ' rows', x, y + 10)
    }
  })
}

let resizeObserver: ResizeObserver | null = null
let rafPending = 0

function scheduleDraw() {
  if (rafPending) return
  rafPending = requestAnimationFrame(() => { rafPending = 0; drawER() })
}

// 画布在 v-if 下挂载，ref 可用后再绑定观察器；元素重建时自动重新绑定
watch(erCanvasRef, (el) => {
  resizeObserver?.disconnect()
  resizeObserver = null
  if (el) {
    resizeObserver = new ResizeObserver(scheduleDraw)
    resizeObserver.observe(el)
  }
}, { flush: 'post' })

onMounted(() => {
  store.analyze()
  // 窗口宽度变化（拖宽窗口、横竖屏切换）后按当前宽度对应的布局重绘
  window.addEventListener('resize', scheduleDraw)
  window.addEventListener('orientationchange', scheduleDraw)
  setTimeout(drawER, 200)
})

onBeforeUnmount(() => {
  resizeObserver?.disconnect()
  window.removeEventListener('resize', scheduleDraw)
  window.removeEventListener('orientationchange', scheduleDraw)
  if (rafPending) cancelAnimationFrame(rafPending)
})

watch(() => store.parsed, () => setTimeout(drawER, 100), { deep: true })
// 从编辑面板切回结果面板后 canvas 宽度从 0 恢复，等待 DOM 显示后重绘
watch(mobileTab, () => nextTick(() => requestAnimationFrame(drawER)))
</script>
