<template>
  <view class="container">
    <!-- 设备状态区域 -->
    <view class="status-section">
      <view class="device-status-card">
        <view class="device-icon-wrapper">
          <view class="device-icon" :class="{ active: isActive }">
            <image src="/static/images/ic_device.png" mode="aspectFit" class="icon-img"></image>
          </view>
          <view class="status-badge" :class="isConnected ? 'connected' : 'disconnected'">
            <text class="badge-text">{{ isConnected ? '已连接' : '未连接' }}</text>
          </view>
        </view>
        <text class="device-name">{{ deviceName }}</text>
        <text class="device-type" v-if="isVirtual">虚拟模式</text>
        <text class="device-type" v-else>智能脉冲刺激仪</text>
      </view>
    </view>

    <!-- 开始/停止按钮 -->
    <view class="control-section">
      <view 
        class="start-btn" 
        :class="{ active: isActive }"
        @click="toggleActive"
      >
        <text class="start-btn-text">{{ isActive ? '停止' : '开始' }}</text>
      </view>
      
      <view class="time-display" v-if="isActive">
        <text class="time-label">已运行</text>
        <text class="time-value">{{ formatTime(remainingTime) }}</text>
      </view>
    </view>

    <!-- 按摩方式选择 -->
    <view class="mode-section">
      <view class="section-header">
        <text class="section-title">按摩方式</text>
      </view>
      
      <view class="mode-list">
        <view 
          class="mode-item" 
          :class="{ active: currentMode === 'relax' }"
          @click="selectMode('relax')"
        >
          <view class="mode-icon">
            <text class="icon-text">🌿</text>
          </view>
          <text class="mode-name">日常放松</text>
          <text class="mode-desc">舒缓模式，适合日常放松</text>
        </view>
        
        <view 
          class="mode-item" 
          :class="{ active: currentMode === 'time' }"
          @click="selectMode('time')"
        >
          <view class="mode-icon time">
            <text class="icon-text">⏰</text>
          </view>
          <text class="mode-name">时间调整</text>
          <text class="mode-desc">自定义按摩时间和强度</text>
        </view>
      </view>
    </view>

    <!-- 力度调节 -->
    <view class="intensity-section" v-if="currentMode === 'time'">
      <view class="section-header">
        <text class="section-title">力度调节</text>
        <text class="intensity-value">{{ currentIntensity }} 级</text>
      </view>
      
      <view class="intensity-control">
        <view class="intensity-btn" @click="decreaseIntensity">
          <image src="/static/images/ic_minus.png" mode="aspectFit" class="btn-icon"></image>
        </view>
        
        <view class="intensity-slider">
          <view class="slider-track">
            <view 
              class="slider-fill" 
              :style="{ width: (currentIntensity / maxIntensity) * 100 + '%' }"
            ></view>
          </view>
          <view class="slider-marks">
            <view 
              v-for="i in maxIntensity" 
              :key="i" 
              class="slider-mark"
              :class="{ active: i <= currentIntensity }"
              @click="setIntensity(i)"
            >
            </view>
          </view>
        </view>
        
        <view class="intensity-btn" @click="increaseIntensity">
          <image src="/static/images/ic_plus.png" mode="aspectFit" class="btn-icon"></image>
        </view>
      </view>
      
      <view class="intensity-desc">
        <text class="desc-text">{{ intensityDescription }}</text>
      </view>
    </view>

    <!-- 时间调节（仅时间调整模式） -->
    <view class="time-section" v-if="currentMode === 'time'">
      <view class="section-header">
        <text class="section-title">按摩时间</text>
      </view>
      
      <view class="time-options">
        <view 
          class="time-option" 
          :class="{ active: currentTime === 5 }"
          @click="setTime(5)"
        >
          <text class="time-num">5</text>
          <text class="time-unit">分钟</text>
        </view>
        <view 
          class="time-option" 
          :class="{ active: currentTime === 10 }"
          @click="setTime(10)"
        >
          <text class="time-num">10</text>
          <text class="time-unit">分钟</text>
        </view>
        <view 
          class="time-option" 
          :class="{ active: currentTime === 15 }"
          @click="setTime(15)"
        >
          <text class="time-num">15</text>
          <text class="time-unit">分钟</text>
        </view>
        <view 
          class="time-option" 
          :class="{ active: currentTime === 20 }"
          @click="setTime(20)"
        >
          <text class="time-num">20</text>
          <text class="time-unit">分钟</text>
        </view>
      </view>
    </view>

    <!-- 底部重新连接按钮 -->
    <view class="footer-section">
      <view class="reconnect-btn" @click="reconnect">
        <text class="reconnect-text">重新连接</text>
      </view>
    </view>
  </view>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'

const isVirtual = ref(false)
const deviceName = ref('智能脉冲刺激仪')
const isConnected = ref(true)
const isActive = ref(false)
const currentMode = ref('relax')
const currentIntensity = ref(5)
const maxIntensity = ref(10)
const currentTime = ref(10)
const remainingTime = ref(0)
let timer = null

