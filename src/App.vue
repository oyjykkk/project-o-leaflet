<template>
  <div class="app-shell">
    <section class="map-panel" ref="mapContainer"></section>

    <section class="info-panel">
      <header>
        <h1>Leaflet + Geoman Demo</h1>
        <p>左侧地图支持点、线、面积等多种绘制操作。</p>
      </header>

      <div class="controls">
        <button
          class="measure-btn"
          :class="{ active: isMeasureMode }"
          @click="toggleMeasureMode"
        >
          {{ isMeasureMode ? '结束测距（点击地图收尾）' : '开始测距（折线绘制）' }}
        </button>
        <p class="hint">
          绘制完成后，系统会自动计算每个图形的最新长度（折线、矩形周长等）。
        </p>
      </div>

      <div class="metrics">
        <h2>图形测距结果</h2>
        <p v-if="!measurements.length" class="empty">
          尚未创建图形，点击上方按钮或使用地图内置绘制工具开始绘制。
        </p>
        <ul v-else>
          <li v-for="item in measurements" :key="item.id">
            <div class="metric-header">
              <strong>{{ item.label }}</strong>
              <span>{{ item.distanceText }}</span>
            </div>
            <ul class="segment-list">
              <li v-for="segment in item.segments" :key="segment.index">
                段 {{ segment.index }}：{{ segment.lengthText }}
              </li>
            </ul>
          </li>
        </ul>
      </div>
    </section>
  </div>
</template>

<script setup>
import { onBeforeUnmount, onMounted, ref } from 'vue'
import L from 'leaflet'
import '@geoman-io/leaflet-geoman-free'
import 'leaflet/dist/leaflet.css'
import '@geoman-io/leaflet-geoman-free/dist/leaflet-geoman.css'
import markerIcon2x from 'leaflet/dist/images/marker-icon-2x.png'
import markerIcon from 'leaflet/dist/images/marker-icon.png'
import markerShadow from 'leaflet/dist/images/marker-shadow.png'

const mapContainer = ref(null)
const measurements = ref([])
const isMeasureMode = ref(false)

let map = null
const trackedLayers = new Map()
const segmentOverlays = new Map()
const totalOverlays = new Map()

L.Icon.Default.mergeOptions({
  iconRetinaUrl: markerIcon2x,
  iconUrl: markerIcon,
  shadowUrl: markerShadow,
})

onMounted(() => {
  if (!mapContainer.value) return

  map = L.map(mapContainer.value, {
    center: [39.9042, 116.4074],
    zoom: 12,
    zoomControl: true,
  })

  L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
    attribution: '&copy; OpenStreetMap contributors',
  }).addTo(map)

  map.pm.addControls({
    position: 'topleft',
    drawCircle: true,
    drawMarker: true,
    drawPolygon: true,
    drawPolyline: true,
    drawRectangle: true,
    drawCircleMarker: false,
    drawText: false,
    editMode: true,
    dragMode: true,
    cutPolygon: true,
    removalMode: true,
    rotateMode: true,
  })

  map.on('pm:create', ({ layer, shape }) => {
    registerLayer(layer, shape)
    if (isMeasureMode.value && shape === 'Line') {
      map?.pm.disableDraw('Line')
      isMeasureMode.value = false
    }
  })
})

onBeforeUnmount(() => {
  map?.remove()
})

const toggleMeasureMode = () => {
  if (!map) return
  if (isMeasureMode.value) {
    map.pm.disableDraw('Line')
    isMeasureMode.value = false
    return
  }

  map.pm.disableGlobalEditMode()
  map.pm.disableGlobalRemovalMode()
  map.pm.enableDraw('Line', {
    continueDrawing: false,
    finishOn: 'dblclick',
    allowSelfIntersection: false,
    templineStyle: { color: '#ff6b6b' },
  })
  isMeasureMode.value = true
}

// 注册新建图层，确保后续的测量、同步逻辑生效
const registerLayer = (layer, shape) => {
  if (!hasLatLngs(layer)) return
  const id = layer._leaflet_id
  trackedLayers.set(id, { layer, shape })
  updateLayerMeasurement(layer, shape)

  layer.on('pm:edit', () => updateLayerMeasurement(layer, shape))
  layer.on('pm:update', () => updateLayerMeasurement(layer, shape))
  layer.on('pm:dragend', () => updateLayerMeasurement(layer, shape))
  layer.on('remove', () => {
    trackedLayers.delete(id)
    clearSegmentLabels(id)
    clearTotalLabel(id)
    syncMeasurements()
  })
}

// 重新计算图层的总距离与分段信息，并刷新相关标注
const updateLayerMeasurement = (layer, shape) => {
  const measurement = calculateMeasurement(layer, shape)
  if (!measurement) return

  updateTotalLabel(measurement)
  updateSegmentLabels(measurement)
  syncMeasurements(measurement)
}

// 为指定图层生成统一的测量数据结构
const calculateMeasurement = (layer, shape) => {
  if (!hasLatLngs(layer)) return null
  const id = layer._leaflet_id
  const latLngs = layer.getLatLngs()
  if (!latLngs || !latLngs.length) return null

  const flattened = Array.isArray(latLngs[0]) ? latLngs[0] : latLngs

  if (flattened.length < 2) return null

  const closedShapes = ['Polygon', 'Rectangle']
  const isClosed = closedShapes.includes(shape)
  // 记录末尾节点（若缺失则回退首节点），用作总距离提示的锚点
  const terminalPoint = flattened[flattened.length - 1] ?? flattened[0]

  let distance = 0
  const segments = []
  const segmentCount = isClosed ? flattened.length : flattened.length - 1

  for (let i = 0; i < segmentCount; i += 1) {
    const start = flattened[i]
    const end = isClosed ? flattened[(i + 1) % flattened.length] : flattened[i + 1]
    if (!start || !end) continue

    const length = start.distanceTo(end)
    distance += length

    segments.push({
      index: i + 1,
      length,
      lengthText: formatDistance(length),
      midpoint: L.latLng((start.lat + end.lat) / 2, (start.lng + end.lng) / 2),
    })
  }

  return {
    id,
    label: `${shape} #${id}`,
    distance,
    distanceText: formatDistance(distance),
    terminalPoint,
    segments,
  }
}

