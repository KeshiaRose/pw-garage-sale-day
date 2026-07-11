<script setup>
import { ref, onMounted, onUnmounted, watch, nextTick } from 'vue'

const props = defineProps({
  listings: Array,
  selectedId: Number,
  isDark: Boolean,
  savedIds: Set,
  hasSaleNumbers: Boolean,
  hideVisited: Boolean,
  mapVisible: { type: Boolean, default: true },
})

const emit = defineEmits(['select', 'toggle-hide-visited'])

const mapEl = ref(null)
let L = null
let map = null
let tileLayer = null
let markerGroup = null
let markerMap = {}
let prevSelectedId = null
let userMarker = null
let geoWatchId = null

const locationTracking = ref(false)
const locationDenied = ref(false)
const locationPreference = localStorage.getItem('locationTracking') === 'true'

onMounted(async () => {
  try {
    const leaflet = await import('leaflet')
    await import('leaflet/dist/leaflet.css')
    L = leaflet.default
  } catch {
    console.warn('Leaflet not installed — run: npm install leaflet')
    return
  }

  map = L.map(mapEl.value, {
    center: [47.67, -122.35],
    zoom: 13,
    zoomControl: true,
  })

  tileLayer = makeTileLayer(props.isDark)
  tileLayer.addTo(map)

  markerGroup = L.layerGroup().addTo(map)
  map.on('click', () => emit('select', null))
  renderMarkers()
  fitToMarkers()

  if (locationPreference) toggleLocationTracking()
})

onUnmounted(() => {
  stopTracking()
  map?.remove()
})

watch(() => props.listings, renderMarkers)
watch(() => props.savedIds, renderMarkers)

watch(() => props.mapVisible, (visible) => {
  if (visible && map) nextTick(() => map.invalidateSize())
})

watch(() => props.isDark, (dark) => {
  if (!map || !L) return
  tileLayer.remove()
  tileLayer = makeTileLayer(dark)
  tileLayer.addTo(map)
})

watch(() => props.selectedId, (id) => {
  if (prevSelectedId !== null && markerMap[prevSelectedId]) {
    const wasSaved = props.savedIds?.has(prevSelectedId) ?? false
    markerMap[prevSelectedId].setIcon(makeIcon(false, wasSaved))
  }
  if (id !== null && markerMap[id]) {
    const isSaved = props.savedIds?.has(id) ?? false
    markerMap[id].setIcon(makeIcon(true, isSaved))
    markerMap[id].openPopup()
  }
  prevSelectedId = id
})

function fitToMarkers() {
  if (!L || !map || !props.listings.length) return
  const latLngs = props.listings.filter(l => l.lat && l.lng).map(l => [l.lat, l.lng])
  if (latLngs.length > 0) map.fitBounds(L.latLngBounds(latLngs), { padding: [40, 40], maxZoom: 15 })
}

function updateUserMarker(lat, lng) {
  if (!L || !map) return
  if (userMarker) {
    userMarker.setLatLng([lat, lng])
  } else {
    userMarker = L.marker([lat, lng], {
      icon: L.divIcon({
        className: '',
        html: `<div style="width:14px;height:14px;border-radius:50%;background:#3b82f6;border:2.5px solid white;box-shadow:0 1px 6px rgba(59,130,246,0.6)"></div>`,
        iconSize: [14, 14],
        iconAnchor: [7, 7],
      }),
      zIndexOffset: 1000,
      interactive: false,
    }).addTo(map)
  }
}

function stopTracking() {
  if (geoWatchId !== null) {
    navigator.geolocation.clearWatch(geoWatchId)
    geoWatchId = null
  }
  if (userMarker) {
    userMarker.remove()
    userMarker = null
  }
  locationTracking.value = false
  localStorage.setItem('locationTracking', 'false')
}

function toggleLocationTracking() {
  if (locationTracking.value) {
    stopTracking()
    return
  }
  if (!navigator.geolocation) return
  locationDenied.value = false
  navigator.geolocation.getCurrentPosition(
    ({ coords }) => {
      locationTracking.value = true
      localStorage.setItem('locationTracking', 'true')
      map.flyTo([coords.latitude, coords.longitude], Math.max(map.getZoom(), 15), { duration: 1.5 })
      updateUserMarker(coords.latitude, coords.longitude)
      geoWatchId = navigator.geolocation.watchPosition(
        ({ coords: c }) => updateUserMarker(c.latitude, c.longitude),
        err => console.warn('Geolocation error:', err.message),
        { enableHighAccuracy: true, maximumAge: 5000 }
      )
    },
    () => {
      locationDenied.value = true
      localStorage.setItem('locationTracking', 'false')
    },
    { enableHighAccuracy: true, timeout: 10000 }
  )
}

function makeTileLayer(dark) {
  const url = dark
    ? 'https://{s}.basemaps.cartocdn.com/dark_all/{z}/{x}/{y}{r}.png'
    : 'https://{s}.basemaps.cartocdn.com/rastertiles/voyager/{z}/{x}/{y}{r}.png'
  return L.tileLayer(url, {
    attribution: '© <a href="https://openstreetmap.org">OpenStreetMap</a> © <a href="https://carto.com/attributions">CARTO</a>',
    maxZoom: 19,
  })
}

