<template>
  <view class="container">
    <!-- 蓝牙搜索动画 -->
    <view class="search-section">
      <view class="search-animation" :class="{ searching: isSearching }">
        <view class="search-circle"></view>
        <view class="search-circle circle-2"></view>
        <view class="search-circle circle-3"></view>
        <view class="search-center">
          <image src="/static/images/ic_blue.png" mode="aspectFit" class="bluetooth-icon"></image>
        </view>
      </view>
      
      <text class="search-status" v-if="isSearching">正在搜索附近的蓝牙设备...</text>
      <text class="search-status" v-else-if="deviceList.length > 0">已找到 {{ deviceList.length }} 个设备</text>
      <text class="search-status" v-else>未找到设备，请检查设备是否开启</text>
    </view>

    <!-- 设备列表 -->
    <view class="device-section">
      <view class="section-header">
        <text class="section-title">可用设备</text>
        <view class="refresh-btn" @click="startSearch">
          <text class="refresh-text">刷新</text>
        </view>
      </view>
      
      <view v-if="deviceList.length === 0" class="empty-state">
        <text class="empty-text">暂无可用设备</text>
        <view class="search-btn" @click="startSearch">
          <text class="search-btn-text">开始搜索</text>
        </view>
      </view>
      
      <view v-else class="device-list">
        <view 
          v-for="(device, index) in deviceList" 
          :key="index" 
          class="device-item"
          @click="pairDevice(device)"
        >
          <view class="device-icon">
            <image src="/static/images/ic_device.png" mode="aspectFit" class="icon-img"></image>
          </view>
          <view class="device-info">
            <text class="device-name">{{ device.name || '未知设备' }}</text>
            <text class="device-id">ID: {{ device.deviceId }}</text>
            <text class="device-signal" v-if="device.RSSI">信号强度: {{ device.RSSI }} dBm</text>
          </view>
          <view class="device-status" v-if="device.isConnecting">
            <text class="connecting-text">连接中...</text>
          </view>
          <view class="device-arrow" v-else>
            <text class="arrow-text">></text>
          </view>
        </view>
      </view>
    </view>

    <!-- 提示信息 -->
    <view class="tips-section">
      <view class="tips-card">
        <text class="tips-title">配对提示</text>
        <text class="tips-text">1. 确保您的设备已开机并处于蓝牙配对模式</text>
        <text class="tips-text">2. 设备指示灯通常会闪烁表示可被发现</text>
        <text class="tips-text">3. 点击列表中的设备进行配对连接</text>
      </view>
    </view>
  </view>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const isSearching = ref(false)
const deviceList = ref([])

const startSearch = () => {
  isSearching.value = true
  deviceList.value = []
  
  setTimeout(() => {
    deviceList.value = [
      {
        deviceId: 'BT001',
        name: '智能脉冲刺激仪-A1',
        RSSI: -65,
        isConnecting: false
      },
      {
        deviceId: 'BT002',
        name: '智能脉冲刺激仪-B2',
        RSSI: -72,
        isConnecting: false
      },
      {
        deviceId: 'BT003',
        name: '按摩器-Pro',
        RSSI: -80,
        isConnecting: false
      }
    ]
    isSearching.value = false
    
    uni.showToast({
      title: `找到 ${deviceList.value.length} 个设备`,
      icon: 'success'
    })
  }, 2000)
}

const pairDevice = (device) => {
  if (device.isConnecting) return
  
  device.isConnecting = true
  
  uni.showLoading({
    title: '正在配对...'
  })
  
  setTimeout(() => {
    device.isConnecting = false
    uni.hideLoading()
    
    uni.showToast({
      title: '配对成功',
      icon: 'success'
    })
    
    setTimeout(() => {
      uni.redirectTo({
        url: `/pages/deviceControl/deviceControl?deviceId=${device.deviceId}&isVirtual=false&deviceName=${encodeURIComponent(device.name)}`
      })
    }, 1000)
  }, 2000)
}

onMounted(() => {
  startSearch()
})
</script>

<style scoped>
.container {
  min-height: 100vh;
  background-color: #f5f5f5;
  padding-bottom: 30rpx;
}

/* 搜索动画区域 */
.search-section {
  padding: 60rpx 30rpx;
  text-align: center;
  background-color: #ffffff;
}

.search-animation {
  position: relative;
  width: 200rpx;
  height: 200rpx;
  margin: 0 auto 40rpx;
}