const intensityDescription = computed(() => {
  if (currentIntensity.value <= 3) {
    return '轻柔模式 - 适合初次使用'
  } else if (currentIntensity.value <= 6) {
    return '舒适模式 - 适合日常放松'
  } else if (currentIntensity.value <= 8) {
    return '强劲模式 - 适合深度按摩'
  } else {
    return '强力模式 - 适合高强度需求'
  }
})

const formatTime = (seconds) => {
  const mins = Math.floor(seconds / 60)
  const secs = seconds % 60
  return `${mins.toString().padStart(2, '0')}:${secs.toString().padStart(2, '0')}`
}

const toggleActive = () => {
  if (!isConnected.value) {
    uni.showToast({
      title: '请先连接设备',
      icon: 'none'
    })
    return
  }
  
  isActive.value = !isActive.value
  
  if (isActive.value) {
    remainingTime.value = currentTime.value * 60
    startTimer()
    uni.showToast({
      title: '设备已启动',
      icon: 'success'
    })
  } else {
    stopTimer()
    uni.showToast({
      title: '设备已停止',
      icon: 'success'
    })
  }
}

const startTimer = () => {
  timer = setInterval(() => {
    if (remainingTime.value > 0) {
      remainingTime.value--
    } else {
      isActive.value = false
      stopTimer()
      uni.showToast({
        title: '按摩已完成',
        icon: 'success'
      })
    }
  }, 1000)
}

const stopTimer = () => {
  if (timer) {
    clearInterval(timer)
    timer = null
  }
}

const selectMode = (mode) => {
  currentMode.value = mode
  if (mode === 'relax') {
    currentIntensity.value = 5
    currentTime.value = 10
  }
}

const increaseIntensity = () => {
  if (currentIntensity.value < maxIntensity.value) {
    currentIntensity.value++
  }
}

const decreaseIntensity = () => {
  if (currentIntensity.value > 1) {
    currentIntensity.value--
  }
}

const setIntensity = (value) => {
  currentIntensity.value = value
}

const setTime = (minutes) => {
  currentTime.value = minutes
}

const reconnect = () => {
  uni.showLoading({
    title: '正在重新连接...'
  })
  
  setTimeout(() => {
    uni.hideLoading()
    isConnected.value = true
    uni.showToast({
      title: '连接成功',
      icon: 'success'
    })
  }, 2000)
}

onMounted(() => {
  const pages = getCurrentPages()
  const currentPage = pages[pages.length - 1]
  const options = currentPage.options
  
  if (options.isVirtual === 'true') {
    isVirtual.value = true
    deviceName.value = '虚拟设备'
  }
  
  if (options.deviceName) {
    deviceName.value = decodeURIComponent(options.deviceName)
  }
})

onUnmounted(() => {
  stopTimer()
})
</script>

<style scoped>
.container {
  min-height: 100vh;
  background-color: #f5f5f5;
  padding-bottom: 120rpx;
}

/* 设备状态区域 */
.status-section {
  padding: 30rpx;
}

.device-status-card {
  background-color: #ffffff;
  border-radius: 20rpx;
  padding: 40rpx;
  text-align: center;
  box-shadow: 0 4rpx 16rpx rgba(0, 0, 0, 0.08);
}

.device-icon-wrapper {
  position: relative;
  display: inline-block;
  margin-bottom: 30rpx;
}

.device-icon {
  width: 140rpx;
  height: 140rpx;
  background-color: #f0f0f0;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s ease;
}

