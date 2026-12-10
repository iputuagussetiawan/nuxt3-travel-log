<script setup>
import { ref } from 'vue'
import { MAP_CENTER, MAP_BOUNDS, MAP_INPUT_CENTER, SHOW_MARKER_ON_PAGES } from '~/lib/constants'
import MapPinMarker from './MapPinMarker.vue'

const map = ref(null)
const route = useRoute()
const colorMode = useColorMode()
const lightMap = 'https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png'
const darkMap = 'https://{s}.basemaps.cartocdn.com/dark_all/{z}/{x}/{y}{r}.png'

const mapStore = useMapStore()
const mapStoreTwo = useMapStoreTwo()
const mapUrl = computed(() => (colorMode.value === 'dark' ? darkMap : lightMap))

// 🗺️ Fit map to all markers, or reset to global view when no markers
const fitToMarkers = async () => {
    const L = await import('leaflet')
    const leafletMap = map.value?.leafletObject
    if (!leafletMap) return
    // A location was just created: zoom to it (and highlight it) instead of fitting everything
    if (mapStore.focusPoint) {
        mapStore.navigateToMarker(mapStore.focusPoint)
        mapStore.focusPoint = null
        return
    }
    const points = mapStore.mapPoints
    if (!points.length) {
        leafletMap.setView(MAP_CENTER, 2, { animate: true })
        return
    }
    const bounds = L.latLngBounds(points.map((p) => [Number(p.lat), Number(p.long)]))
    leafletMap.fitBounds([bounds._northEast, bounds._southWest], {
        padding: [50, 50]
    })
}

const setMapOnStore = async () => {
    const leafletMap = map.value?.leafletObject
    if (leafletMap) mapStore.setMap(leafletMap)
}

// 🚀 When map is ready
onMounted(async () => {
    await nextTick()
    setTimeout(() => {
        setMapOnStore()
        fitToMarkers()
    }, 500)
})

// 🔁 Refit when markers settle (debounced to avoid flicker on route change)
let refitTimer = null
watch(
    () => mapStore.mapPoints,
    () => {
        clearTimeout(refitTimer)
        refitTimer = setTimeout(() => fitToMarkers(), 400)
    },
    { deep: true }
)

// 🔁 On route change: manage addedPoint only — let watch(mapPoints) handle refitting
watch(
    () => route.name,
    (newName) => {
        const name = newName?.toString() || ''
        // Drop a pending zoom if the user went somewhere other than the list
        if (name !== 'dashboard-locations') mapStore.focusPoint = null
        if (SHOW_MARKER_ON_PAGES.has(name)) {
            // Ensure draggable picker exists immediately
            if (!mapStore.addedPoint) {
                mapStore.addedPoint = {
                    id: 'input-only',
                    slug: 'input-only',
                    name: 'Added Point',
                    description: '',
                    lat: String(MAP_INPUT_CENTER[0]),
                    long: String(MAP_INPUT_CENTER[1])
                }
            }
            // Fly to input center with smooth animation
            const leafletMap = map.value?.leafletObject
            if (leafletMap) {
                leafletMap.flyTo(MAP_INPUT_CENTER, 5, {
                    animate: true,
                    duration: 1.2
                })
            }
        } else {
            // Just reset addedPoint — watch(mapPoints) will refit when new data arrives
            mapStore.addedPoint = null
        }
    }
)

function updatePoint(location) {
    if (mapStore.addedPoint) {
        mapStore.addedPoint.lat = location.lat
        mapStore.addedPoint.long = location.lng
    }
}

function onDoubleClick(location) {
    if (mapStore.addedPoint) {
        mapStore.addedPoint.lat = location.latlng.lat
        mapStore.addedPoint.long = location.latlng.lng
    }
}
</script>

<template>
    <div class="fixed inset-0" style="z-index: 0">
        <LMap
            ref="map"
            style="height: 100%; width: 100%"
            :options="{ zoomControl: false }"
            :zoom="2"
            :min-zoom="2"
            :max-bounds="MAP_BOUNDS"
            :center="MAP_CENTER"
            :use-global-leaflet="false"
            @click="onDoubleClick($event)"
        >
            <LTileLayer
                :url="mapUrl"
                attribution="&copy; <a href='https://www.openstreetmap.org/'>OpenStreetMap</a> contributors"
            />

            <!-- All location markers -->
            <LMarker
                v-for="point in mapStore.mapPoints"
                :key="point.id"
                :lat-lng="[point.lat, point.long]"
            >
                <LIcon
                    :icon-size="[30, 30]"
                    :icon-anchor="[15, 30]"
                    :popup-anchor="[0, -30]"
                    class-name="my-custom-marker"
                >
                    <div>
                        <MapPinMarker
                            :label="point.name"
                            :active="mapStore.selectedPoint?.id === point.id"
                        />
                    </div>
                </LIcon>
                <LPopup>
                    <div>
                        <h3 class="mb-1 text-2xl">{{ point.name }}</h3>
                        <div v-if="point.description" class="m-0 text-sm">
                            {{ point.description }}
                        </div>
                    </div>
                </LPopup>
            </LMarker>

            <!-- Draggable input marker (add/edit pages only) -->
            <LMarker
                v-if="SHOW_MARKER_ON_PAGES.has(route.name?.toString() || '') && mapStore.addedPoint"
                :lat-lng="[mapStore.addedPoint.lat, mapStore.addedPoint.long]"
                draggable
                @update:lat-lng="updatePoint($event)"
            >
                <LIcon
                    :icon-size="[40, 40]"
                    :icon-anchor="[20, 40]"
                    :popup-anchor="[0, -40]"
                    class-name="my-custom-marker"
                >
                    <div>
                        <MapPinMarker :active="false" :use-for-input="true" />
                    </div>
                </LIcon>
            </LMarker>
        </LMap>
    </div>
</template>
