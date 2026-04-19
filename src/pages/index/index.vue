<template>
  <view class="container">
    <!-- Banner跑马灯 -->
    <view class="banner-section">
      <swiper 
        class="banner-swiper" 
        indicator-dots 
        autoplay 
        circular 
        :interval="3000" 
        :duration="500"
      >
        <swiper-item v-for="(item, index) in bannerList" :key="index">
          <view class="banner-item" :style="{ background: item.color }">
            <text class="banner-text">{{ item.text }}</text>
          </view>
        </swiper-item>
      </swiper>
    </view>

    <!-- 中间按钮区域 -->
    <view class="action-section">
      <view class="action-item" @click="goToVirtualExperience">
        <view class="action-icon virtual">
          <text class="action-icon-text">虚拟</text>
        </view>
        <text class="action-text">虚拟体验</text>
      </view>
      <view class="action-item" @click="goToAddDevice">
        <view class="action-icon add">
          <text class="action-icon-text">添加</text>
        </view>
        <text class="action-text">添加设备</text>
      </view>
    </view>

    <!-- 设备列表区域 -->
    <view class="device-section">
      <view class="section-header">
        <text class="section-title">我的设备</text>
        <view class="header-line"></view>
      </view>
      
      <view v-if="deviceList.length === 0" class="empty-state">
        <text class="empty-text">暂无设备，请先添加设备</text>
      </view>
      
      <view v-else class="device-list">
        <view 
          v-for="(device, index) in deviceList" 
          :key="index" 
          class="device-item"
          @click="goToDeviceControl(device)"
        >
          <view class="device-icon">
            <image :src="device.icon" mode="aspectFit" class="icon-img"></image>
          </view>
          <view class="device-info">
            <text class="device-name">{{ device.name }}</text>
            <text class="device-status" :class="device.isConnected ? 'connected' : 'disconnected'">
              {{ device.isConnected ? '已连接' : '未连接' }}
            </text>
          </view>
          <view class="device-arrow">
            <text class="arrow-text">></text>
          </view>
        </view>
      </view>
    </view>
  </view>
</template>

<script setup>
import { ref } from 'vue'

const bannerList = ref([
  { text: '欢迎使用智能按摩器', color: 'linear-gradient(135deg, #667eea 0%, #764ba2 100%)' },
  { text: '智能脉冲，放松身心', color: 'linear-gradient(135deg, #f093fb 0%, #f5576c 100%)' },
  { text: '随时随地，享受健康', color: 'linear-gradient(135deg, #4facfe 0%, #00f2fe 100%)' }
])

const deviceList = ref([
  {
    id: 1,
    name: '智能脉冲刺激仪',
    icon: '/static/images/ic_device.png',
    isConnected: true
  }
])

const goToVirtualExperience = () => {
  uni.navigateTo({
    url: '/pages/virtualExperience/virtualExperience'
  })
}

const goToAddDevice = () => {
  uni.navigateTo({
    url: '/pages/addDevice/addDevice'
  })
}

const goToDeviceControl = (device) => {
  uni.navigateTo({
    url: `/pages/deviceControl/deviceControl?deviceId=${device.id}&isVirtual=false`
  })
}
</script>

<style scoped>
.container {
  min-height: 100vh;
  background-color: #f5f5f5;
  padding-bottom: 30rpx;
}

/* Banner样式 */
.banner-section {
  padding: 20rpx;
}

.banner-swiper {
  width: 100%;
  height: 200rpx;
  border-radius: 16rpx;
  overflow: hidden;
}

.banner-item {
  width: 100%;
  height: 200rpx;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 16rpx;
}

.banner-text {
  color: #ffffff;
  font-size: 36rpx;
  font-weight: bold;
  text-shadow: 0 2rpx 4rpx rgba(0, 0, 0, 0.2);
}

/* 中间按钮区域 */
.action-section {
  display: flex;
  justify-content: space-between;
  padding: 0 30rpx;
  margin-top: 20rpx;
}

.action-item {
  width: 48%;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 40rpx 20rpx;
  background-color: #ffffff;
  border-radius: 16rpx;
  box-shadow: 0 4rpx 12rpx rgba(0, 0, 0, 0.08);
  transition: all 0.3s ease;
}

.action-item:active {
  transform: scale(0.98);
  box-shadow: 0 2rpx 8rpx rgba(0, 0, 0, 0.1);
}

.action-icon {
  width: 120rpx;
  height: 120rpx;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 20rpx;
}

.action-icon.virtual {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

.action-icon.add {
  background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
}

.action-icon-text {
  color: #ffffff;
  font-size: 28rpx;
  font-weight: bold;
}

.action-text {
  font-size: 30rpx;
  color: #333333;
  font-weight: 500;
}

/* 设备列表区域 */
.device-section {
  padding: 30rpx;
  margin-top: 30rpx;
}

.section-header {
  display: flex;
  align-items: center;
  margin-bottom: 30rpx;
}

.section-title {
  font-size: 32rpx;
  font-weight: bold;
  color: #333333;
  margin-right: 20rpx;
}

.header-line {
  flex: 1;
  height: 2rpx;
  background-color: #e0e0e0;
}

.empty-state {
  padding: 80rpx 0;
  text-align: center;
}

.empty-text {
  font-size: 28rpx;
  color: #999999;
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

.device-status {
  font-size: 24rpx;
  color: #999999;
  margin-top: 8rpx;
  display: block;
}

.device-status.connected {
  color: #4cd964;
}

.device-status.disconnected {
  color: #999999;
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
</style>