.device-icon.active {
  background: linear-gradient(135deg, #4A90E2 0%, #357ABD 100%);
  animation: pulse-glow 2s ease-in-out infinite;
}

@keyframes pulse-glow {
  0%, 100% {
    box-shadow: 0 0 0 0 rgba(74, 144, 226, 0.4);
  }
  50% {
    box-shadow: 0 0 0 20rpx rgba(74, 144, 226, 0);
  }
}

.icon-img {
  width: 80rpx;
  height: 80rpx;
}

.status-badge {
  position: absolute;
  bottom: 0;
  right: -10rpx;
  padding: 6rpx 20rpx;
  border-radius: 20rpx;
}

.status-badge.connected {
  background-color: #4cd964;
}

.status-badge.disconnected {
  background-color: #999999;
}

.badge-text {
  font-size: 20rpx;
  color: #ffffff;
  font-weight: bold;
}

.device-name {
  font-size: 36rpx;
  font-weight: bold;
  color: #333333;
  display: block;
  margin-bottom: 10rpx;
}

.device-type {
  font-size: 26rpx;
  color: #999999;
}

/* 控制区域 */
.control-section {
  padding: 20rpx 30rpx;
  text-align: center;
}

.start-btn {
  width: 200rpx;
  height: 200rpx;
  background-color: #e0e0e0;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto 20rpx;
  transition: all 0.3s ease;
}

.start-btn.active {
  background: linear-gradient(135deg, #4A90E2 0%, #357ABD 100%);
  box-shadow: 0 8rpx 24rpx rgba(74, 144, 226, 0.4);
}

.start-btn-text {
  font-size: 36rpx;
  color: #ffffff;
  font-weight: bold;
}

.time-display {
  margin-top: 20rpx;
}

.time-label {
  font-size: 24rpx;
  color: #999999;
  display: block;
  margin-bottom: 8rpx;
}

.time-value {
  font-size: 48rpx;
  font-weight: bold;
  color: #4A90E2;
  font-family: 'Courier New', monospace;
}

/* 按摩方式区域 */
.mode-section {
  padding: 30rpx;
}

.section-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 20rpx;
}

.section-title {
  font-size: 30rpx;
  font-weight: bold;
  color: #333333;
}

.intensity-value {
  font-size: 28rpx;
  color: #4A90E2;
  font-weight: bold;
}

.mode-list {
  display: flex;
  justify-content: space-between;
}

.mode-item {
  width: 48%;
  background-color: #ffffff;
  border-radius: 16rpx;
  padding: 30rpx 20rpx;
  text-align: center;
  border: 2rpx solid transparent;
  transition: all 0.3s ease;
  box-shadow: 0 4rpx 12rpx rgba(0, 0, 0, 0.08);
}

.mode-item.active {
  border-color: #4A90E2;
  background-color: #e3f2fd;
}

.mode-icon {
  width: 80rpx;
  height: 80rpx;
  background-color: #e8f5e9;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto 20rpx;
}

.mode-icon.time {
  background-color: #fff3e0;
}

.icon-text {
  font-size: 40rpx;
}

.mode-name {
  font-size: 28rpx;
  font-weight: bold;
  color: #333333;
  display: block;
  margin-bottom: 8rpx;
}

.mode-desc {
  font-size: 22rpx;
  color: #999999;
}

/* 力度调节区域 */
.intensity-section {
  padding: 20rpx 30rpx;
}

.intensity-control {
  display: flex;
  align-items: center;
  justify-content: space-between;
  background-color: #ffffff;
  border-radius: 16rpx;
  padding: 30rpx;
  box-shadow: 0 4rpx 12rpx rgba(0, 0, 0, 0.08);
}

.intensity-btn {
  width: 80rpx;
  height: 80rpx;
  background: linear-gradient(135deg, #4A90E2 0%, #357ABD 100%);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.btn-icon {
  width: 40rpx;
  height: 40rpx;
}

.intensity-slider {
  flex: 1;
  margin: 0 30rpx;
}

.slider-track {
  height: 12rpx;
  background-color: #e0e0e0;
  border-radius: 6rpx;
  overflow: hidden;
  margin-bottom: 16rpx;
}

.slider-fill {
  height: 100%;
  background: linear-gradient(90deg, #4A90E2, #357ABD);
  border-radius: 6rpx;
  transition: width 0.2s ease;
}

.slider-marks {
  display: flex;
  justify-content: space-between;
}

.slider-mark {
  width: 20rpx;
  height: 20rpx;
  border-radius: 50%;
  background-color: #e0e0e0;
  transition: all 0.2s ease;
}

.slider-mark.active {
  background-color: #4A90E2;
}

.intensity-desc {
  text-align: center;
  margin-top: 20rpx;
}

.desc-text {
  font-size: 24rpx;
  color: #666666;
}

/* 时间调节区域 */
.time-section {
  padding: 20rpx 30rpx;
}

.time-options {
  display: flex;
  justify-content: space-between;
  background-color: #ffffff;
  border-radius: 16rpx;
  padding: 30rpx;
  box-shadow: 0 4rpx 12rpx rgba(0, 0, 0, 0.08);
}

.time-option {
  width: 22%;
  text-align: center;
  padding: 20rpx 10rpx;
  border-radius: 12rpx;
  border: 2rpx solid #e0e0e0;
  transition: all 0.3s ease;
}

.time-option.active {
  border-color: #4A90E2;
  background-color: #e3f2fd;
}

.time-num {
  font-size: 36rpx;
  font-weight: bold;
  color: #333333;
  display: block;
}

.time-unit {
  font-size: 20rpx;
  color: #999999;
  margin-top: 4rpx;
  display: block;
}

/* 底部区域 */
.footer-section {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  padding: 20rpx 30rpx;
  background-color: #ffffff;
  box-shadow: 0 -4rpx 12rpx rgba(0, 0, 0, 0.08);
  padding-bottom: calc(20rpx + env(safe-area-inset-bottom));
}

.reconnect-btn {
  width: 100%;
  padding: 24rpx 0;
  background: linear-gradient(135deg, #4A90E2 0%, #357ABD 100%);
  border-radius: 50rpx;
  text-align: center;
}

.reconnect-text {
  font-size: 30rpx;
  color: #ffffff;
  font-weight: bold;
}
</style>