const syncMeasurements = (updated) => {
  if (updated) {
    const next = measurements.value.filter((item) => item.id !== updated.id)
    measurements.value = [...next, updated].sort((a, b) => a.id - b.id)
    return
  }

  const refreshed = []
  trackedLayers.forEach(({ layer, shape }) => {
    const measurement = calculateMeasurement(layer, shape)
    if (measurement) refreshed.push(measurement)
  })
  measurements.value = refreshed.sort((a, b) => a.id - b.id)
}

const updateSegmentLabels = (measurement) => {
  if (!map) return
  const { id, segments } = measurement
  clearSegmentLabels(id)

  if (!segments?.length) return

  const overlays = segments.map((segment) =>
    L.tooltip({
      permanent: true,
      direction: 'center',
      className: 'segment-tooltip',
      opacity: 0.9,
      offset: [0, -10],
    })
      .setContent(segment.lengthText)
      .setLatLng(segment.midpoint)
      .addTo(map),
  )

  segmentOverlays.set(id, overlays)
}

// 在几何末尾节点渲染总距离提示
const updateTotalLabel = (measurement) => {
  if (!map) return
  const { id, distanceText, terminalPoint } = measurement
  clearTotalLabel(id)

  if (!terminalPoint) return

  const tooltip = L.tooltip({
    permanent: true,
    direction: 'center',
    className: 'total-distance-tooltip',
    opacity: 0.95,
  })
    .setContent(distanceText)
    .setLatLng(terminalPoint)
    .addTo(map)

  totalOverlays.set(id, tooltip)
}

const clearSegmentLabels = (id) => {
  const overlays = segmentOverlays.get(id)
  if (!overlays?.length) return
  overlays.forEach((overlay) => {
    if (map && overlay) {
      map.removeLayer(overlay)
    }
  })
  segmentOverlays.delete(id)
}

const clearTotalLabel = (id) => {
  const overlay = totalOverlays.get(id)
  if (!overlay) return
  if (map) {
    map.removeLayer(overlay)
  }
  totalOverlays.delete(id)
}

const formatDistance = (meters) => {
  if (meters < 1000) {
    return `${meters.toFixed(1)} m`
  }
  return `${(meters / 1000).toFixed(2)} km`
}

const hasLatLngs = (layer) =>
  typeof layer.getLatLngs === 'function' && typeof layer._leaflet_id === 'number'

</script>

<style scoped>
:global(body) {
  margin: 0;
  font-family: 'Segoe UI', 'PingFang SC', 'Microsoft YaHei', sans-serif;
  background-color: #f6f8fa;
}

.app-shell {
  display: grid;
  grid-template-columns: minmax(0, 2fr) minmax(320px, 480px);
  min-height: 100vh;
}

.map-panel {
  height: 100vh;
}

.info-panel {
  padding: 24px;
  background: #fff;
  box-shadow: inset 1px 0 0 #ecedf1;
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.info-panel header h1 {
  margin: 0 0 8px;
  font-size: 22px;
}

.info-panel header p {
  margin: 0;
  color: #5f6c7b;
}

.controls {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.measure-btn {
  border: none;
  border-radius: 6px;
  padding: 10px 16px;
  font-size: 15px;
  background-color: #2563eb;
  color: #fff;
  cursor: pointer;
  transition: background-color 0.2s ease;
}

.measure-btn.active {
  background-color: #f97316;
}

.measure-btn:hover {
  background-color: #1d4ed8;
}

.measure-btn.active:hover {
  background-color: #ea580c;
}

.hint {
  margin: 0;
  color: #6b7280;
  font-size: 13px;
}

.metrics h2 {
  margin: 0 0 12px;
  font-size: 18px;
}

.metrics ul {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.metrics li {
  display: flex;
  flex-direction: column;
  gap: 8px;
  padding: 12px 16px;
  background: #f1f5f9;
  border-radius: 8px;
  font-size: 14px;
}

.metric-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 8px;
}

.metric-header strong {
  color: #111827;
}

.metric-header span {
  color: #334155;
  font-weight: 600;
}

.segment-list {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 4px;
  font-size: 13px;
  color: #475569;
}

.segment-tooltip {
  background: rgba(15, 23, 42, 0.9);
  color: #fff;
  border-radius: 999px;
  padding: 4px 10px;
  font-size: 11px;
  border: none;
  box-shadow: 0 10px 25px rgba(15, 23, 42, 0.25);
  pointer-events: none;
}

.total-distance-tooltip {
  background: #fff7ed;
  color: #9a3412;
  border-radius: 999px;
  padding: 6px 14px;
  font-weight: 600;
  font-size: 12px;
  border: 1px solid rgba(251, 146, 60, 0.6);
  box-shadow: 0 12px 30px rgba(249, 115, 22, 0.2);
  pointer-events: none;
}

.empty {
  margin: 0;
  color: #94a3b8;
}

:global(.pm-tooltip) {
  background: rgba(15, 23, 42, 0.85);
  color: #fff;
  border-radius: 4px;
  padding: 4px 8px;
  font-size: 12px;
  border: none;
  box-shadow: none;
}
</style>
