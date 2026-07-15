<template>
  <div class="container">
    <h1>📍 LocalHub 서울 지역 정보 목록</h1>
    
    <div class="category-buttons">
      <button 
        v-for="cat in categories" 
        :key="cat.id"
        @click="handleCategoryChange(cat.id)"
        :class="{ active: selectedCategory === cat.id }"
        class="cat-btn"
        :disabled="loading"
      >
        {{ cat.name }}
      </button>
    </div>

    <div v-if="loading" class="loading">
      <p>📍 데이터를 불러오는 중입니다...</p>
    </div>
    
    <div v-else-if="currentData.length > 0" class="info-section">
      <p class="info-text">총 {{ currentData.length }}개의 정보</p>
      <ul class="data-list">
        <li v-for="(item, index) in currentData" :key="index" class="data-item" @click="selectLocation(item)">
          <strong class="title">{{ item.title }}</strong>
          <p class="address">📍 {{ item.addr1 }}</p>
          <p v-if="item.tel" class="tel">📞 {{ item.tel }}</p>
          <img v-if="item.firstimage" :src="item.firstimage" :alt="item.title" class="thumbnail">
        </li>
      </ul>
    </div>
    <div v-else class="empty-state">
      <p>데이터가 없습니다.</p>
    </div>

    <!-- 지도 모달 -->
    <div v-if="selectedLocationItem" class="map-modal" @click="closeMap">
      <div class="map-container" @click.stop>
        <button class="close-btn" @click="closeMap">✕</button>
        <h2>{{ selectedLocationItem.title }}</h2>
        <div id="map" class="map"></div>
        <p class="map-address">{{ selectedLocationItem.addr1 }}</p>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import L from 'leaflet'
import 'leaflet/dist/leaflet.css'

const categories = [
  { id: 'tourist', name: '관광지', file: '서울_관광지.json' },
  { id: 'sports', name: '레포츠', file: '서울_레포츠.json' },
  { id: 'culture', name: '문화시설', file: '서울_문화시설.json' },
  { id: 'shopping', name: '쇼핑', file: '서울_쇼핑.json' },
  { id: 'accommodation', name: '숙박', file: '서울_숙박.json' },
  { id: 'course', name: '여행코스', file: '서울_여행코스.json' },
  { id: 'festival', name: '축제공연행사', file: '서울_축제공연행사.json' }
]

const selectedCategory = ref('tourist')
const loading = ref(false)
const dataMap = ref({})
const selectedLocationItem = ref(null)
let map = null

const currentData = computed(() => {
  return (dataMap.value[selectedCategory.value] || []).slice(0, 10)
})

const loadData = async (category) => {
  if (dataMap.value[category]) return

  loading.value = true
  try {
    const filePath = categories.find(c => c.id === category)?.file
    if (!filePath) throw new Error('파일을 찾을 수 없습니다.')

    const response = await fetch(`./seoul_data.json/${filePath}`)
    if (!response.ok) throw new Error('네트워크 응답 오류')

    const data = await response.json()
    dataMap.value[category] = data.items || []
  } catch (error) {
    console.error('데이터 로드 실패:', error)
    dataMap.value[category] = []
  } finally {
    loading.value = false
  }
}

const handleCategoryChange = (categoryId) => {
  selectedCategory.value = categoryId
  loadData(categoryId)
}

// 장소 선택 시 지도 표시
const selectLocation = (item) => {
  selectedLocationItem.value = item
  
  // 다음 틱에서 맵 초기화 (DOM이 렌더링된 후)
  setTimeout(() => {
    initMap(item)
  }, 0)
}

// 지도 초기화
const initMap = (item) => {
  const lat = parseFloat(item.mapy)
  const lng = parseFloat(item.mapx)

  if (isNaN(lat) || isNaN(lng)) {
    console.error('잘못된 좌표:', lat, lng)
    return
  }

  // 기존 지도가 있으면 제거
  if (map) {
    map.remove()
  }

  // 새 지도 생성
  map = L.map('map').setView([lat, lng], 15)

  L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
    maxZoom: 19,
    attribution: '&copy; <a href="https://www.openstreetmap.org/">OpenStreetMap</a>'
  }).addTo(map)

  // 마커 추가
  L.marker([lat, lng])
    .bindPopup(item.title)
    .addTo(map)
    .openPopup()
}

const closeMap = () => {
  selectedLocationItem.value = null
  if (map) {
    map.remove()
    map = null
  }
}

onMounted(() => {
  loadData('tourist')
})
</script>

<style scoped>
.container {
  max-width: 900px;
  margin: 0 auto;
  padding: 20px;
  font-family: Arial, sans-serif;
}

h1 {
  color: #2c3e50;
  border-bottom: 3px solid #42b983;
  padding-bottom: 15px;
  margin-bottom: 25px;
}

.category-buttons {
  display: flex;
  gap: 10px;
  margin-bottom: 25px;
  flex-wrap: wrap;
}

.cat-btn {
  padding: 10px 16px;
  border: 2px solid #e9ecef;
  background-color: #f8f9fa;
  color: #34495e;
  border-radius: 20px;
  cursor: pointer;
  font-size: 0.95rem;
  transition: all 0.3s ease;
}

.cat-btn:hover:not(:disabled) {
  background-color: #e9ecef;
  transform: translateY(-2px);
}

.cat-btn.active {
  background-color: #42b983;
  color: white;
  border-color: #42b983;
}

.cat-btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.loading {
  text-align: center;
  padding: 40px 20px;
  color: #7f8c8d;
  font-size: 1.1rem;
}

.info-section {
  margin-top: 20px;
}

.info-text {
  color: #7f8c8d;
  font-size: 0.95rem;
  margin-bottom: 15px;
}

.data-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.data-item {
  background-color: #f8f9fa;
  border: 1px solid #e9ecef;
  border-radius: 8px;
  padding: 15px;
  margin-bottom: 15px;
  transition: all 0.3s ease;
  cursor: pointer;
}

.data-item:hover {
  box-shadow: 0 4px 12px rgba(66, 185, 131, 0.1);
  transform: translateY(-2px);
}

.title {
  font-size: 1.2rem;
  color: #2c3e50;
  margin-bottom: 8px;
  display: block;
}

.address {
  margin: 8px 0;
  font-size: 0.9rem;
  color: #7f8c8d;
}

.tel {
  margin: 5px 0;
  font-size: 0.9rem;
  color: #e74c3c;
}

.thumbnail {
  margin-top: 10px;
  width: 100%;
  max-height: 200px;
  object-fit: cover;
  border-radius: 6px;
}

.empty-state {
  text-align: center;
  padding: 40px 20px;
  color: #95a5a6;
  font-size: 1.1rem;
}

/* 지도 모달 스타일 */
.map-modal {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
}

.map-container {
  background: white;
  border-radius: 10px;
  width: 90%;
  max-width: 700px;
  padding: 20px;
  position: relative;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.3);
}

.close-btn {
  position: absolute;
  top: 15px;
  right: 15px;
  background: none;
  border: none;
  font-size: 28px;
  cursor: pointer;
  color: #95a5a6;
  transition: color 0.3s;
}

.close-btn:hover {
  color: #2c3e50;
}

.map-container h2 {
  margin: 0 0 15px 0;
  color: #2c3e50;
}

.map {
  width: 100%;
  height: 400px;
  border-radius: 8px;
  margin-bottom: 15px;
}

.map-address {
  color: #7f8c8d;
  margin: 0;
  font-size: 0.95rem;
}
</style>