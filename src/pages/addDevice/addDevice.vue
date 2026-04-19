<template>
  <view class="container">
    <!-- 页面标题 -->
    <view class="header-section">
      <text class="header-title">添加设备</text>
      <text class="header-desc">选择您要添加的设备类型</text>
    </view>

    <!-- 设备类型列表（2个格子） -->
    <view class="device-grid">
      <view class="grid-item" @click="goToPairing('smart-massager')">
        <view class="grid-icon-wrapper">
          <view class="grid-icon" :style="{ background: 'linear-gradient(135deg, #667eea 0%, #764ba2 100%)' }">
            <image src="/static/images/ic_device.png" mode="aspectFit" class="icon-img"></image>
          </view>
        </view>
        <text class="grid-title">智能脉冲刺激仪</text>
        <text class="grid-desc">智能调节，舒适按摩</text>
        <view class="grid-arrow">
          <text class="arrow-text">></text>
        </view>
      </view>

      <view class="grid-item" @click="goToPairing('other-device')">
        <view class="grid-icon-wrapper">
          <view class="grid-icon" :style="{ background: 'linear-gradient(135deg, #4facfe 0%, #00f2fe 100%)' }">
            <image src="/static/images/ic_device_add.png" mode="aspectFit" class="icon-img"></image>
          </view>
        </view>
        <text class="grid-title">其他设备</text>
        <text class="grid-desc">搜索附近的蓝牙设备</text>
        <view class="grid-arrow">
          <text class="arrow-text">></text>
        </view>
      </view>
    </view>

    <!-- 使用说明 -->
    <view class="instructions-section">
      <view class="instructions-card">
        <view class="instructions-header">
          <image src="/static/images/ic_instructions.png" mode="aspectFit" class="instructions-icon"></image>
          <text class="instructions-title">使用说明</text>
        </view>
        <view class="instructions-list">
          <view class="instruction-item">
            <view class="instruction-number">1</view>
            <text class="instruction-text">确保您的设备已开机并处于蓝牙可发现状态</text>
          </view>
          <view class="instruction-item">
            <view class="instruction-number">2</view>
            <text class="instruction-text">选择设备类型后，系统将自动搜索附近的蓝牙设备</text>
          </view>
          <view class="instruction-item">
            <view class="instruction-number">3</view>
            <text class="instruction-text">点击您要连接的设备进行配对</text>
          </view>
          <view class="instruction-item">
            <view class="instruction-number">4</view>
            <text class="instruction-text">配对成功后即可使用设备控制功能</text>
          </view>
        </view>
      </view>
    </view>
  </view>
</template>

<script setup>
const goToPairing = (deviceType) => {
  uni.navigateTo({
    url: `/pages/devicePairing/devicePairing?deviceType=${deviceType}`
  })
}
</script>

<style scoped>
.container {
  min-height: 100vh;
  background-color: #f5f5f5;
  padding: 30rpx;
}

/* 页面标题 */
.header-section {
  margin-bottom: 40rpx;
  text-align: center;
}

.header-title {
  font-size: 40rpx;
  font-weight: bold;
  color: #333333;
  display: block;
  margin-bottom: 16rpx;
}

.header-desc {
  font-size: 26rpx;
  color: #999999;
}

/* 设备类型网格 */
.device-grid {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  margin-bottom: 40rpx;
}

.grid-item {
  width: 48%;
  background-color: #ffffff;
  border-radius: 20rpx;
  padding: 30rpx 20rpx;
  margin-bottom: 30rpx;
  box-shadow: 0 4rpx 16rpx rgba(0, 0, 0, 0.08);
  position: relative;
  transition: all 0.3s ease;
}

.grid-item:active {
  transform: scale(0.98);
  box-shadow: 0 2rpx 8rpx rgba(0, 0, 0, 0.1);
}

.grid-icon-wrapper {
  display: flex;
  justify-content: center;
  margin-bottom: 24rpx;
}

.grid-icon {
  width: 100rpx;
  height: 100rpx;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.icon-img {
  width: 60rpx;
  height: 60rpx;
}

.grid-title {
  font-size: 28rpx;
  font-weight: bold;
  color: #333333;
  display: block;
  text-align: center;
  margin-bottom: 12rpx;
}

.grid-desc {
  font-size: 22rpx;
  color: #999999;
  display: block;
  text-align: center;
}

.grid-arrow {
  position: absolute;
  top: 20rpx;
  right: 20rpx;
}

.arrow-text {
  font-size: 32rpx;
  color: #cccccc;
}

/* 使用说明 */
.instructions-section {
  margin-top: 20rpx;
}

.instructions-card {
  background-color: #ffffff;
  border-radius: 20rpx;
  padding: 30rpx;
  box-shadow: 0 4rpx 16rpx rgba(0, 0, 0, 0.08);
}

.instructions-header {
  display: flex;
  align-items: center;
  margin-bottom: 24rpx;
  padding-bottom: 20rpx;
  border-bottom: 1rpx solid #f0f0f0;
}

.instructions-icon {
  width: 40rpx;
  height: 40rpx;
  margin-right: 16rpx;
}

.instructions-title {
  font-size: 30rpx;
  font-weight: bold;
  color: #333333;
}

.instructions-list {
  padding-top: 10rpx;
}

.instruction-item {
  display: flex;
  align-items: flex-start;
  margin-bottom: 20rpx;
}

.instruction-item:last-child {
  margin-bottom: 0;
}

.instruction-number {
  width: 40rpx;
  height: 40rpx;
  background: linear-gradient(135deg, #4A90E2 0%, #357ABD 100%);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-right: 16rpx;
  flex-shrink: 0;
}

.instruction-number text {
  color: #ffffff;
  font-size: 22rpx;
  font-weight: bold;
}

.instruction-text {
  font-size: 26rpx;
  color: #666666;
  line-height: 1.6;
  flex: 1;
  padding-top: 4rpx;
}
</style>
