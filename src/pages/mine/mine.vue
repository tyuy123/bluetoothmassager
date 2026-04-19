<template>
  <view class="container">
    <!-- 用户信息区域 -->
    <view class="user-section">
      <view class="user-card">
        <view class="user-avatar">
          <text class="avatar-text">用</text>
        </view>
        <view class="user-info">
          <text class="user-name">用户昵称</text>
          <text class="user-id">ID: BT_USER_001</text>
        </view>
        <view class="user-arrow">
          <text class="arrow-text">></text>
        </view>
      </view>
    </view>

    <!-- 设备统计 -->
    <view class="stats-section">
      <view class="stats-card">
        <view class="stat-item">
          <text class="stat-value">{{ deviceCount }}</text>
          <text class="stat-label">已连接设备</text>
        </view>
        <view class="stat-divider"></view>
        <view class="stat-item">
          <text class="stat-value">{{ totalUsage }}</text>
          <text class="stat-label">累计使用(分钟)</text>
        </view>
      </view>
    </view>

    <!-- 功能菜单列表 -->
    <view class="menu-section">
      <view class="menu-list">
        <!-- 设备管理 -->
        <view class="menu-item" @click="goToDeviceManagement">
          <view class="menu-icon">
            <image src="/static/images/ic_device.png" mode="aspectFit" class="icon-img"></image>
          </view>
          <text class="menu-text">设备管理</text>
          <view class="menu-arrow">
            <text class="arrow-text">></text>
          </view>
        </view>

        <!-- 使用说明 -->
        <view class="menu-item" @click="showInstructions">
          <view class="menu-icon">
            <image src="/static/images/ic_instructions.png" mode="aspectFit" class="icon-img"></image>
          </view>
          <text class="menu-text">使用说明</text>
          <view class="menu-arrow">
            <text class="arrow-text">></text>
          </view>
        </view>

        <!-- 售后服务 -->
        <view class="menu-item" @click="showService">
          <view class="menu-icon">
            <image src="/static/images/ic_service.png" mode="aspectFit" class="icon-img"></image>
          </view>
          <text class="menu-text">售后服务</text>
          <view class="menu-arrow">
            <text class="arrow-text">></text>
          </view>
        </view>

        <!-- 关于我们 -->
        <view class="menu-item" @click="showAbout">
          <view class="menu-icon">
            <image src="/static/images/ic_about.png" mode="aspectFit" class="icon-img"></image>
          </view>
          <text class="menu-text">关于我们</text>
          <view class="menu-arrow">
            <text class="arrow-text">></text>
          </view>
        </view>

        <!-- 设置 -->
        <view class="menu-item" @click="goToSettings">
          <view class="menu-icon">
            <image src="/static/images/ic_setting.png" mode="aspectFit" class="icon-img"></image>
          </view>
          <text class="menu-text">设置</text>
          <view class="menu-arrow">
            <text class="arrow-text">></text>
          </view>
        </view>
      </view>
    </view>

    <!-- 版本信息 -->
    <view class="version-section">
      <text class="version-text">版本号 v1.0.0</text>
    </view>
  </view>
</template>

<script setup>
import { ref } from 'vue'

const deviceCount = ref(1)
const totalUsage = ref(120)

const goToDeviceManagement = () => {
  uni.navigateTo({
    url: '/pages/index/index'
  })
}

const showInstructions = () => {
  uni.showModal({
    title: '使用说明',
    content: '1. 开启设备蓝牙并进入配对模式\n2. 在添加设备页面搜索并连接设备\n3. 连接成功后在设备控制页面调节模式和力度\n4. 点击开始按钮启动设备\n\n如有疑问，请联系客服。',
    showCancel: false
  })
}

const showService = () => {
  uni.showModal({
    title: '售后服务',
    content: '客服热线：400-123-4567\n工作时间：周一至周五 9:00-18:00\n\n您也可以通过邮件联系我们：service@example.com',
    showCancel: false
  })
}

const showAbout = () => {
  uni.showModal({
    title: '关于我们',
    content: '蓝牙按摩器\n\n一款智能健康管理应用，通过蓝牙连接智能按摩设备，为您提供舒适的按摩体验。\n\n版本：v1.0.0',
    showCancel: false
  })
}

const goToSettings = () => {
  uni.showToast({
    title: '设置功能开发中',
    icon: 'none'
  })
}
</script>

<style scoped>
.container {
  min-height: 100vh;
  background-color: #f5f5f5;
  padding-bottom: 30rpx;
}

/* 用户信息区域 */
.user-section {
  padding: 30rpx;
}

.user-card {
  background: linear-gradient(135deg, #4A90E2 0%, #357ABD 100%);
  border-radius: 20rpx;
  padding: 40rpx 30rpx;
  display: flex;
  align-items: center;
  box-shadow: 0 8rpx 24rpx rgba(74, 144, 226, 0.3);
}

.user-avatar {
  width: 120rpx;
  height: 120rpx;
  background-color: #ffffff;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-right: 24rpx;
}

.avatar-text {
  font-size: 48rpx;
  color: #4A90E2;
  font-weight: bold;
}

.user-info {
  flex: 1;
}

.user-name {
  font-size: 36rpx;
  font-weight: bold;
  color: #ffffff;
  display: block;
  margin-bottom: 10rpx;
}

.user-id {
  font-size: 24rpx;
  color: rgba(255, 255, 255, 0.8);
}

.user-arrow {
  width: 60rpx;
  height: 120rpx;
  display: flex;
  align-items: center;
  justify-content: center;
}

.arrow-text {
  font-size: 40rpx;
  color: rgba(255, 255, 255, 0.8);
}

/* 统计区域 */
.stats-section {
  padding: 0 30rpx;
  margin-top: 10rpx;
}

.stats-card {
  background-color: #ffffff;
  border-radius: 16rpx;
  padding: 30rpx;
  display: flex;
  align-items: center;
  box-shadow: 0 4rpx 12rpx rgba(0, 0, 0, 0.08);
}

.stat-item {
  flex: 1;
  text-align: center;
}

.stat-value {
  font-size: 48rpx;
  font-weight: bold;
  color: #4A90E2;
  display: block;
  margin-bottom: 8rpx;
}

.stat-label {
  font-size: 24rpx;
  color: #999999;
}

.stat-divider {
  width: 2rpx;
  height: 80rpx;
  background-color: #f0f0f0;
}

/* 菜单列表 */
.menu-section {
  padding: 30rpx;
  margin-top: 20rpx;
}

.menu-list {
  background-color: #ffffff;
  border-radius: 16rpx;
  overflow: hidden;
  box-shadow: 0 4rpx 12rpx rgba(0, 0, 0, 0.08);
}

.menu-item {
  display: flex;
  align-items: center;
  padding: 30rpx;
  border-bottom: 1rpx solid #f0f0f0;
  transition: background-color 0.2s ease;
}

.menu-item:last-child {
  border-bottom: none;
}

.menu-item:active {
  background-color: #f9f9f9;
}

.menu-icon {
  width: 60rpx;
  height: 60rpx;
  background-color: #e3f2fd;
  border-radius: 12rpx;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-right: 20rpx;
}

.icon-img {
  width: 36rpx;
  height: 36rpx;
}

.menu-text {
  flex: 1;
  font-size: 30rpx;
  color: #333333;
}

.menu-arrow {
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

/* 版本信息 */
.version-section {
  text-align: center;
  padding: 40rpx 0;
  margin-top: 20rpx;
}

.version-text {
  font-size: 24rpx;
  color: #cccccc;
}
</style>