function makeIcon(selected = false, saved = false) {
  if (saved) {
    const color = selected ? '#2B2A50' : '#F5A623'
    const stroke = selected ? '#F5A623' : 'white'
    return L.divIcon({
      className: '',
      html: `<svg width="22" height="22" viewBox="0 0 24 24" fill="${color}" stroke="${stroke}" stroke-width="1.5" style="filter:drop-shadow(0 1px 3px rgba(0,0,0,0.45));display:block"><path stroke-linecap="round" stroke-linejoin="round" d="M11.049 2.927c.3-.921 1.603-.921 1.902 0l1.519 4.674a1 1 0 00.95.69h4.915c.969 0 1.371 1.24.588 1.81l-3.976 2.888a1 1 0 00-.363 1.118l1.518 4.674c.3.922-.755 1.688-1.538 1.118l-3.976-2.888a1 1 0 00-1.176 0l-3.976 2.888c-.783.57-1.838-.197-1.538-1.118l1.518-4.674a1 1 0 00-.363-1.118l-3.976-2.888c-.784-.57-.38-1.81.588-1.81h4.914a1 1 0 00.951-.69l1.519-4.674z"/></svg>`,
      iconSize: [22, 22],
      iconAnchor: [11, 11],
    })
  }
  const bg = selected ? '#2B2A50' : '#E8705C'
  const size = selected ? 14 : 10
  return L.divIcon({
    className: '',
    html: `<div style="width:${size}px;height:${size}px;border-radius:50%;background:${bg};border:2px solid white;box-shadow:0 1px 4px rgba(0,0,0,0.35)"></div>`,
    iconSize: [size, size],
    iconAnchor: [size / 2, size / 2],
  })
}

function renderMarkers() {
  if (!L || !markerGroup) return
  markerGroup.clearLayers()
  markerMap = {}
  prevSelectedId = null

  for (const listing of props.listings) {
    const isSelected = listing.id === props.selectedId
    const isSaved = props.savedIds?.has(listing.id) ?? false
    const marker = L.marker([listing.lat, listing.lng], { icon: makeIcon(isSelected, isSaved) })

    const numLabel = props.hasSaleNumbers && listing.saleNumber != null
      ? `<span style="color:#E8705C">#${String(listing.saleNumber).padStart(3, '0')}</span> `
      : ''
    const mapsUrl = `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(listing.fullAddress + ', Seattle, WA')}`
    marker.bindPopup(
      `<div style="font-family:'Nunito',system-ui,sans-serif;min-width:180px;max-width:260px">
        <div style="font-weight:700;font-size:13px;margin-bottom:3px">
          ${numLabel}${listing.address}
        </div>
        ${listing.description ? `<div style="font-size:12px;color:#78716c;line-height:1.4;margin-bottom:6px">${listing.description}</div>` : '<div style="margin-bottom:6px"></div>'}
        <a href="${mapsUrl}" target="_blank" rel="noopener" style="font-size:11px;color:#E8705C;text-decoration:none;display:inline-flex;align-items:center;gap:3px;font-weight:600">
          <svg width="11" height="11" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14"/></svg>
          Google Maps
        </a>
      </div>`,
      { maxWidth: 300 }
    )

    marker.on('click', () => emit('select', listing.id))
    markerGroup.addLayer(marker)
    markerMap[listing.id] = marker
  }
}
</script>

<template>
  <div class="relative w-full h-full">
    <div ref="mapEl" class="w-full h-full" />

    <!-- Map overlay buttons (top-right) -->
    <div class="absolute top-3 right-3 z-[1000] flex flex-col gap-1.5">

      <!-- Location tracking toggle -->
      <button v-if="!locationDenied" @click="toggleLocationTracking"
        :title="locationTracking ? 'Stop following my location' : 'Follow my location'"
        :class="locationTracking
          ? 'bg-blue-500 text-white border-blue-500 shadow-md'
          : 'bg-white text-stone-500 border-stone-300 hover:text-blue-500 hover:border-blue-400'"
        class="w-9 h-9 flex items-center justify-center rounded-lg border-2 transition-colors cursor-pointer shadow">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
            d="M12 2C8.13 2 5 5.13 5 9c0 5.25 7 13 7 13s7-7.75 7-13c0-3.87-3.13-7-7-7zm0 9.5c-1.38 0-2.5-1.12-2.5-2.5S10.62 6.5 12 6.5s2.5 1.12 2.5 2.5S13.38 11.5 12 11.5z" />
        </svg>
      </button>

      <!-- Permission denied hint -->
      <div v-if="locationDenied"
        class="bg-white border border-stone-200 rounded-lg px-2.5 py-1.5 text-xs text-stone-500 shadow flex items-center gap-1.5 max-w-[160px]">
        <svg class="w-3.5 h-3.5 shrink-0 text-amber-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
            d="M12 9v2m0 4h.01M12 3a9 9 0 100 18A9 9 0 0012 3z" />
        </svg>
        Location access denied
      </div>

      <!-- Hide visited toggle -->
      <button @click="emit('toggle-hide-visited')"
        :title="hideVisited ? 'Show visited sales' : 'Hide visited sales'"
        :class="hideVisited
          ? 'bg-emerald-500 text-white border-emerald-500 shadow-md'
          : 'bg-white text-stone-500 border-stone-300 hover:text-emerald-500 hover:border-emerald-400'"
        class="w-9 h-9 flex items-center justify-center rounded-lg border-2 transition-colors cursor-pointer shadow">
        <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <circle cx="12" cy="12" r="10" />
          <polyline stroke-linecap="round" stroke-linejoin="round" points="7,12.5 10.5,16 17,8.5" />
        </svg>
      </button>

    </div>
  </div>
</template>
