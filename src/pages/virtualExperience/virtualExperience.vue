<template>
  <view class="container">
    <!-- 页面标题 -->
    <view class="header-section">
      <text class="header-title">虚拟体验</text>
      <text class="header-desc">选择设备进入虚拟控制体验</text>
    </view>

    <!-- 设备列表 -->
    <view class="device-list">
      <view class="device-card" @click="goToDeviceControl">
        <view class="device-icon-wrapper">
          <view class="device-icon">
            <image src="/static/images/ic_device.png" mode="aspectFit" class="icon-img"></image>
          </view>
          <view class="virtual-badge">
            <text class="badge-text">虚拟</text>
          </view>
        </view>
        
        <view class="device-info">
          <text class="device-name">智能脉冲刺激仪</text>
          <text class="device-desc">智能调节，舒适体验</text>
          <text class="device-feature">支持日常放松、时间调整等多种按摩模式</text>
        </view>
        
        <view class="device-arrow">
          <text class="arrow-text">></text>
        </view>
      </view>
    </view>

    <!-- 提示信息 -->
    <view class="tips-section">
      <view class="tips-card">
        <text class="tips-title">温馨提示</text>
        <text class="tips-text">虚拟体验模式仅用于功能演示，不会连接真实设备。如需控制真实设备，请通过"添加设备"功能连接蓝牙设备。</text>
      </view>
    </view>
  </view>
</template>

<script setup>
const goToDeviceControl = () => {
  uni.navigateTo({
    url: '/pages/deviceControl/deviceControl?deviceId=virtual&isVirtual=true'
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

/* 设备列表 */
.device-list {
  margin-bottom: 40rpx;
}

.device-card {
  background-color: #ffffff;
  border-radius: 20rpx;
  padding: 30rpx;
  display: flex;
  align-items: flex-start;
  box-shadow: 0 4rpx 16rpx rgba(0, 0, 0, 0.08);
  transition: all 0.3s ease;
}

.device-card:active {
  transform: scale(0.98);
  box-shadow: 0 2rpx 8rpx rgba(0, 0, 0, 0.1);
}

.device-icon-wrapper {
  position: relative;
  margin-right: 24rpx;
}

.device-icon {
  width: 120rpx;
  height: 120rpx;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 16rpx;
  display: flex;
  align-items: center;
  justify-content: center;
}

.icon-img {
  width: 70rpx;
  height: 70rpx;
}

.virtual-badge {
  position: absolute;
  top: -8rpx;
  right: -8rpx;
  background-color: #ff9500;
  padding: 4rpx 12rpx;
  border-radius: 12rpx;
}

.badge-text {
  color: #ffffff;
  font-size: 20rpx;
  font-weight: bold;
}

.device-info {
  flex: 1;
}

.device-name {
  font-size: 34rpx;
  font-weight: bold;
  color: #333333;
  display: block;
  margin-bottom: 12rpx;
}

.device-desc {
  font-size: 26rpx;
  color: #666666;
  display: block;
  margin-bottom: 8rpx;
}

.device-feature {
  font-size: 24rpx;
  color: #999999;
  display: block;
  line-height: 1.6;
}

.device-arrow {
  width: 60rpx;
  height: 120rpx;
  display: flex;
  align-items: center;
  justify-content: center;
}

.arrow-text {
  font-size: 40rpx;
  color: #999999;
}

/* 提示信息 */
.tips-section {
  margin-top: 40rpx;
}

.tips-card {
  background-color: #fff8e6;
  border-radius: 16rpx;
  padding: 24rpx;
  border-left: 6rpx solid #ffcc00;
}

.tips-title {
  font-size: 28rpx;
  font-weight: bold;
  color: #ff9500;
  display: block;
  margin-bottom: 12rpx;
}

.tips-text {
  font-size: 24rpx;
  color: #cc7a00;
  line-height: 1.8;
}
</style>