.search-circle {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 120rpx;
  height: 120rpx;
  border: 4rpx solid rgba(74, 144, 226, 0.3);
  border-radius: 50%;
}

.circle-2 {
  width: 150rpx;
  height: 150rpx;
}

.circle-3 {
  width: 180rpx;
  height: 180rpx;
}

.searching .search-circle {
  animation: pulse 1.5s ease-in-out infinite;
}

.searching .circle-2 {
  animation-delay: 0.3s;
}

.searching .circle-3 {
  animation-delay: 0.6s;
}

@keyframes pulse {
  0% {
    transform: translate(-50%, -50%) scale(0.8);
    opacity: 0;
  }
  50% {
    opacity: 1;
  }
  100% {
    transform: translate(-50%, -50%) scale(1.5);
    opacity: 0;
  }
}

.search-center {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 100rpx;
  height: 100rpx;
  background: linear-gradient(135deg, #4A90E2 0%, #357ABD 100%);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 10;
}

.bluetooth-icon {
  width: 50rpx;
  height: 50rpx;
}

.search-status {
  font-size: 26rpx;
  color: #666666;
}

/* 设备列表区域 */
.device-section {
  margin-top: 30rpx;
  padding: 0 30rpx;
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

.refresh-btn {
  padding: 10rpx 24rpx;
  background-color: #ffffff;
  border-radius: 30rpx;
  box-shadow: 0 2rpx 8rpx rgba(0, 0, 0, 0.08);
}

.refresh-text {
  font-size: 24rpx;
  color: #4A90E2;
}

.empty-state {
  background-color: #ffffff;
  border-radius: 16rpx;
  padding: 60rpx 30rpx;
  text-align: center;
}

.empty-text {
  font-size: 28rpx;
  color: #999999;
  display: block;
  margin-bottom: 30rpx;
}

.search-btn {
  display: inline-block;
  padding: 20rpx 60rpx;
  background: linear-gradient(135deg, #4A90E2 0%, #357ABD 100%);
  border-radius: 40rpx;
}

.search-btn-text {
  font-size: 28rpx;
  color: #ffffff;
  font-weight: 500;
}

.device-list {
  background-color: #ffffff;
  border-radius: 16rpx;
  overflow: hidden;
  box-shadow: 0 4rpx 12rpx rgba(0, 0, 0, 0.08);
}

.device-item {
  display: flex;
  align-items: center;
  padding: 30rpx;
  border-bottom: 1rpx solid #f0f0f0;
  transition: background-color 0.2s ease;
}

.device-item:last-child {
  border-bottom: none;
}

.device-item:active {
  background-color: #f9f9f9;
}

.device-icon {
  width: 80rpx;
  height: 80rpx;
  margin-right: 24rpx;
  background-color: #f0f0f0;
  border-radius: 12rpx;
  display: flex;
  align-items: center;
  justify-content: center;
}

.icon-img {
  width: 50rpx;
  height: 50rpx;
}

.device-info {
  flex: 1;
}

.device-name {
  font-size: 30rpx;
  color: #333333;
  font-weight: 500;
  display: block;
}

.device-id {
  font-size: 22rpx;
  color: #999999;
  margin-top: 6rpx;
  display: block;
}

.device-signal {
  font-size: 22rpx;
  color: #999999;
  margin-top: 4rpx;
  display: block;
}

.device-status {
  padding: 8rpx 16rpx;
  background-color: #e3f2fd;
  border-radius: 4rpx;
}

.connecting-text {
  font-size: 22rpx;
  color: #4A90E2;
}

.device-arrow {
  width: 40rpx;
  height: 40rpx;
  display: flex;
  align-items: center;
  justify-content: center;
}

.arrow-text {
  font-size: 32rpx;
  color: #999999;
}

/* 提示信息 */
.tips-section {
  margin-top: 40rpx;
  padding: 0 30rpx;
}

.tips-card {
  background-color: #e3f2fd;
  border-radius: 16rpx;
  padding: 24rpx;
  border-left: 6rpx solid #4A90E2;
}

.tips-title {
  font-size: 28rpx;
  font-weight: bold;
  color: #4A90E2;
  display: block;
  margin-bottom: 16rpx;
}

.tips-text {
  font-size: 24rpx;
  color: #1565c0;
  line-height: 2;
  display: block;
}
</style>
