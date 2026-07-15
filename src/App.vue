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
        <li v-for="(item, index) in currentData" :key="index" class="data-item">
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
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'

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

const currentData = computed(() => {
  return (dataMap.value[selectedCategory.value] || []).slice(0, 10)
})

// 데이터 로드 함수
const loadData = async (category) => {
  // 이미 로드된 데이터가 있으면 재로드 안 함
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

// 카테고리 변경 핸들러
const handleCategoryChange = (categoryId) => {
  selectedCategory.value = categoryId
  loadData(categoryId)
}

// 컴포넌트 마운트 시 첫 번째 카테고리 데이터 로드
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
  transition: box-shadow 0.3s ease;
}

.data-item:hover {
  box-shadow: 0 4px 12px rgba(66, 185, 131, 0.1);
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
</style>