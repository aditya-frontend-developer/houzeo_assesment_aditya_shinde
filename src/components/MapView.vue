<template>
  <div class="w-full h-full bg-gray-50 relative overflow-hidden">
    <l-map
      ref="map"
      :zoom="zoom"
      :center="center"
      class="w-full h-full"
    >
      <l-tile-layer
        url="https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png"
        attribution='&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors'
        layer-type="base"
        name="OpenStreetMap"
      />
      
      <l-marker
        v-for="(marker, index) in markers"
        :key="index"
        :lat-lng="marker.position"
      >
        <l-popup>
          <div class="text-sm min-w-[200px]">
            <div class="font-semibold text-gray-900 mb-1">{{ marker.address }}</div>
            <div class="text-lg font-bold text-blue-600 mb-1">{{ marker.price }}</div>
            <div class="text-xs text-gray-500">{{ marker.property.beds }} Beds · {{ marker.property.baths }} Baths · {{ marker.property.sqft.toLocaleString() }} sqft</div>
          </div>
        </l-popup>
      </l-marker>
    </l-map>

    <div class="absolute bottom-4 left-4 bg-white/95 backdrop-blur-sm p-3 rounded-lg shadow-lg border border-gray-200 z-[1000]">
      <div class="text-xs font-semibold text-gray-700 mb-2">Property Locations</div>
      <div class="flex flex-col gap-1">
        <div v-if="markers.length > 0" class="flex items-center gap-1">
          <div class="w-3 h-3 rounded-full bg-red-500"></div>
          <span class="text-xs text-gray-600">{{ markers.length }} {{ markers.length === 1 ? 'Property' : 'Properties' }}</span>
        </div>
        <div v-else class="flex items-center gap-1">
          <div class="w-3 h-3 rounded-full bg-gray-400"></div>
          <span class="text-xs text-gray-500">No properties found</span>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch } from 'vue'
import { LMap, LTileLayer, LMarker, LPopup } from '@vue-leaflet/vue-leaflet'
import L from 'leaflet'

import icon from 'leaflet/dist/images/marker-icon.png'
import iconShadow from 'leaflet/dist/images/marker-shadow.png'

let DefaultIcon = L.icon({
  iconUrl: icon,
  shadowUrl: iconShadow,
  iconSize: [25, 41],
  iconAnchor: [12, 41],
  popupAnchor: [1, -34],
  shadowSize: [41, 41]
})

L.Marker.prototype.options.icon = DefaultIcon

const props = defineProps({
  properties: {
    type: Array,
    default: () => []
  }
})

const cityCoordinates = {
  'Austin': [30.2672, -97.7431],
  'Henderson': [36.0395, -114.9817],
  'Nashville': [36.1627, -86.7816],
  'Los Angeles': [34.0522, -118.2437],
  'Miami': [25.7617, -80.1918],
  'Seattle': [47.6062, -122.3321],
  'Denver': [39.7392, -104.9903],
  'New York': [40.7128, -74.0060],
  'Chicago': [41.8781, -87.6298],
  'Beverly Hills': [34.0736, -118.4004],
  'San Francisco': [37.7749, -122.4194],
  'Boston': [42.3601, -71.0589],
  'Portland': [45.5152, -122.6784],
  'San Diego': [32.7157, -117.1611],
  'Charleston': [32.7765, -79.9311],
  'Savannah': [32.0809, -81.0912],
  'Philadelphia': [39.9526, -75.1652],
  'Washington': [38.9072, -77.0369],
  'Baltimore': [39.2904, -76.6122],
  'Atlanta': [33.7490, -84.3880],
  'Dallas': [32.7767, -96.7970],
  'Phoenix': [33.4484, -112.0740],
  'Houston': [29.7604, -95.3698],
  'Las Vegas': [36.1699, -115.1398],
  'Orlando': [28.5383, -81.3792],
  'Aspen': [39.1911, -106.8175],
  'Lake Tahoe': [39.0968, -120.0324],
  'Napa Valley': [38.2975, -122.2869],
  'Scottsdale': [33.4942, -111.9211],
  'Malibu': [34.0259, -118.7798],
  'Jackson Hole': [43.4799, -110.7624]
}

const markers = computed(() => {
  return props.properties.map((property, index) => {
    const baseCoords = cityCoordinates[property.city] || [30.2672, -97.7431]
    
    const variation = index * 0.01
    const position = [
      baseCoords[0] + (Math.sin(index) * variation),
      baseCoords[1] + (Math.cos(index) * variation)
    ]
    
    return {
      position,
      address: property.address,
      price: new Intl.NumberFormat('en-US', {
        style: 'currency',
        currency: 'USD',
        minimumFractionDigits: 0,
        maximumFractionDigits: 0
      }).format(property.price),
      property
    }
  })
})

const center = computed(() => {
  if (markers.value.length === 0) {
    return [39.8283, -98.5795]
  }
  
  if (markers.value.length === 1) {
    return markers.value[0].position
  }
  
  const avgLat = markers.value.reduce((sum, m) => sum + m.position[0], 0) / markers.value.length
  const avgLng = markers.value.reduce((sum, m) => sum + m.position[1], 0) / markers.value.length
  
  return [avgLat, avgLng]
})

const zoom = ref(4)
const map = ref(null)

watch(() => props.properties.length, (newLength) => {
  if (newLength === 0) {
    zoom.value = 4
  } else if (newLength === 1) {
    zoom.value = 13
  } else if (newLength <= 5) {
    zoom.value = 6
  } else if (newLength <= 15) {
    zoom.value = 5
  } else {
    zoom.value = 4
  }
}, { immediate: true })
</script>

<style>
.leaflet-container {
  height: 100%;
  width: 100%;
  z-index: 1;
}

.leaflet-control {
  z-index: 1000;
}
</style>

